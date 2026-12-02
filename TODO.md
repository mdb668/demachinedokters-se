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
- [x] S5-case geschrapt (niet nodig, besluit Freek 30-11-2026)
- [x] Juridische naam blijft "Factory Freaks (enskild firma, Freek Broers)" (`legalName`, Allmänna villkor); naam bij Bolagsverket voorlopig niet wijzigen (besluit Freek 30-11-2026)

## Wacht op anderen
- [ ] Mike: DKIM, twee CNAME-records (selector1 en selector2) in Cloudflare. Daarna DKIM aanzetten in security.microsoft.com/dkimv2.
- [ ] Mike: DMARC-record toevoegen.
- [ ] Mike: TXT-record `3|welcome` op www weghalen.
- [ ] Freek: verificatievideo Google Bedrijfsprofiel.

## Nog te doen
- [ ] Zweedse teksten laten nakijken door een moedertaalspreker; daarna `review` leegmaken (63 bestanden).
- [ ] Allmänna villkor enligt svensk rätt (nu een tussentekst: offerte en orderbevestiging gelden).

## Inhoud ter bevestiging (overgenomen van de NL-site)
- [ ] Felanalys: storingsdienst ("eerst weer draaien, daarna de oorzaak"). Geldt dat ook in Zweden?
- [ ] Specialmaskiner: "eerste bezoek gratis" en "bouwen en testen in onze eigen werkplaats" (die staat in Nederland).
- [ ] Retrofit: "eerst één dag repareren, verrekend bij een grotere upgrade".
- [ ] Stöd till underhållsavdelningen: "minimaal zo'n 300 uur, drie dagen per week gedurende drie maanden".
- [ ] Robotisering: specificaties cobot-palletiseerder en "TÜV-godkänd".
- [ ] Vanliga frågor 19: "10 tot 50% betere uptime"; vraag 21: partners in de metaalbewerking.
- [ ] Homepage: voorbeelden met Coca-Cola en het voedingsbedrijf.
- [ ] Hero-video en foto's komen van de Nederlandse site; eigen beeld als dat er is.

## Optioneel
- [ ] demachinedokters.se en demachinedokters.eu doorsturen naar maskindoktorerna.se (zie LIVEGANG.md stap 4).
- [ ] Bezoekersstatistieken (eigen token, daarna integritetspolicy bijwerken).
- [ ] Social media in de instellingen: LinkedIn-bedrijfspagina toevoegen; LinkedIn ook koppelen in het Google-profiel.
- [ ] Wekelijkse AI-check als pull request.
