# Hankattforeningen st. 1902

[![Lenkesjekk](https://github.com/Halvorgb11/Hankattforeningenst1902/actions/workflows/lenkesjekk.yml/badge.svg)](https://github.com/Halvorgb11/Hankattforeningenst1902/actions/workflows/lenkesjekk.yml)

Nettstedet til Hankattforeningen st. 1902, en studentforening på NMBU: **<https://hankattforeningen1902.no/>**

Nettstedet er statisk, i ren HTML og CSS med litt JavaScript, uten rammeverk og uten byggsteg. Det ligger på Netlify, som publiserer filene som de er.

## Kjør lokalt

Åpne `index.html` i nettleseren, eller start en enkel server fra mappen med repoet:

```bash
python3 -m http.server 8000
```

Åpne så <http://localhost:8000>.

## Filstruktur

- `index.html` – forside
- `om-hankattforeningen.html` – om foreningen
- `hankatter.html` – medlemsoversikt
- `hierarki.html` – struktur og hierarki
- `nach-pa-loftet.html` – Nach på loftet?
- `treenighet.html` – diplomatiske relasjoner og Den Kulturelle Treenighet
- `revyarkivet.html` – revyer med Kulturelle år, kommentarer og presseomtaler
- `galleri.html` – bildegalleri med lysbildefremvisning
- `kontakt.html` – kontaktinformasjon
- `css/style.css` – felles stil; `css/galleri.css`, `css/revyarkivet.css` og `css/treenighet.css` for enkeltsider
- `js/galleri.js` – lysbildefremvisningen i galleriet
- `js/live-date.js` – dagens dato og hvilket Kulturelle år vi er i (året skifter 1. mai)
- `images/` – bilder, logoer og favicon
- `revyoversikt_1970_1999.xlsx` – kildedata for revyarkivet (se under)

## Kvalitetssjekk

Ved hver push og pull request kjører GitHub Actions [lychee](https://github.com/lycheeverse/lychee) på alle HTML-filene. Den sjekker at interne lenker, bilder og `#ankere` finnes. Netlify skiller mellom store og små bokstaver i filnavn, så `Bilde.JPG` og `bilde.jpg` er ikke den samme filen. Samme sjekk lokalt:

```bash
lychee --offline --include-fragments './**/*.html'
```

Krymp store bilder før de legges inn. Portrettene vises som 140 × 140 piksler, så 1000 piksler på den lengste siden er nok. Fjern også posisjonsdata (GPS) fra bilder tatt med mobilen.

## Vedlikehold av revyarkivet

Revyarkivet er vanlig HTML med revyene sortert fra nyeste til eldste.
Rediger oppføringene i `revyarkivet.html`.
Innledningen «Samfunnscabaréer – gründertid» av Rolf Lie Holter ligger i
`section.revue-history`. Første avsnitt vises alltid, mens resten kan åpnes
med «Les hele fortellingen». Presseomtalene under revyene vises fortsatt direkte.
De første 27 oppføringene er overført fra `revyoversikt_1970_1999.xlsx`.
Til tross for filnavnet inneholder arket **70.–98. Kulturelle år**, ikke kalenderår
1970–1999. Det er ingen oppføringer for 76. og 77. Kulturelle år i arket.
Endringer i Excel-filen overføres ikke automatisk til nettsiden.

Arkivet er også supplert med «Tilbake til Cirkus» (123. Kulturelle år) og
«Hvite gutter, svart humor» (115. Kulturelle år), med tilhørende plakater.
Sistnevnte ble fremført i februar 2018, som ligger mellom 1. mai 2017 og
30. april 2018 og dermed tilhører det 115. Kulturelle år.

For å legge til en revy, kopier en `article.revue-entry` til riktig plass i
`div.revue-grid`, med nyeste revy først. Oppdater året, tittelen, `id`,
`aria-labelledby` og direktelenken. Alle revyene vises i én samlet oversikt.

Bilde, kommentar og presseomtale er valgfrie. En oppføring kan for eksempel være:

```html
<article class="revue-entry" id="revy-124" aria-labelledby="revy-tittel-124">
  <!-- Utelat hele figure-elementet når bilde ikke finnes. -->
  <figure class="revue-image">
    <img src="images/revyplakat.jpg" alt="Beskrivelse av revyplakaten" loading="lazy">
    <figcaption>Bildetekst og eventuell fotograf.</figcaption>
  </figure>
  <div class="revue-entry-heading">
    <p class="revue-year"><span>124.</span> Kulturelle år</p>
    <a class="revue-permalink" href="#revy-124" aria-label="Direktelenke til Revytittel">§</a>
  </div>
  <h3 id="revy-tittel-124">Revytittel</h3>
  <p class="revue-comment">Kommentar eller minner fra forestillingen.</p>
  <div class="revue-press">
    <h4>Presseomtale</h4>
    <blockquote><p>Omtale, med avisnavn og dato når dette er kjent.</p></blockquote>
  </div>
</article>
```

Presseomtalen kan også inneholde lenker til avisartikler eller innskannede utklipp.
Utelat `div.revue-press` hvis ingen presseomtale finnes. Omtalene vises direkte.
Det er ikke nødvendig med et
plassholderbilde for revyer uten bilder.

## Lisens

Koden (HTML, CSS og JavaScript) er MIT-lisensiert, se [LICENSE](LICENSE). Tekst, bilder, logoer og annet innhold tilhører Hankattforeningen st. 1902 og er ikke omfattet av lisensen.
