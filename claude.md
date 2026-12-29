# Hankattforeningen Nettsted – Claude Agent Instruksjoner

## Prosjektoversikt
Dette er et statisk nettsted for Hankattforeningen st.1902, en lukket studentforening på NMBU. Nettstedet er bygget i ren HTML/CSS uten rammeverk eller byggverktøy, og ligger på Netlify: https://hankattforeningen1902.no/

## Visuell Stil og Tone
- **Tone**: Ironisk, høytidelig, mørk og "dreamcult-aktig", skrevet på korrekt bokmål som gjerne kan være gammeldags
- **Fargepalett**: Rød (#A41818), papir (#F2E9D0), blekk (#0F0E0C), gull (#A88A2E)
- **Typografi**: UnifrakturMaguntia, IM Fell English, IM Fell English SC, Cormorant Garamond, Special Elite
- **Språk**: Bruk korrekt bokmål, gjerne med gammeldags ordvalg og høytidelige formuleringer. Unngå rene riksmåls- og danske former. Skriv alltid «etter», aldri «efter».
- **Foreningens skrivemåte**: Kultur med stor K – dette er bevisst, ikke skrivefeil
- **Layout**: Stripemønster, mørke og lyse seksjoner, responsiv design

## Filstruktur
- `index.html` – Forside med hero, om oss, lenker til undersider
- `hankatter.html` – Medlemsoversikt gruppert i hierarki
- `hierarki.html` – Det opplyste enevelde
- `nach-pa-loftet.html` – Nach på loftet?
- `treenighet.html` – Den Kulturelle Treenighet
- `kontakt.html` – Adresse, e-post, om å bli Aspirant
- `om-hankattforeningen.html`, `revyarkivet.html`, `galleri.html` – om foreningen, revyarkivet og bildegalleriet
- `css/style.css` – Felles styling (pluss egne CSS-filer for galleri, revyarkiv og treenighet)
- `js/galleri.js`, `js/live-date.js` – lysbildefremvisning og dato/Kulturelt år
- `images/` – Bilder (logo: Tigeren-logo.png)
- `README.md` – Instruksjoner for kjøring/deploy
- `.github/workflows/lenkesjekk.yml` – lychee sjekker interne lenker, bilder og ankere ved push og PR
- `LICENSE` – MIT for koden; innholdet tilhører foreningen

## Hierarki og Titler
(Slik det står på hankatter.html)
### Administrerende Direktør
- Administrerende Direktør: Halfdan H. Setvik

### Høyere Embetsmenn
- Justitiarius: Peder Flaat
- Chef d'Hazard: Markus Rasch

### Embetsmenn
- Qulturattaché: Halvor G. Bolkesjø

### Lavere Embetsmenn
- Osteopat: Trygve B. Refsnes
- Maestre de Paletto: Herman Engh
- Kapellmester: Jørg W. Haaland
- Teknisk Disponent: Daniel Arno Olsen

### Aspiranter
- Hovedkasserer: Andreas Slåttholm
- Bartender: Finhas W. Gaim
- Flaggelat: Sondre Aasenhuus
- Lys & Cloac: Leander Nærum
- Materialforvalter: Albert Bøttinger

### Aspirerende Aspiranter
- Ikke vist på hankatter.html foreløpig

## Oppgaver for Videre Utvikling
1. **Bilder**: Erstatt [Portrett] og [Foto] placeholders med faktiske bilder i `images/`
2. **Tekstinnhold**: Fyll inn [Navn] placeholders med riktige navn
3. **E-post**: Legg inn korrekt e-postadresse i kontakt.html
4. **Responsivitet**: Test og finjuster mobilvisning
5. **SEO**: Legg til meta-beskrivelser, alt-tekst på bilder
6. **Tilgjengelighet**: Sørg for god kontrast og navigasjon
7. ~~**Deploy**~~: Ferdig – ligger på Netlify.

## Tekniske Krav
- Semantisk HTML, lang="nb"
- Mobil-responsiv
- Statisk; JavaScript bare der det trengs (galleri, dato)
- Behold det etablerte visuelle uttrykket
- Bilder: krymp før de legges inn (portretter vises 140 × 140 px) og fjern GPS-data. Filnavn er store/små-sensitive på Netlify.
- Felles header/footer på alle sider

## Arbeidsflyt
- Rediger filer direkte i VS Code
- Test lokalt ved å åpne index.html i nettleser
- For lokal server: `python3 -m http.server 8000`
- Commit endringer til git
- Deploy via Netlify/Cloudflare Pages

## Notater
- Bevar den høytidelige, gjerne gammeldagse tonen innenfor korrekt bokmål
- Hierarkiet er strengt: AD > Høyere Embetsmenn > Embetsmenn > Lavere Embetsmenn > Aspiranter > Aspirerende Aspiranter
- Foreningen har 13 medlemmer totalt (AD + 2 høyere + 1 embetsmann + 4 lavere + 5 aspiranter), pluss aspirerende aspiranter
