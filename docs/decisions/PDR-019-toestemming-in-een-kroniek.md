# PDR-019: Toestemming van de ondernemer staat als feit in de kroniek van de verwerkingsverantwoordelijke

| Veld | Waarde |
|---|---|
| Status | Voorgesteld |
| Datum | 2026-12-30 |
| Beslisser(s) | Projectteam Digitale assistent 2.0 |
| Gerelateerd | [PDR-008](PDR-008-generieke-regelrecht-tool-en-wallet.md) (wallet, toestemming per bron), [PDR-009](PDR-009-sessie-identiteit-host-side.md) (identiteit), [PDR-015](PDR-015-bronnen-standaard-aan-en-tools-na-akkoord.md) (akkoord in het gesprek), [PDR-017](PDR-017-de-digitale-assistent-rekent-niet.md) (geen feiten in logs), [PDR-018](PDR-018-gegevens-bij-de-regel-ophalen.md) (gegevens ophalen) |

## Context

PDR-018 levert gegevens uit bronnen waarvoor geen akkoord nodig is. Voor een
andere bron, zoals de Business Wallet, is toestemming in de zin van de AVG een
mogelijke grondslag. De verwerkingsverantwoordelijke moet die toestemming dan
kunnen aantonen (artikel 7, eerste lid) en de betrokkene kan haar altijd intrekken
(artikel 7, derde lid). In het gesprek houdt de host een akkoord per gesprek in het
geheugen bij. Dat is na een herstart weg.

Team, 30 december 2026: leg de toestemming vast met chronolexografie en modelleer
de AVG daarvoor in RegelRecht. Chronolexografie is de manier waarop regelrecht
handelingen gedateerd vastlegt in een kroniek en de stand daaruit afleidt.

## Beslissing

1. **Deze PDR geldt alleen voor een bron waarvoor toestemming in de zin van de AVG
   de grondslag is.** Voor andere bronnen wordt geen toestemming gevraagd of
   vastgelegd.
2. **De cel is de verwerkingsverantwoordelijke** (AVG, artikel 4, punt 7). De
   Digitale assistent is het systeem waarmee die organisatie vastlegt.
3. **Toestemming, intrekking en elke bevraging van de bron zijn feiten in de
   kroniek.** Een toestemming in het verzoek van de afnemer telt niet mee.
4. **De vorm van de feiten volgt uit de AVG,** als regelwerk in RegelRecht.
5. **De bewaartermijn staat in beleid van de verwerkingsverantwoordelijke.** De
   engine berekent daaruit de dag waarop de termijn eindigt.
6. **Gegevens die naar een persoon of onderneming wijzen, staan buiten de
   kroniek.** De kroniek bevat een willekeurige verwijzing.
7. **De bouw begint nadat de vragen over grondslag en verwerkingsverantwoordelijke
   zijn beantwoord.** Is toestemming voor geen enkele bron de grondslag, dan
   vervalt deze PDR.

### Wie de cel is

| Partij | Rol | Kroniek voor deze feiten |
|---|---|---|
| Verwerkingsverantwoordelijke | vraagt toestemming en toont haar aan | ja |
| Ondernemer | geeft toestemming en trekt haar in; staat in het feit als degene die handelde | nee |
| Digitale assistent en portaal | systeem | nee |
| Beheerder of hostingpartij | verwerker | nee |

Welke organisatie dit is, hangt af van het doel. Voor oriëntatie in MijnOverheid
Zakelijk gaat het team uit van de aanbieder van MijnOverheid Zakelijk. Bij een
aanvraag ligt de organisatie die daarop beslist voor de hand. Zijn organisaties
samen verantwoordelijk (artikel 26), dan legt elke organisatie de eigen handelingen
vast in de eigen kroniek. Tot de bevestiging gebruikt een proef een fictieve
aanbieder.

### Wat in de kroniek staat

| Feit | Velden |
|---|---|
| Toestemming ontvangen | verwijzing, bron, doel (het regelwerk), versie van de vraagtekst |
| Intrekking ontvangen | verwijzing naar de toestemming, de dag |
| Bron bevraagd | verwijzing naar de toestemming, gevraagde invoer, gelukt of niet |

- De organisatie neemt waar dat een antwoord binnenkomt. Daarom heten de feiten
  "ontvangen".
- Een toestemming geldt voor één bron en één doel.
- De intrekking werkt vanaf het moment van intrekken. De AVG laat de
  rechtmatigheid van een eerdere verwerking in stand. Daarom gebruikt het feit geen
  `revokes`, dat in regelrecht terugwerkt tot het begin.
- Opgehaalde waarden staan niet in de kroniek.
- Een reductie leest de kroniek en geeft het antwoord `toestemming_geldt` voor een
  verwijzing, bron en doel.

### Bewaren en verwijderen

De AVG noemt geen termijn. Gegevens blijven niet langer bewaard dan nodig is voor
het doel (artikel 5, eerste lid, onder e). In het regelwerk is dat een open norm. Het
beleid van de verwerkingsverantwoordelijke vult haar in, of verwijst naar een andere
wet of een selectielijst.

Een tabel naast de kroniek koppelt de verwijzing aan het KvK-nummer en aan degene
die handelde, met de rol. Eindigt de termijn, dan verwijdert de organisatie de rij uit
die tabel. De kroniek verandert niet.

De cel van regelrecht kan zelf niets verwijderen. Zij heeft daar geen functie voor en
weigert een kroniek waarin een volgnummer ontbreekt (`packages/cel`, commit
`c9decca8c`). Verwijderen op grond van een wet staat bij regelrecht als open vraag.
Het team legt het daar als wens neer.

### Hoe het werkt

1. `POST /gegevens` meldt `geen_akkoord` als de kroniek geen geldige toestemming
   bevat. De bron wordt dan niet bevraagd.
2. De host levert de vraagtekst met een versie. De afnemer stelt de vraag aan de
   ondernemer.
3. De afnemer stuurt het antwoord naar `POST /toestemming` en herhaalt het verzoek.
4. De ondernemer ziet welke toestemmingen gelden en trekt ze in
   (`POST /toestemming/intrekken`). Intrekken is even eenvoudig als geven (artikel
   7, derde lid).

### De bouw

De cel is een Rust-bibliotheek zonder eigen dienst en zit niet in het WASM-pakket
van `engine-v0.3.0`. `services/toestemming/` wordt een klein Rust-programma met de
cel van een vaste commit van regelrecht. Alleen de host kan het aanroepen. De engine
draait daarin om de kroniek te lezen en de bewaartermijn te berekenen, en rekent geen
regels van de afnemer uit. De kroniek is een bestand met één schrijver.

De volgorde is:

1. Artikel 5, 7 en 17 van de AVG modelleren in RegelRecht, met een fictieve termijn
   in beleid dat als fictief is gemarkeerd. In het corpus is geen regelwerk van de
   AVG gevonden. Het schema kent de laag `EU_VERORDENING`.
2. De cel, de reductie en de tabel met verwijzingen, met een fictieve aanbieder.
3. De routes in de host.

Op 30 december 2026 zijn toestemming en intrekking geprobeerd met commit
`c9decca8c` en fictief beleid, met het KvK-nummer in het feit. De cel gaf het
verwachte antwoord zonder toestemming, na het geven, na het intrekken, na opnieuw
geven op dezelfde dag en na een herstart. Een andere bron, een ander doel of een
andere onderneming gaf geen geldige toestemming. De bewaartermijn, de verwijzing, de
bevraging als feit en het regelwerk van de AVG zijn niet geprobeerd.

## Alternatieven overwogen

- **De afnemer meldt de toestemming per verzoek.** Dat vraagt geen opslag. De
  verwerkingsverantwoordelijke kan de toestemming dan niet aantonen. Niet gekozen.
- **Het geheugen van de host of een gewone tabel met de laatste stand.** Het geheugen
  gaat bij een herstart verloren. Een tabel met de laatste stand laat niet zien wat
  eerder gold. Niet gekozen.
- **Een eigen kroniek in Python, zonder de cel van regelrecht.** Dat houdt de
  repository bij één taal. De regels over volgorde en verwijzen worden dan een
  tweede keer gebouwd. Niet gekozen.
- **Toestemming vragen voor alle bronnen, ook KvK en BAG.** Dat geeft één werkwijze.
  Is er een andere grondslag, dan wekt de vraag de indruk van een vrije keuze die er
  niet is. Niet gekozen.
- **Verwijderen in de cel bouwen.** De kroniek bevat dan een feit dat een
  vastlegging is verwijderd en op welke grond. Dat vraagt een wijziging van
  regelrecht. Nu niet gekozen; het is de wens uit "Bewaren en verwijderen".

## Consequenties

- **De organisatie bewaart voor welke regeling een onderneming gegevens liet
  ophalen.** PDR-017 houdt feiten uit logs, audit en telemetrie van de host. De
  kroniek is een uitzondering op die lijn, zonder opgehaalde waarden en zonder
  uitkomsten.
- **Een inlog blijft nodig.** De header is geen authenticatie (PDR-009). Zonder
  inlog staat alleen vast dat een toestemming is gemeld.
- **De kroniek en de tabel moeten een herstart en een nieuwe uitrol overleven.** Dat
  vraagt blijvende opslag en één draaiende cel per omgeving. `docs/deploy-zad.md`
  beschrijft nog geen opslag. Een reservekopie van de tabel volgt dezelfde
  bewaartermijn.
- **Er komt een tweede taal in de repository,** met een eigen bouwstap. Regelrecht
  verandert de cel nog vaak; een nieuwe commit wordt met de hand overgenomen, na de
  tests van `toestemming/`.
- **Het akkoord in het gesprek verandert niet** (PDR-008, PDR-015).
- **Er is nog niets gebouwd.** De proef staat niet in deze repository.

**Open punten**

Voor de jurist of privacy officer van MijnOverheid Zakelijk:

- Wie is verwerkingsverantwoordelijke als MijnOverheid Zakelijk voor een ondernemer
  gegevens ophaalt om te laten zien welke regels gelden, en wat is de grondslag?
- Is er een bron waarvoor toestemming de juiste grondslag is? Overweging 43 van de
  AVG noemt een overheidsinstantie als voorbeeld van een wanverhouding waarbij
  toestemming geen geldige grondslag hoort te zijn.
- Geldt dit ook voor een rechtspersoon? De AVG gaat niet over gegevens van
  rechtspersonen (overweging 14). Voor een eenmanszaak kan zij wel gelden.
- Welke bewaartermijn geldt, en op grond waarvan?
- Is wat in de kroniek overblijft na het verwijderen van de rij nog een
  persoonsgegeven? Datum, bron en doel kunnen samen naar iemand wijzen.
- Wie mag namens een onderneming toestemming geven?
