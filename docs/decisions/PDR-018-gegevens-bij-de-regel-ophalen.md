# PDR-018: De Digitale assistent haalt gegevens bij de regel op, en de repository wordt daarop ingedeeld

| Veld | Waarde |
|---|---|
| Status | Voorgesteld |
| Datum | 2026-12-30 |
| Beslisser(s) | Projectteam Digitale assistent 2.0 |
| Gerelateerd | [PDR-008](PDR-008-generieke-regelrecht-tool-en-wallet.md) (oude engine, wallet, toestemming per bron), [PDR-009](PDR-009-sessie-identiteit-host-side.md) (identiteit), [PDR-011](PDR-011-foutmeldingen-catalogus.md) (foutcatalogus), [PDR-014](PDR-014-chat-geparkeerd-tot-de-vertaling-naar-wet-klopt.md) (gesprek geparkeerd), [PDR-015](PDR-015-bronnen-standaard-aan-en-tools-na-akkoord.md) (bronnen en akkoord), [PDR-016](PDR-016-uitleg-in-gewone-taal-uit-de-beslisgraaf.md) (uitleg), [PDR-017](PDR-017-de-digitale-assistent-rekent-niet.md) (rekenen bij de afnemer) |

Het nummer PDR-018 is eerder gebruikt voor een concept in PR #78 (clientcontract).
Dat concept is niet aangenomen (PDR-017). Dit document staat daar los van.

## Context

De repository is gebouwd rond een gesprek tussen een taalmodel en vijf
overheidsbronnen. PDR-014 parkeert dat gesprek en PDR-017 legt het rekenen bij
de afnemer; beide hebben de status Voorgesteld. De nieuwe opdracht van het team
(8 december 2026) is gegevens ophalen voor de regelrecht-engine.

Een regelwerk kan een gegeven van buiten vragen (`source: {}`). Heeft de engine
daar geen waarde voor, dan is de invoer onbekend en noemt de engine het
regelwerk en de invoer. De Digitale assistent kan dat gegeven ophalen bij de
bron. Het traject over de inschrijving in het handelsregister stelt voor de
koppeling met KvK en BAG bij de Digitale assistent te leggen
(`MinBZK/regelrecht-corpus`, branch `traject/kvk-kandidaten-a88b8416`, PDR 04,
Voorgesteld).

De code is daar nog niet op ingericht:

- **Bron en transport zitten in één bestand.** `services/mcp/kvk/server.py`
  (1058 regels) bevat de KvK-aanroepen, de BAG-aanroepen, de mockgegevens en
  de MCP-server.
- **Ophalen hangt aan het gesprek.** `regelrouting.py`, `regelloop.py` en
  `feiten.py` worden door `vlam_host.py` (2818 regels) gebruikt en geven
  gegevens de namen van het gesprek.
- **Het ophalen werkt met de oude engine.** De lus roept `poc-machine-law` aan
  via `services/mcp/regelrecht/server.py`.

## Beslissing

1. **De Digitale assistent levert de afnemer gegevens bij een regel, met
   herkomst,** via een nieuwe route `POST /gegevens`.
2. **De regelrecht-engine draait bij de afnemer.** Deze repository gebruikt een
   vaste release van de engine in de ketentest. In de dienst draait de engine
   alleen binnen de cel van beslissing 5, om de eigen kroniek te lezen. De dienst
   rekent geen regels van de afnemer uit.
3. **Een koppeltabel zegt per regelwerk en per invoer waar het gegeven vandaan
   komt.** De tabel is YAML en gebruikt de sleutels van
   `corpus/demo/bindings.yaml` in regelrecht, aangevuld met `soort` en
   `toestemming`. `POST /gegevens` staat los van de vorm van de tabel.
4. **De assistent geeft de geregistreerde waarde door.** Een afleiding of
   vergelijking die voor de regel telt, staat in het regelwerk.
5. **De Digitale assistent legt het akkoord van de ondernemer zelf vast, als feit
   in een eigen kroniek (chronolexografie).** Intrekken is een nieuw feit. Bij
   elk verzoek volgt uit de kroniek of er een akkoord geldt. Een akkoord in het
   verzoek van de afnemer telt niet mee.
6. **De route bewaart en logt geen opgehaalde waarden.**
7. **De bronnen, het ophalen en het akkoord krijgen een eigen map:**
   `services/bronnen/`, `services/gegevens/` en `services/akkoord/`. Het gesprek en de uitleg volgen later.

### Hoe het ophalen werkt

1. De afnemer rekent. De engine meldt per ontbrekend gegeven het regelwerk en
   de invoer.
2. De afnemer stuurt die lijst naar `POST /gegevens`.
3. De host leest het KvK-nummer uit de header `X-Test-User` en toetst het aan de
   lijst met toegestane nummers (PDR-009). Zonder geldig nummer volgt 401. Een
   KvK-nummer in de body wordt genegeerd.
4. De host zoekt elke invoer op in de koppeltabel. Vraagt de bron een akkoord,
   dan vraagt de host aan de cel of er een geldt. Zonder akkoord bevraagt de host
   de bron niet en meldt `geen_akkoord`.
5. Bij `geen_akkoord` legt de afnemer de vraag aan de ondernemer voor, stuurt het
   antwoord naar `POST /akkoord` en herhaalt stap 2.
6. De afnemer registreert de rijen met `registerDataSourceForLaw` en rekent
   opnieuw. Meldt de engine daarna nieuwe invoer, dan herhaalt de afnemer dit.

Verzoek:

```json
{
  "invoer": [
    { "regelwerk": "handelsregisterwet_2007", "naam": "totaal_aantal_vestigingen" }
  ],
  "parameters": {}
}
```

Antwoord:

```json
{
  "bronnen": [
    {
      "regelwerk": "handelsregisterwet_2007",
      "naam": "KVK",
      "sleutel": "kvk_nummer",
      "rijen": [{ "kvk_nummer": "…", "totaal_aantal_vestigingen": 2 }],
      "herkomst": {
        "totaal_aantal_vestigingen": { "soort": "registratie", "opgehaald_op": "…" }
      }
    }
  ],
  "niet_geleverd": []
}
```

- Elke groep in `bronnen` past op één aanroep van
  `registerDataSourceForLaw(regelwerk, naam, sleutel, rijen)`. De rij gebruikt de
  invoernaam van het regelwerk.
- `parameters` bevat waarden waarop een bron zoekt en die de sessie niet kent,
  zoals een vestigingsnummer of een adres dat een ander regelwerk afleidt.
- `niet_geleverd` noemt per invoer de reden: `geen_akkoord`, `geen_koppeling`,
  `sleutel_ontbreekt`, `bron_niet_bereikbaar`, `onbekend_bij_bron` of `opgave`.
  Deze redenen horen bij een geslaagd antwoord. Fouten van de route zelf komen
  uit de catalogus (PDR-011).
- Bij `opgave` geeft de ondernemer het gegeven. De afnemer vraagt dat uit en
  registreert het zelf. Een correctie op een registergegeven registreert de
  afnemer als tweede bron met een hogere `priority`. Beide gaan niet langs de
  host.

De PR die de route bouwt, legt de definitieve vorm vast.

### Het akkoord in de kroniek

De Digitale assistent krijgt een cel: een eigen kroniek met gedateerde
vastleggingen, waaruit de cel vragen beantwoordt. De cel is `packages/cel` van
regelrecht. De kroniek groeit alleen; er wordt niets overschreven.

- **Akkoord.** Het feit noemt het KvK-nummer, de bron, het doel (het regelwerk) en
  de versie van de vraagtekst. De cel zet het volgnummer en het tijdstip. Een
  akkoord geldt voor één bron en één doel. Opgehaalde waarden staan er niet in.
- **Intrekking.** Een nieuw feit dat naar het akkoord verwijst, met de dag. Vanaf
  dat moment bevraagt de host de bron niet meer. Het eerdere akkoord blijft
  staan, zodat na te gaan is dat een eerdere bevraging met akkoord gebeurde.
  Daarom gebruikt de intrekking geen `revokes`: dat werkt in regelrecht terug
  tot het begin.
- **Geldt er een akkoord?** Een reductie leest de kroniek en geeft het antwoord
  `akkoord_geldt` voor een KvK-nummer, bron en doel.
- **De vorm** van de twee feiten staat in een regelwerk. Een bepaling die dit
  akkoord voorschrijft, is nog niet aangewezen. Tot die er is, gebruikt de cel
  beleid dat als fictief is gemarkeerd.

De host levert de vraagtekst en de versie ervan, zodat vastligt waarop de
ondernemer antwoordde. De afnemer toont de vraag en stuurt het antwoord door
(`POST /akkoord`, intrekken via `POST /akkoord/intrekken`).

De cel is een Rust-bibliotheek zonder eigen dienst en zit niet in het WASM-pakket
van `engine-v0.3.0`. `services/akkoord/` wordt daarom een klein Rust-programma dat
de cel van een vaste commit van regelrecht gebruikt en dat alleen de host kan
aanroepen. De kroniek is een bestand met één schrijver.

Dit is op 30 december 2026 geprobeerd met de cel van regelrecht op commit
`c9decca8c`, met fictief beleid. De cel gaf het verwachte antwoord zonder akkoord,
na het akkoord, na de intrekking, na een nieuw akkoord op dezelfde dag en na een
herstart. Een andere bron, een ander doel of een andere onderneming gaf geen
geldig akkoord. Een akkoord zonder bron werd geweigerd.

### Wat het regelwerk nodig heeft

Het voorbeeld werkt nog niet met het huidige model. Artikel 11 van de
Handelsregisterwet vraagt nu één parameter, `heeft_meerdere_vestigingen`. Voor
deze route vraagt het model het aantal vestigingen als invoer met `source: {}`,
en staat de vergelijking met één in de regel (beslissing 4). Die wijziging is aan
het traject.

De engine zoekt een rij op met de waarden die de afnemer bij het rekenen
meegeeft. De afnemer geeft daarom ook het KvK-nummer mee. Roept een ander
regelwerk de regel aan, dan geeft dat regelwerk het nummer door. Ontbreekt het,
dan vindt de engine de rij niet en blijft de invoer onbekend.

### De koppeltabel

```yaml
handelsregisterwet_2007:
  totaal_aantal_vestigingen:
    service: KVK
    kind: table
    table: vestigingen
    field: totaalAantalVestigingen
    select_on:
      - name: kvkNummer
        value: $kvk_nummer
    absent: unknown
    soort: registratie
    toestemming: true
```

- `service`, `kind`, `field`, `select_on` en `absent` betekenen hetzelfde als in
  `bindings.yaml`. `table` is hier het onderdeel van de API, in het voorbeeld
  `/basisprofielen/{kvkNummer}/vestigingen`.
- `kind` is `table` voor een bron en `claim` voor een gegeven dat de ondernemer
  geeft. De andere soorten uit `bindings.yaml` worden niet gebruikt.
- `select_on` verwijst naar het KvK-nummer uit de sessie, naar `parameters` uit
  het verzoek, of naar een invoer van hetzelfde regelwerk in deze tabel. Loopt
  dat laatste via een andere bron, dan is voor beide bronnen akkoord nodig.
- `absent` zegt wat het betekent als de bron antwoordt en het gegeven er niet
  is: `unknown` (onbekend), `null` (er is geen) of `0` (RFC-036 van regelrecht).
  `null` kan alleen als het regelwerk de invoer `nullable` noemt; anders weigert
  de engine de rij.
- Een storing, een time-out of een ontbrekend akkoord is altijd onbekend, welke
  waarde `absent` ook heeft.
- `soort` is de herkomst zoals `regelrouting.py` die kent: `identiteit`,
  `registratie`, `attestatie` of `opgave`.

Regelrecht beschrijft deze sleutels in de kop van `bindings.yaml`. Het bestand
hoort bij de demo; er is geen schema of RFC die het formaat vastlegt. In de open
vragen over chronolexografie staat als mogelijkheid dat gegevens van buiten
alleen nog via een cel komen en dat de tabel vervalt. Daarom geldt:

- het team werkt het formaat hier uit, met `soort` en `toestemming`, en legt het
  daarna als voorstel voor aan regelrecht (team, 30 december 2026);
- een schema naast `koppeling.yaml` beschrijft en toetst het formaat dat deze
  repository gebruikt;
- het verzoek en het antwoord van `POST /gegevens` bevatten geen sleutels uit de
  tabel. Verandert of vervalt de tabel, dan merkt de afnemer dat niet.

Een wallet is een bron in deze tabel, zoals de Business Wallet nu in
`regelrouting.py` staat (een mock, PDR-008). De Digitale assistent bouwt en
beheert zelf geen wallet: ondertekende attestaties, sleutelbeheer en
certificering vallen buiten deze PoC.

### De ketentest

De gewone tests draaien zonder engine en toetsen het antwoord van
`POST /gegevens` met vaste testgegevens. Daarnaast komt er één ketentest, die
alleen in CI draait:

1. De test haalt het WASM-pakket van een vaste release van regelrecht op
   (`engine-v0.3.0`) en vergelijkt het met een controlegetal in deze repository.
2. De test rekent in Node een klein testregelwerk. De invoer is onbekend.
3. De test stuurt de gemelde invoer naar `POST /gegevens`, registreert de rijen
   en rekent opnieuw. De uitkomst is bekend en klopt.
4. De test herhaalt dit voor een ontbrekend akkoord, een storing van de bron en
   invoer die in een ander regelwerk ontbreekt.

De bronnen in deze test zijn vaste testgegevens. Node staat alleen in CI en komt
niet in het image. Het testregelwerk staat bij de test en maakt de test
onafhankelijk van het model van de Handelsregisterwet.

Stap 2 en 3 zijn op 30 december 2026 geprobeerd met `engine-v0.3.0`, met
handmatig gemaakte rijen in plaats van `POST /gegevens`. De engine meldde het
regelwerk en de naam van de ontbrekende invoer, ook als die in een ander
regelwerk zat, en rekende met de rij de verwachte uitkomst uit. Een tweede bron
met een hogere `priority` ging voor.

### De KvK-gegevens

Team, 30 december 2026: de route ondersteunt twee bronnen voor de KvK-gegevens.
Beide hebben de vorm van de KvK Basisprofiel API, dus `bronnen/kvk.py` en de
koppeltabel zijn voor beide gelijk. Het basisadres staat per omgeving in de
configuratie, en `herkomst` noemt welke bron is gebruikt.

- **KvK Test API** (`api.kvk.nl/test/api`), met de testbedrijven van de KvK. Voor
  testnummer 68750110 levert `/basisprofielen/{kvkNummer}/vestigingen` een
  `totaalAantalVestigingen` van 2 (bevraagd op 30 december 2026).
- **Een KvK-mock,** voor de fictieve ondernemingen van `moza-portaal`. De mock
  achter `API_URL_KVK_MOCK` levert nu alleen de organisaties bij een persoon
  (`/mijnoverheid/mijnorganisaties`). Voor deze route moet een mock ook de
  vestigingen leveren.

### De indeling

```
services/
  bronnen/       kvk.py, bag.py, herkomst.py; zonder transport
  gegevens/      koppeling.yaml met schema, koppeling.py, ophalen.py
  akkoord/       de cel: regelwerk, reducties en het Rust-programma
  host/          routes /gegevens en /akkoord; verder ongewijzigd
  mcp/  cli/     ongewijzigd, behalve de KvK-server
```

| Nu | Straks |
|---|---|
| KvK- en BAG-aanroepen in `services/mcp/kvk/server.py` | `bronnen/kvk.py` en `bronnen/bag.py`; de MCP-server houdt de tools en gebruikt deze modules |
| `regelrouting.py`, `regelloop.py`, `feiten.py` in `services/host/` | blijven bij het gesprek en vervallen met de oude engine; `gegevens/` is nieuwe code |
| het akkoord per gesprek in het geheugen van `vlam_host.py` | blijft bij het gesprek; de route gebruikt de kroniek |
| de afleidingen `is_woonfunctie` en telen in een kas | blijven bij het gesprek; `bronnen/` geeft de geregistreerde waarde |
| `services/cli/kvk-cli` | blijft een zelfstandig Bash-script, zodat de vergelijking van PDR-005 blijft gelden |
| `services/mcp/netbeheerder/`, `koop/`, `rvo/` | blijven staan tot een regelwerk ze nodig heeft |

### Volgorde

Elke stap is een eigen PR.

1. **`bronnen/`.** KvK en BAG uit de MCP-server halen. De antwoorden van de tools
   blijven gelijk. Twee dingen veranderen: de cache van KvK-profielen vervalt of
   blijft binnen één aanroep, en de logregel van de BAG-aanroep bevat geen
   postcode en huisnummer meer.
2. **`akkoord/`.** De cel, de twee feiten, de reductie en de routes voor akkoord
   en intrekken.
3. **`gegevens/` en `POST /gegevens`,** met de eerste invoer van het
   handelsregistertraject, het schema van de koppeltabel en de ketentest. De
   BAG-module valt voor deze route niet terug op demogegevens: een storing geeft `bron_niet_bereikbaar`.
4. **Gesprek en uitleg een eigen map geven,** als het gesprek terugkomt of
   vervalt. `uitleg.py` gebruikt nu de taalmodelaanroep uit `vlam_host.py` en de
   leesbaarheidsmeting uit `taalniveau.py`, en `config.py` leest de prompts. Die
   afhankelijkheden gaan er eerst uit.
5. **De oude engine verwijderen:** `services/mcp/regelrecht/`, `regelrecht-cli`,
   `/regelrecht/definities` en `/regelrecht/drempels`. Voorwaarden: PDR-014 en
   PDR-017 zijn vastgesteld, en `moza-portaal` en `moza-poc` gebruiken
   `/regelrecht/definities` niet meer. Het geparkeerde gesprek verliest hiermee
   de regeltoets.

## Alternatieven overwogen

- **De regelrecht-engine in de dienst, als WASM via Node.** De assistent kan dan
  zelf rekenen en de afnemer hoeft geen rijen te registreren. Dat is in strijd
  met PDR-017 en vraagt een tweede runtime naast Python in het image. Niet
  gekozen.
- **Geen engine, ook niet in tests.** Dat scheelt Node in CI. Een fout tussen
  het antwoord en de engine blijkt dan pas bij de afnemer. Niet gekozen.
- **Eigen, Nederlandse sleutels in de koppeltabel** (`bron`, `veld`, `sleutel`).
  Dat sluit aan op de taal van deze repository en vraagt een vertaling zodra een
  traject de tabel met regelrecht deelt. Niet gekozen.
- **Eén tabel per veld, over regelwerken heen,** zoals `regelrouting.py`. Een
  tweede regelwerk met dezelfde invoer vraagt dan geen nieuwe regel. Dezelfde
  naam kan in twee regelwerken iets anders betekenen, en de engine bindt een
  databron per regelwerk. Niet gekozen.
- **De assistent rekent om naar wat het regelwerk vraagt,** bijvoorbeeld van een
  aantal naar ja of nee. Het model hoeft dan minder te wijzigen. Een deel van de
  regel staat dan buiten het regelwerk en buiten de uitleg. Niet gekozen.
- **De afnemer meldt het akkoord per verzoek.** Dat vraagt geen opslag. De host kan
  dan niet nagaan of en wanneer het akkoord is gegeven, en een intrekking is
  niet vastgelegd. Niet gekozen.
- **Het akkoord in het geheugen van de host of in een gewone tabel.** Het geheugen
  gaat bij een herstart verloren (zo werkt het gesprek nu). Een tabel met de
  laatste stand laat niet zien wat eerder gold. Niet gekozen.
- **Een eigen kroniek in Python, zonder de cel van regelrecht.** Dat houdt de
  repository bij één taal. De regels over volgorde, verwijzen en terugwerken
  worden dan een tweede keer gebouwd. Niet gekozen.
- **Het portaal bevraagt de bronnen voor de regel zelf.** `moza-portaal` heeft
  voor zijn eigen pagina's al KvK-clients. Elke afnemer zou dan de koppeling
  tussen regel en bron opnieuw bouwen, met een eigen BAG-sleutel op een server.
  Niet gekozen.
- **Alles in één keer verhuizen, ook gesprek en uitleg.** Dat raakt code die
  geparkeerd is en houdt het ophalen op. Niet gekozen.

## Consequenties

- **Registergegevens gaan door de host.** PDR-017 houdt de feiten die de
  ondernemer invult in de browser. Dat geldt voor de rekeninvoer nog steeds.
  `parameters` kan wel een waarde uit de browser bevatten; de koppeltabel
  bepaalt welke, en alleen wat een bron nodig heeft om te zoeken.
- **De route is geschikt voor fictieve gegevens.** De header is geen
  authenticatie (PDR-009). De kroniek legt vast dat er een akkoord is gemeld,
  wanneer en waarvoor. Dat de ondernemer het zelf gaf, is pas aan te tonen met
  een inlog. Echte gegevens vragen dus eerst authenticatie, een begrenzing van
  het aantal verzoeken en een privacytoets. Gegevens van een eenmanszaak kunnen
  persoonsgegevens zijn.
- **De kroniek moet een herstart en een nieuwe uitrol overleven.** Dat vraagt
  blijvende opslag en één draaiende cel per omgeving. `docs/deploy-zad.md`
  beschrijft nog geen opslag; stap 2 regelt en beschrijft die.
- **Er komt een tweede taal in de repository.** De cel wordt in Rust gebouwd, in
  een eigen bouwstap. Regelrecht verandert de cel nog vaak; overnemen van een
  nieuwe commit gebeurt met de hand, met de tests van `akkoord/`.
- **Logs worden getoetst.** De auditregels van de KvK-server bevatten nu alleen
  veldnamen. Een test bewaakt dat ook de andere logregels van `bronnen/` en
  `gegevens/` geen waarden bevatten, ook bij een fout van de bron.
- **De koppeltabel wordt getoetst** met het schema, en op een bestaande module
  per `service`. Of een invoernaam in het regelwerk bestaat,
  toetst het traject.
- **Laden en bouwen wijzigen.** De MCP-server draait als los script met een
  gefilterde omgeving en moet `bronnen/` kunnen vinden. Stap 1 past daarvoor
  `services/host/Dockerfile`, `pyproject.toml`, `.github/workflows/test.yml` en
  de tests aan die `services/mcp/*/server.py` scannen of laden, en werkt
  `CLAUDE.md` en `docs/architecture.md` bij.
- **De afnemer moet meewerken.** Het WASM-pakket in `moza-portaal` biedt
  `registerDataSourceForLaw` nu niet aan.
- **De ketentest vraagt onderhoud.** Een nieuwe release van de engine wordt met
  de hand overgenomen, met het nieuwe controlegetal. Afnemers kunnen een andere
  versie gebruiken; de test toetst alleen de vaste versie.
- **Er is nog niets gebouwd.** De proeven met de engine en de cel staan niet in
  deze repository.

**Open punten**

- Waar komen de vestigingen van de fictieve ondernemingen: in de mock van
  `moza-portaal`, of in de mockgegevens van deze repository? In beide ontbreken
  ze nu. Beslist: het team.
- Welke bepaling schrijft het akkoord voor, en is het toestemming in de zin van de
  AVG? Dat bepaalt welke velden het feit krijgt. Beslist: een jurist.
- Hoe lang blijft een akkoord in de kroniek staan, en hoe verhoudt een kroniek die
  alleen groeit zich tot het verwijderen van persoonsgegevens? Beslist: een
  jurist, vóór er echte gegevens in komen.
- Van welke organisatie is de cel? In de chronolexografie is een cel een
  organisatie die zelf vastlegt. Beslist: het team.
- Neemt regelrecht het voorstel voor het formaat van de koppeltabel over?
  Beslist: het regelrecht-team, na het voorstel van dit team.
- PDR-014 en PDR-017 zijn nog niet vastgesteld. Beslissing 2 volgt PDR-017.
