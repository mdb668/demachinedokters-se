# Openstaande punten

Stand 30-11-2026. Instructie voor Freek: [FREEK.md](FREEK.md).

De site is live (maskindoktorerna.se). Controle: `npm run build && npm run check -- --todos` geeft 0 placeholders en 0 kapotte links. Nieuwe `[TODO …]` niet in zichtbare tekst zetten.

## Klaar
- [x] Site live op https://maskindoktorerna.se (HTTPS)
- [x] Contactgegevens, adres, bereikbaarheid, org.nr, momsnummer en F-skatt ingevuld
- [x] Contactformulier: Web3Forms-key op info@maskindoktorerna.se, getest 30-11-2026 (bericht kwam binnen)
- [x] Mail ontvangen op @maskindoktorerna.se (MX, SPF, autodiscover)
- [x] Integritetspolicy ingevuld (rechtsgrond, bewaartermijn, verwerkers; geen cookies of statistieken)
- [x] Levertijden, prijzen (ronde SEK-bedragen), regio's en Om oss ingevuld
- [x] factoryfreaks.se en factoryfreaks.com doorgestuurd naar maskindoktorerna.se (OVH)
- [x] LinkedIn: profiel en bedrijfspagina Maskindoktorerna
- [x] Google Bedrijfsprofiel aangemaakt (account freek@broers.se)
- [x] Google Search Console: property https://maskindoktorerna.se/ op freek@broers.se, geverifieerd met `public/googleb338d1c4efdd5ad5.html` (niet verwijderen); sitemap ingediend en gelezen (64 pagina's)
- [x] Bing Webmaster Tools: geïmporteerd uit Search Console (freek@broers.se), sitemap gelezen 02-12-2026
- [x] LinkedIn-bedrijfspagina in footer en sameAs (sv en en) en in het Google-bedrijfsprofiel, 02-12-2026
- [x] Mail: DKIM aan (02-12-2026), DMARC `p=none` met rapporten naar info@; TXT `3|welcome` op www bestond niet meer
- [x] Allmänna villkor versie 1.0 (sv en en), gebaseerd op NL-voorwaarden, aangepast aan Zweeds recht; geen garantie op reparaties (02-12-2026). Werkafspraak: bij spoedklus vooraf kort bericht met link naar de voorwaarden
- [x] Allmänna villkor versie 1.1 (sv en en), geldt vanaf 16-12-2026, vervangt versie 1.0
- [x] Zweedse teksten nagelezen en goedgekeurd door een moedertaalspreker; `review`-markering overal weggehaald. Voortaan geen aparte taalcheck, Freek controleert de technische inhoud (16-12-2026)
- [x] Sectie Kunskap (`/kunskap/`, `/en/knowledge/`) met het artikel over maskinförordningen 2027 (16-12-2026)
- [x] Dienstpagina reparatie en aanpassing (`/tjanster/reparation-av-maskiner/`, `/en/services/machine-repair/`); propositie "repareren, aanpassen, verbeteren" op homepage, regio's en verwante diensten; de uitleg over de reparatiedag staat nu op die pagina in plaats van op retrofit (22-12-2026)
- [x] S5-case geschrapt (niet nodig, besluit Freek 30-11-2026)
- [x] Juridische naam blijft "Factory Freaks (enskild firma, Freek Broers)" (`legalName`, Allmänna villkor); naam bij Bolagsverket voorlopig niet wijzigen (besluit Freek 30-11-2026)

## Wacht op anderen
- [ ] Freek: verificatievideo Google Bedrijfsprofiel.

## Nog te doen
- [ ] Allmänna villkor: laten nakijken door een Zweedse jurist (versie 1.1 staat online sinds 16-12-2026).
- [ ] Overeenkomst voor freelancers en het NL-team als onderaannemer: zelfde afspraken als richting klant (aansprakelijkheid, verzekering, garantie, geheimhouding).
- [ ] Verzekering nakijken: aansprakelijkheid incl. schade aan het object waaraan gewerkt wordt en zuivere vermogensschade (productieverlies).

## Inhoud ter bevestiging (overgenomen van de NL-site)
- [x] Felanalys: "eerst weer draaien, daarna de oorzaak" klopt; geen garantie op snelheid, wel ons best doen (FAQ 3 en 10 aangepast, 02-12-2026)
- [x] Eerste bezoek gratis bij verkoop of korte analyse (specialmaskiner); storing/reparatie betaald (retrofit-FAQ). Klopt al zo (02-12-2026)
- [x] Specialmaskiner: bouwen en testen "in onze eigen werkplaats" klopt, ook in Zweden; locatie niet noemen (al zo op de site, 02-12-2026)
- [x] Retrofit: "eerst één dag repareren, verrekend bij een grotere upgrade" klopt (02-12-2026)
- [x] Stöd till underhållsavdelningen: "minimaal zo'n 300 uur, drie dagen per week gedurende drie maanden". Klopt (02-12-2026)
- [x] Robotisering: specificaties cobot-palletiseerder en "TÜV-godkänd". Klopt: inkoop via NL, plaatsing in Zweden (02-12-2026)
- [x] Vanliga frågor 19: "10 tot 50% betere uptime"; vraag 21: partners in de metaalbewerking. Klopt (02-12-2026)
- [x] Homepage: voorbeelden met Coca-Cola en het voedingsbedrijf. Blijft staan: klanten van Reboow uit de tijd dat Freek mede-eigenaar was (02-12-2026)
- [ ] Hero-video: beelden met Reboow-logo en Nederlands bord eruit geknipt (22-12-2026); later vervangen door eigen beelden uit Zweden (Freek). Foto's van NL-site blijven voorlopig staan (02-12-2026)

## Optioneel
- [ ] demachinedokters.se en demachinedokters.eu doorsturen naar maskindoktorerna.se (zie LIVEGANG.md stap 4).
- [ ] Bezoekersstatistieken (eigen token, daarna integritetspolicy bijwerken).
- [ ] Wekelijkse AI-check als pull request.
