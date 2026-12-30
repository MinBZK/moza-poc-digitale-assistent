# PDR-019: De Digitale assistent legt een akkoord van de ondernemer vast in een eigen kroniek

| Veld | Waarde |
|---|---|
| Status | Voorgesteld |
| Datum | 2026-12-30 |
| Beslisser(s) | Projectteam Digitale assistent 2.0 |
| Gerelateerd | [PDR-008](PDR-008-generieke-regelrecht-tool-en-wallet.md) (wallet, toestemming per bron), [PDR-009](PDR-009-sessie-identiteit-host-side.md) (identiteit), [PDR-015](PDR-015-bronnen-standaard-aan-en-tools-na-akkoord.md) (akkoord in het gesprek), [PDR-017](PDR-017-de-digitale-assistent-rekent-niet.md) (geen feiten in logs), [PDR-018](PDR-018-gegevens-bij-de-regel-ophalen.md) (gegevens ophalen) |

## Context

PDR-018 levert gegevens uit bronnen waarvoor geen akkoord nodig is. Voor andere
bronnen, zoals de Business Wallet, moet de ondernemer eerst akkoord geven. In het
gesprek houdt de host dat akkoord per gesprek in het geheugen bij. Buiten het
gesprek is er nog niets.

Team, 30 december 2026: de assistent legt het akkoord zelf vast, met
chronolexografie. Dat is de manier waarop regelrecht handelingen gedateerd
vastlegt in een kroniek en de stand daaruit afleidt.

## Beslissing

1. **De Digitale assistent legt vast dat een akkoord is ontvangen, als feit in een
   eigen kroniek.** Een akkoord in het verzoek van de afnemer telt niet mee.
2. **Intrekken is een nieuw feit** dat naar het akkoord verwijst en vanaf dat
   moment werkt.
3. **De assistent legt elke bevraging van zo'n bron vast,** met een verwijzing
   naar het akkoord en zonder de opgehaalde waarden.
4. **Dit geldt voor bronnen met `toestemming: true`** in de koppeltabel van
   PDR-018.
5. **De kroniek gebruikt de cel van regelrecht** (`packages/cel`).
6. **De bouw begint nadat een jurist de open punten heeft beantwoord.**

### Wat in de kroniek staat

| Feit | Velden |
|---|---|
| Akkoord ontvangen | KvK-nummer, wie het akkoord gaf en in welke rol, bron, doel (het regelwerk), versie van de vraagtekst |
| Intrekking ontvangen | verwijzing naar het akkoord, wie introk en in welke rol, de dag |
| Bron bevraagd | verwijzing naar het akkoord, gevraagde invoer, gelukt of niet |

- De assistent ziet alleen dat een antwoord binnenkomt. Daarom heten de feiten
  "ontvangen".
- Een akkoord geldt voor één bron en één doel.
- De cel zet het volgnummer en het tijdstip. Er wordt niets overschreven.
- De intrekking gebruikt geen `revokes`. Dat werkt in regelrecht terug tot het
  begin, en een eerdere bevraging zou dan achteraf zonder akkoord zijn gedaan.
- Een reductie leest de kroniek en geeft het antwoord `akkoord_geldt` voor een
  KvK-nummer, bron en doel.
- De vorm van de feiten staat in een regelwerk. Tot een bepaling is aangewezen, is
  dat beleid dat als fictief is gemarkeerd.

### Hoe het werkt

1. `POST /gegevens` meldt `geen_akkoord` als de kroniek geen geldig akkoord bevat.
   De bron wordt dan niet bevraagd.
2. De host levert de vraagtekst met een versie. De afnemer stelt de vraag aan de
   ondernemer.
3. De afnemer stuurt het antwoord naar `POST /akkoord` en herhaalt het verzoek.
4. De ondernemer kan het akkoord inzien en intrekken (`POST /akkoord/intrekken`).

### De bouw

De cel is een Rust-bibliotheek zonder eigen dienst en zit niet in het WASM-pakket
van `engine-v0.3.0`. `services/akkoord/` wordt een klein Rust-programma met de cel
van een vaste commit van regelrecht. Alleen de host kan het aanroepen. De engine
draait daarin om de eigen kroniek te lezen en rekent geen regels van de afnemer
uit. De kroniek is een bestand met één schrijver.

Op 30 december 2026 is dit geprobeerd met commit `c9decca8c` en fictief beleid,
met alleen de feiten voor akkoord en intrekking. De cel gaf het verwachte antwoord
zonder akkoord, na het akkoord, na de intrekking, na een nieuw akkoord op dezelfde
dag en na een herstart. Een andere bron, een ander doel of een andere onderneming
gaf geen geldig akkoord. Een akkoord zonder bron werd geweigerd. Het vastleggen van
een bevraging en van wie het akkoord gaf, is niet geprobeerd.

## Alternatieven overwogen

- **De afnemer meldt het akkoord per verzoek.** Dat vraagt geen opslag. De host kan
  dan niet nagaan of en wanneer het akkoord is gegeven, en een intrekking is niet
  vastgelegd. Niet gekozen.
- **Het akkoord in het geheugen van de host of in een gewone tabel.** Het geheugen
  gaat bij een herstart verloren. Een tabel met de laatste stand laat niet zien wat
  eerder gold. Niet gekozen.
- **Een eigen kroniek in Python, zonder de cel van regelrecht.** Dat houdt de
  repository bij één taal. De regels over volgorde en verwijzen worden dan een
  tweede keer gebouwd. Niet gekozen.
- **Akkoord vastleggen voor alle bronnen, ook KvK en BAG.** Dat geeft één werkwijze.
  Voor openbare gegevens legt de assistent dan meer vast dan nodig lijkt. Niet
  gekozen, onder voorbehoud van het antwoord van de jurist.

## Consequenties

- **De assistent bewaart gegevens over een onderneming.** De kroniek laat zien voor
  welke regeling een onderneming gegevens liet ophalen. PDR-017 houdt feiten uit
  logs, audit en telemetrie van de host. De kroniek is een bewuste uitzondering op
  die lijn en bevat geen opgehaalde waarden en geen uitkomsten.
- **Een inlog blijft nodig.** De header is geen authenticatie (PDR-009). Zonder
  inlog staat alleen vast dat een akkoord is gemeld. Dat de ondernemer het gaf, is
  dan niet aan te tonen.
- **De kroniek moet een herstart en een nieuwe uitrol overleven.** Dat vraagt
  blijvende opslag en één draaiende cel per omgeving. `docs/deploy-zad.md`
  beschrijft nog geen opslag.
- **Er komt een tweede taal in de repository,** met een eigen bouwstap. Regelrecht
  verandert de cel nog vaak; een nieuwe commit wordt met de hand overgenomen, na de
  tests van `akkoord/`.
- **Het akkoord in het gesprek verandert niet** (PDR-008, PDR-015).
- **Er is nog niets gebouwd.** De proef staat niet in deze repository.

**Open punten**

- Welke bepaling schrijft het akkoord voor, en is het toestemming in de zin van de
  AVG? Dat bepaalt voor welke bronnen het nodig is en welke velden het feit krijgt.
  Beslist: een jurist.
- Hoe lang blijft een feit in de kroniek staan, en hoe verhoudt een kroniek die
  alleen groeit zich tot het verwijderen van persoonsgegevens? Beslist: een jurist.
- Wie mag namens de onderneming akkoord geven? Beslist: een jurist.
- Van welke organisatie is de cel? In de chronolexografie van regelrecht is een cel
  een organisatie die zelf vastlegt. Beslist: het team.
