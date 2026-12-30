# PDR-018: De Digitale assistent haalt gegevens bij de regel op, en de repository wordt daarop ingedeeld

| Veld | Waarde |
|---|---|
| Status | Voorgesteld |
| Datum | 2026-12-30 |
| Beslisser(s) | Projectteam Digitale assistent 2.0 |
| Gerelateerd | [PDR-008](PDR-008-generieke-regelrecht-tool-en-wallet.md) (oude engine, wallet, toestemming per bron), [PDR-009](PDR-009-sessie-identiteit-host-side.md) (identiteit), [PDR-011](PDR-011-foutmeldingen-catalogus.md) (foutcatalogus), [PDR-014](PDR-014-chat-geparkeerd-tot-de-vertaling-naar-wet-klopt.md) (gesprek geparkeerd), [PDR-015](PDR-015-bronnen-standaard-aan-en-tools-na-akkoord.md) (bronnen en akkoord), [PDR-016](PDR-016-uitleg-in-gewone-taal-uit-de-beslisgraaf.md) (uitleg), [PDR-017](PDR-017-de-digitale-assistent-rekent-niet.md) (rekenen bij de afnemer), [PDR-019](PDR-019-toestemming-in-een-kroniek.md) (toestemming) |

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
   vaste release van de engine alleen in de ketentest. De dienst zelf rekent
   niet.
3. **Een koppeltabel zegt per regelwerk en per invoer waar het gegeven vandaan
   komt.** De tabel is YAML en gebruikt de sleutels van
   `corpus/demo/bindings.yaml` in regelrecht, aangevuld met `soort` en
   `toestemming`. `POST /gegevens` staat los van de vorm van de tabel.
4. **De assistent geeft de geregistreerde waarde door.** Een afleiding of
   vergelijking die voor de regel telt, staat in het regelwerk.
5. **De route levert alleen uit bronnen waarvoor geen akkoord nodig is.** Voor een
   bron met `toestemming: true` meldt de route `geen_akkoord`, tot PDR-019 is
   vastgesteld en gebouwd. KvK en BAG staan op `toestemming: false`.
6. **De route bewaart en logt geen opgehaalde waarden.**
7. **De bronnen en het ophalen krijgen een eigen map:** `services/bronnen/` en
   `services/gegevens/`. Het gesprek en de uitleg volgen later.
8. **De afnemer stuurt de peildatum mee.** Kan de bron de stand op die dag niet
   leveren, dan blijft de invoer onbekend.

### Hoe het ophalen werkt

1. De afnemer rekent. De engine meldt per ontbrekend gegeven het regelwerk en
   de invoer.
2. De afnemer stuurt die lijst naar `POST /gegevens`, met de peildatum waarop de
   engine rekent.
3. De host leest het KvK-nummer uit de header `X-Test-User` en toetst het aan de
   lijst met toegestane nummers (PDR-009). Zonder geldig nummer volgt 401. Een
   KvK-nummer in de body wordt genegeerd.
4. De host zoekt elke invoer op in de koppeltabel en bevraagt de bron.
5. De afnemer registreert de rijen met `registerDataSourceForLaw` en rekent
   opnieuw. Meldt de engine daarna nieuwe invoer, dan herhaalt de afnemer dit.

De route werkt voor een onderneming die een KvK-nummer heeft. Bij een eerste
inschrijving is dat er nog niet; de afnemer vraagt de gegevens dan aan de
ondernemer.

Verzoek:

```json
{
  "invoer": [
    { "regelwerk": "handelsregisterwet_2007", "naam": "totaal_aantal_vestigingen" }
  ],
  "peildatum": "2026-12-30",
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
  `sleutel_ontbreekt`, `peildatum_niet_leverbaar`, `bron_niet_bereikbaar`,
  `onbekend_bij_bron` of `opgave`.
  Deze redenen horen bij een geslaagd antwoord. Fouten van de route zelf komen
  uit de catalogus (PDR-011).
- Bij `opgave` geeft de ondernemer het gegeven. De afnemer vraagt dat uit en
  registreert het zelf. Een correctie op een registergegeven registreert de
  afnemer als tweede bron met een hogere `priority`. Beide gaan niet langs de
  host.

De PR die de route bouwt, legt de definitieve vorm vast.

### Akkoord

De gegevens over een vestiging uit artikel 11 van de Handelsregisterwet 2007 kan
iedereen inzien (artikel 21, eerste lid). Een bestuursorgaan dat zo'n authentiek
gegeven voor zijn taak nodig heeft, gebruikt het gegeven uit het register
(artikel 30, eerste lid). Naar de lezing van het team is voor deze gegevens geen
akkoord nodig; een jurist heeft dat niet getoetst.

In het gesprek vraagt de KvK wel akkoord. Dat komt uit een wens uit het
gebruikersonderzoek (`regelrouting.py`) en blijft daar zo. De afnemer kan de vraag
ook bij deze route op het scherm stellen vóór het verzoek. De host houdt dat niet
bij.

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
    toestemming: false
```

- `service`, `kind`, `field`, `select_on` en `absent` betekenen hetzelfde als in
  `bindings.yaml`. `table` is hier het onderdeel van de API, in het voorbeeld
  `/basisprofielen/{kvkNummer}/vestigingen`.
- `kind` is `table` voor een bron en `claim` voor een gegeven dat de ondernemer
  geeft. De andere soorten uit `bindings.yaml` worden niet gebruikt.
- `select_on` verwijst naar het KvK-nummer uit de sessie, naar `parameters` uit
  het verzoek, of naar een invoer van hetzelfde regelwerk in deze tabel. Loopt
  dat laatste via een andere bron, dan geldt `toestemming` van beide bronnen.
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

- de tabel is tijdelijk. De proef van regelrecht heeft al een cel voor de Kamer
  van Koophandel, die vragen over een vestiging beantwoordt. De tabel is een
  tweede manier om dezelfde bron te bevragen;
- PDR 04 van het traject zegt dat het traject geen eigen formaat maakt. Dit
  formaat hoort bij de Digitale assistent en wijkt daar dus van af;
- het team werkt het formaat hier uit, met `soort` en `toestemming`, en legt het
  daarna als voorstel voor aan regelrecht (team, 30 december 2026). Het voorstel
  vergelijkt de tabel met een cel per bron;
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
4. De test herhaalt dit voor een bron met `toestemming: true`, een storing van de bron en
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
  host/          route POST /gegevens; verder ongewijzigd
  mcp/  cli/     ongewijzigd, behalve de KvK-server
```

| Nu | Straks |
|---|---|
| KvK- en BAG-aanroepen in `services/mcp/kvk/server.py` | `bronnen/kvk.py` en `bronnen/bag.py`; de MCP-server houdt de tools en gebruikt deze modules |
| `regelrouting.py`, `regelloop.py`, `feiten.py` in `services/host/` | blijven bij het gesprek en vervallen met de oude engine; `gegevens/` is nieuwe code |
| de afleidingen `is_woonfunctie` en telen in een kas | blijven bij het gesprek; `bronnen/` geeft de geregistreerde waarde |
| `services/cli/kvk-cli` | blijft een zelfstandig Bash-script, zodat de vergelijking van PDR-005 blijft gelden |
| `services/mcp/netbeheerder/`, `koop/`, `rvo/` | blijven staan tot een regelwerk ze nodig heeft |

### Volgorde

Elke stap is een eigen PR.

1. **`bronnen/`.** KvK en BAG uit de MCP-server halen. De antwoorden van de tools
   blijven gelijk. Twee dingen veranderen: de cache van KvK-profielen vervalt of
   blijft binnen één aanroep, en de logregel van de BAG-aanroep bevat geen
   postcode en huisnummer meer.
2. **`gegevens/` en `POST /gegevens`,** met de eerste invoer van het
   handelsregistertraject, het schema van de koppeltabel en de ketentest. De
   BAG-module valt voor deze route niet terug op demogegevens: een storing geeft `bron_niet_bereikbaar`.
3. **Gesprek en uitleg een eigen map geven,** als het gesprek terugkomt of
   vervalt. `uitleg.py` gebruikt nu de taalmodelaanroep uit `vlam_host.py` en de
   leesbaarheidsmeting uit `taalniveau.py`, en `config.py` leest de prompts. Die
   afhankelijkheden gaan er eerst uit.
4. **De oude engine verwijderen:** `services/mcp/regelrecht/`, `regelrecht-cli`,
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
- **Wachten met de route tot het akkoord is geregeld.** De eerste gegevens komen
  uit openbare registers. Het ophalen zou dan wachten op een jurist, op opslag en
  op een tweede programmeertaal. Niet gekozen.
- **De peildatum weglaten.** Het verzoek is dan eenvoudiger. Een berekening over
  een eerdere dag krijgt dan ongemerkt de stand van vandaag. Niet gekozen.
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
  authenticatie (PDR-009). Echte gegevens vragen eerst authenticatie, een
  begrenzing van het aantal verzoeken en een privacytoets. Gegevens van een
  eenmanszaak kunnen persoonsgegevens zijn.
- **Gegevens uit de Business Wallet komen niet via deze route** zolang PDR-019
  niet is gebouwd.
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
- **Er is nog niets gebouwd.** De proef met de engine staat niet in deze
  repository.

**Open punten**

- Waar komen de vestigingen van de fictieve ondernemingen: in de mock van
  `moza-portaal`, of in de mockgegevens van deze repository? In beide ontbreken
  ze nu. Beslist: het team.
- Is voor KvK- en BAG-gegevens geen akkoord nodig, zoals het team leest, en geldt artikel 30 van de
  Handelsregisterwet voor de organisatie achter MijnOverheid Zakelijk? Beslist:
  een jurist, vóór er echte gegevens in komen.
- Welke gegevens leveren de KvK-bronnen op een eerdere peildatum? Niet
  uitgezocht. Tot dan levert de route alleen de stand van vandaag.
- Neemt regelrecht het voorstel voor het formaat van de koppeltabel over?
  Beslist: het regelrecht-team, na het voorstel van dit team.
- PDR-014 en PDR-017 zijn nog niet vastgesteld. Beslissing 2 volgt PDR-017.
