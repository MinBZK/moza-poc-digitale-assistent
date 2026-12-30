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
2. **De regelrecht-engine draait bij de afnemer.** Deze repository krijgt geen
   regelrecht-engine.
3. **Een koppeltabel zegt per regelwerk en per invoer waar het gegeven vandaan
   komt.** De tabel is YAML en gebruikt de sleutels van
   `corpus/demo/bindings.yaml` in regelrecht, aangevuld met `soort` en
   `toestemming`.
4. **De assistent geeft de geregistreerde waarde door.** Een afleiding of
   vergelijking die voor de regel telt, staat in het regelwerk.
5. **De afnemer meldt per verzoek voor welke bronnen de ondernemer akkoord gaf.**
   De host bevraagt alleen die bronnen en kan het akkoord zelf niet
   controleren. Dit wijkt af van het gesprek, waar de host het akkoord vastlegt
   (PDR-008, PDR-015), en geldt alleen zolang de gegevens fictief zijn.
6. **De route bewaart en logt geen opgehaalde waarden.**
7. **De bronnen en het ophalen krijgen een eigen map:** `services/bronnen/` en
   `services/gegevens/`. Het gesprek en de uitleg volgen later.

### Hoe het ophalen werkt

1. De afnemer rekent. De engine meldt per ontbrekend gegeven het regelwerk en
   de invoer.
2. De afnemer stuurt die lijst naar `POST /gegevens`, met het akkoord.
3. De host leest het KvK-nummer uit de header `X-Test-User` en toetst het aan de
   lijst met toegestane nummers (PDR-009). Zonder geldig nummer volgt 401. Een
   KvK-nummer in de body wordt genegeerd.
4. De host zoekt elke invoer op in de koppeltabel en bevraagt de bron.
5. De afnemer registreert de rijen met `registerDataSourceForLaw` en rekent
   opnieuw. Meldt de engine daarna nieuwe invoer, dan herhaalt de afnemer dit.

Verzoek:

```json
{
  "invoer": [
    { "regelwerk": "handelsregisterwet_2007", "naam": "totaal_aantal_vestigingen" }
  ],
  "parameters": {},
  "akkoord": ["KVK"]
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

### Wat het regelwerk nodig heeft

Het voorbeeld werkt nog niet met het huidige model. Artikel 11 van de
Handelsregisterwet vraagt nu één parameter, `heeft_meerdere_vestigingen`. Voor
deze route zijn in het model twee wijzigingen nodig:

- het aantal vestigingen als invoer met `source: {}`, met de vergelijking met
  één in de regel (beslissing 4);
- een parameter `kvk_nummer`. De engine zoekt een rij op met de parameters van
  het artikel; zonder die parameter vindt zij de rij niet en blijft de invoer
  onbekend.

Beide wijzigingen zijn aan het traject.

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
- Een storing, een time-out of een ontbrekend akkoord is altijd onbekend, welke
  waarde `absent` ook heeft.
- `soort` is de herkomst zoals `regelrouting.py` die kent: `identiteit`,
  `registratie`, `attestatie` of `opgave`.

Een wallet is een bron in deze tabel, zoals de Business Wallet nu in
`regelrouting.py` staat (een mock, PDR-008). De Digitale assistent bouwt en
beheert zelf geen wallet: ondertekende attestaties, sleutelbeheer en
certificering vallen buiten deze PoC. Wordt een bron later een cel van de
chronolexografie (RFC-048 van regelrecht, Proposed), dan kan de tabel naar die
cel verwijzen.

### De indeling

```
services/
  bronnen/       kvk.py, bag.py, herkomst.py; zonder transport
  gegevens/      koppeling.yaml, koppeling.py (laden en toetsen), ophalen.py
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
   handelsregistertraject. De BAG-module valt voor deze route niet terug op
   demogegevens: een storing geeft `bron_niet_bereikbaar`.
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

- **De regelrecht-engine in deze repository, als WASM via Node.** De keten is
  dan hier te testen. Het vraagt een tweede runtime naast Python en een tweede
  plek die engine en corpus bijhoudt, het bezwaar dat PDR-017 bij de rekenkern
  noemt. Een contracttest met vaste rijen dekt de vorm van het antwoord; de
  keten zelf wordt bij de afnemer getoetst. Niet gekozen.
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
- **Het akkoord vastleggen in de host.** Dat is de vorm van het gesprek. De host
  heeft dan een sessie met geheugen nodig, die buiten het gesprek niet bestaat.
  Voor echte gegevens is dit wel nodig. Nu niet gekozen.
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
  authenticatie (PDR-009) en het akkoord is een melding van de afnemer. Echte
  gegevens vragen eerst authenticatie, een akkoord dat de host vastlegt, een
  begrenzing van het aantal verzoeken en een privacytoets. Gegevens van een
  eenmanszaak kunnen persoonsgegevens zijn.
- **Logs worden getoetst.** De auditregels van de KvK-server bevatten nu alleen
  veldnamen. Een test bewaakt dat ook de andere logregels van `bronnen/` en
  `gegevens/` geen waarden bevatten, ook bij een fout van de bron.
- **De koppeltabel wordt getoetst** op sleutels, toegestane waarden en een
  bestaande module per `service`. Of een invoernaam in het regelwerk bestaat,
  toetst het traject.
- **Laden en bouwen wijzigen.** De MCP-server draait als los script met een
  gefilterde omgeving en moet `bronnen/` kunnen vinden. Stap 1 past daarvoor
  `services/host/Dockerfile`, `pyproject.toml`, `.github/workflows/test.yml` en
  de tests aan die `services/mcp/*/server.py` scannen of laden, en werkt
  `CLAUDE.md` en `docs/architecture.md` bij.
- **De afnemer moet meewerken.** Het WASM-pakket in `moza-portaal` biedt
  `registerDataSourceForLaw` nu niet aan.
- **Er is nog niets gebouwd.** De keten is op de code van de engine nagelezen en
  niet gedraaid.

**Open punten**

- Welke bron levert de KvK-gegevens: de KvK-mock van `moza-portaal`, of de KvK
  Test API met de mockgegevens van deze repository? In die mockgegevens
  ontbreekt `totaalAantalVestigingen`. Dit staat ook open in PDR 04 van het
  traject. Beslist: het team.
- Gaat het team akkoord met beslissing 5, waarbij de afnemer het akkoord meldt?
  Beslist: het team.
- PDR-014 en PDR-017 zijn nog niet vastgesteld. Beslissing 2 volgt PDR-017.
