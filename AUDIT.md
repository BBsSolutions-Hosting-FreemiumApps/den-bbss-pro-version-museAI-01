# Audit den.bbss.pro + repo den-bbss-pro (22 dec 2026)

## Wat er mis is

1. **Repo ≠ live site.** De repo heeft geen `index.html` en geen `images/`-map.
   Er staan 4 losse varianten in (`index_old.html`, `index1.html`,
   `index-duckai-gtpsol62.html`, `index-duckai-opus55.html`) + 3 CSS-bestanden.
   Wie de repo deployt, krijgt een kapotte site: alle foto's ontbreken.
   Live (den.bbss.pro, A-record naar een VPS, geen Cloudflare Pages) draait
   kennelijk de `index_old`-inhoud mét foto's die nergens in Git staan.
2. **Placeholder-tekst live zichtbaar:** "Hier komt de volledige biografie…",
   "Hier komt de volledige blogtekst", "Plak hier de liedtekst…",
   "Titel van het volgende nummer". Dat is de AI-slop die eruit moest.
3. **Contactformulier doet niets:** `action="#"` (live) resp.
   `action="VUL_HIER_JE_FORMULIER-ENDPOINT_IN"` (andere varianten).
   Bezoeker vult in, klikt, er gebeurt stil niets.
4. **Agenda verlopen:** optredens 24 okt en 29 nov 2026 staan op 22 dec 2026
   nog als agenda gepresenteerd.
5. **Canonical/OG wijzen naar denarrentiefjes.nl** — een ander domein dan
   waar de site draait; `og:image` en `llms.txt` verwijzen naar bestanden
   die in de repo ontbreken.
6. **Verzonnen/statische social-cijfers** (90 subscribers, 21 posts…) in de
   nagebouwde YouTube-/Instagram-widgets: verouderen meteen en ogen als nep.
7. **YouTube-iframe laadt direct** (trackers vóór klik), geen facade.
8. Typo in id/anker: `gallerij` (dubbel l) overal consequent, dus werkt,
   maar slordig. In deze versie behouden als anker, kop is "Gallerij" zoals live.
9. Sterk aan het origineel: semantische HTML, skip-link, alt-teksten,
   JSON-LD (MusicGroup/Event/Product), no-cookie YouTube-embed. Behouden.

## Wat deze versie (museAI-01) doet

- Zelfde echte inhoud als live, placeholders eruit (niets verzonnen;
  bij Daddy Trump in Davos staat eerlijk dat de tekst nog ontbreekt).
- Nieuw affiche-ontwerp: papier/inkt/rood/teal, Fraunces + Archivo,
  genummerde secties, "Genoeg…"-blok, polaroid-gallerij, prijsstickers.
  Geen paarse gradients, geen glaskaarten, geen nep-widgets of nep-cijfers.
- Eén `index.html` + één `style.css`, `content.json` als inhoudsbron in de repo.
- Video pas na klik (facade), formulier faalt niet meer stil: het zet het
  bericht klaar om te kopiëren tot er een echt endpoint is.
- Canonical naar den.bbss.pro, demo op noindex (geen dubbele SEO).
- Foto's staan sinds 22 dec 2026 in de repo onder images/ en de site verwijst lokaal.

## Open punten voor Ben / de band

1. ~~Foto's in de repo zetten~~ — gedaan op 22 dec 2026: 10 bestanden
   onder images/, site verwijst lokaal en is zelfstandig.
2. Formulier-endpoint kiezen (n8n-webhook / Formspree / Web3Forms) of
   e-mailadres aanleveren.
3. Volledige biografieën, blogtekst en liedtekst(en) aanleveren.
4. Agenda bijwerken: nieuwe optredens, of oude als "geweest" labelen.
5. Definitief domein bevestigen (den.bbss.pro of denarrentiefjes.nl)
   vóór indexering aanzetten.
