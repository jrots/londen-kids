# Op ontdekking in Londen

Een Nederlandstalige Mac-app waarmee kinderen van 4 tot 7 jaar Londen ontdekken: een getekende kaart, plekjes die worden voorgelezen, echte foto's, een stickerboek en een bussenspel in 3D.

**[Download de nieuwste versie](../../releases/latest)** (macOS 12.3 of nieuwer, Apple Silicon en Intel). Open de `.dmg` en sleep Londen naar Programma's. De app is ondertekend en door Apple gecontroleerd (notarized).

De kaart, de plekjes, de stem en de foto's werken zonder internet. Het bussenspel en de lettertypes worden van internet geladen.

## Je eigen reis inladen

Standaard zegt de app "Dag 1" tot "Dag 5" en heten de kinderen Leeuw en Konijn. Met een **reisbestand** maak je er je eigen reis van: startdatum (dan telt de app de nachtjes af), namen van de kinderen, adres, uren en tips.

1. Download [voorbeeld-reis.json](voorbeeld-reis.json) en pas het aan in een teksteditor.
2. Kies in de app **Archief › Reisbestand laden…** (⌘O), of ga naar **Stickers › Voor mama en papa › Reisbestand laden**.

Het reisbestand blijft op je eigen Mac en wordt nergens naartoe gestuurd. Verwijderen kan op dezelfde plek.

| Veld | Wat het doet |
| --- | --- |
| `app`, `v` | Altijd `"londen-kids"` en `1` |
| `start` | Eerste dag van de reis, `jjjj-mm-dd` |
| `kids` | 1 tot 4 kinderen: `id` (kleine letters), `n` (naam), `ic` (`lion2` of `bunny`), `c` (kleur), `easy` (makkelijker spel), `auto` (alles vanzelf voorlezen) |
| `places` | Per plekje: `t` (uur), `en` (adres), `lat` en `lon`, `par` (info voor ouders) |
| `tips` | Tip voor ouders per dag, in volgorde |

De namen van de plekjes: `shuttle1`, `rux`, `home`, `cov`, `nhm`, `lights`, `guard`, `peli`, `ben`, `leaden`, `ham`, `leedsL`, `leeds`, `shuttle2`, `ww`, `diana`, `eye`, `traf`, `p934`, `ltm`, `lego`, `sci`, `tower`, `bm`.

Namen uit je reisbestand worden niet voorgelezen met de opgenomen stem; daar zegt de app gewoon "Goed zo!".

## Bronnen

- Foto's: Wikimedia Commons. Maker en licentie staan onder elke foto in de app.
- Klok van Big Ben: opname van 1 januari 1945, publiek domein, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Westminster_chimes_(1_January_1945).wav).
- Stem: Azure AI Speech (Dena, Vlaams).
- Spel: [three.js](https://threejs.org) (MIT).

Uren en tickets kunnen veranderen: kijk ze altijd na voor je vertrekt. Deze app is niet verbonden met de plekken die erin staan.
