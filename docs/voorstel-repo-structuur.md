# Voorstel: indeling van de repository

Datum: 2026-12-08 · Status: voorstel, ter bespreking

## Aanleiding

De repository is gegroeid rond één toepassing: een gesprek tussen een taalmodel en vijf overheidsbronnen. Twee ontwikkelingen vragen een andere indeling.

- **Het gesprek wordt geparkeerd** tot de vertaling van vraag naar wet klopt (PDR-014, Voorgesteld). **De Digitale assistent rekent niet**; de afnemer rekent met de regelrecht-engine (PDR-017, Voorgesteld).
- **Gegevens bij de regel ophalen voor de regelrecht-engine.** Een regelwerk vraagt een gegeven van buiten (`source: {}`), de Digitale assistent haalt het op bij de bron en levert het met herkomst. Eerste toepassing is een traject over de inschrijving in het handelsregister (KvK en BAG). Het moet werken voor meerdere bronnen, en later ook als een bron een cel van de chronolexografie wordt (regelrecht RFC-048).

Nu zitten bronnen, het ophalen bij de regel en het gesprek door elkaar:

- de logica van een bron staat in zijn MCP-server (`services/mcp/kvk/server.py`, 1058 regels, KvK én BAG) en de CLI doet hetzelfde nog eens in Bash (`services/cli/kvk-cli` roept de KvK-API zelf aan);
- het ophalen bij de regel (`regelrouting.py`, `regelloop.py`, `feiten.py`) staat in `services/host/` naast de gesprekshost (`vlam_host.py`, 2818 regels), de prompts en `slots.py`;
- het uitvoeren van regels gaat via een proxy naar de oude engine `poc-machine-law` (`services/mcp/regelrecht/server.py`, `services/cli/regelrecht-cli`, `GET /regelrecht/definities`, `GET /regelrecht/drempels`).

## Wat er nu is

1. **Gesprek met een taalmodel.** `POST /chat`, `/chat/stream`, `DELETE /chat/{id}`, `GET /tools`; VLAM en Claude (PDR-001, 002, 003, 013); prompts, `slots.py`, `taalniveau.py`; sleutel van de gebruiker (PDR-010).
2. **Bronnen.** KvK (met BAG), KOOP, RVO (mock), netbeheerder (mock, Business Wallet); als MCP-server en als CLI (PDR-004, 005); toestemming (PDR-015), identiteit op de server (PDR-009), herkomst en audit.
3. **Regels uitvoeren met de oude engine.** Proxy naar `poc-machine-law` (PDR-008).
4. **Gegevens bij de regel ophalen.** Koppeltabel per veld (`regelrouting.py`), lus op wat de engine mist (`regelloop.py`), feiten met herkomst (`feiten.py`). Gebouwd op de oude engine.
5. **Uitleg in gewone taal** uit een beslisgraaf van de regelrecht-engine (`POST /uitleg`, MCP-server `uitleg`, PDR-016).
6. **Rond de code.** Foutcatalogus (PDR-011), logredactie, docs, scripts, deploy (ZAD).

## Voorstel

Uitgangspunt: één plek per verantwoordelijkheid. MCP, CLI en HTTP zijn een dunne laag bovenop dezelfde module.

```
services/
  bronnen/            ophalen bij één bron, met herkomst; geen transport
    kvk.py            basisprofiel, vestigingen, eigenaar (KvK Test API en mockgegevens)
    bag.py            adres en verblijfsobject (BAG API Individuele Bevragingen)
    koop.py
    rvo.py
    netbeheerder.py
    herkomst.py       waarde, bron, soort; audit
  gegevens/           gegevens bij de regel ophalen
    koppeling.yaml    koppeltabel als gegevens
    koppeling.py      tabel laden en toetsen
    ophalen.py        wat de engine mist -> bronnen -> rijen met herkomst
  uitleg/             uitleg in gewone taal (PDR-016)
  gesprek/            gesprekshost: taalmodellen, prompts, slots, taalniveau (geparkeerd, PDR-014)
  host/               FastAPI: routes, config, foutcatalogus, logredactie
  mcp/                dunne MCP-servers op bronnen/, gegevens/ en uitleg/
  cli/                dunne CLI's op dezelfde modules
```

### Wat waarheen gaat

| Nu | Straks |
|---|---|
| bronlogica in `services/mcp/{kvk,koop,rvo,netbeheerder}/server.py` | `services/bronnen/*.py`; de MCP-server houdt alleen de tooldefinities en roept de bron aan |
| eigen API-aanroepen in `services/cli/*-cli` | de CLI roept dezelfde Python-module aan |
| `services/host/regelrouting.py` | `services/gegevens/koppeling.yaml` en `koppeling.py` |
| `services/host/regelloop.py` | `services/gegevens/ophalen.py`, op de regelrecht-engine |
| `services/host/feiten.py` | `services/bronnen/herkomst.py` (de herkomst) en `services/gesprek/` (de slotnamen) |
| `services/host/uitleg.py`, `services/mcp/uitleg/` | `services/uitleg/`, met een dunne MCP-server |
| `vlam_host.py`, `cli_executor.py`, `prompts/`, `slots.py`, `taalniveau.py` | `services/gesprek/` |
| `services/mcp/regelrecht/`, `regelrecht-cli`, `/regelrecht/definities`, `/regelrecht/drempels` | vervalt; de afnemer rekent (PDR-017) |
| `api.py`, `config.py`, `errors.py`, `log_redaction.py`, `subprocess_env.py` | blijven in `services/host/` |

### De koppeltabel

Per invoer van een regelwerk (de naam van een `source: {}`-invoer van de regelrecht-engine): welke bron, welk veld, op welke sleutel, welke soort gegeven, of er toestemming nodig is, en wat een ontbrekende rij betekent. Voorbeeld uit het KvK-traject:

```yaml
aantal_vestigingen_onderneming:
  bron: kvk
  veld: totaalAantalVestigingen
  sleutel: kvk_nummer
  soort: registratie
  toestemming: true
  afwezig: onbekend
```

De tabel is per invoer, zoals `regelrouting.py` nu al is: een tweede wet die dezelfde invoer vraagt, voegt niets toe. De tabel staat als gegevens in YAML, zodat een nieuw traject een regel toevoegt zonder Python te wijzigen. De betekenis van een ontbrekende rij volgt RFC-036 van regelrecht (`onbekend`, `null` of `0`), zoals `corpus/demo/bindings.yaml` in regelrecht dat doet.

### Gegevens bij de regel ophalen

1. De afnemer draait de regelrecht-engine. Een `source: {}`-invoer zonder rij is onbekend en de engine noemt de naam.
2. De afnemer vraagt de Digitale assistent om die invoer, met de parameters van de aanroep (zoals `kvk_nummer`).
3. `gegevens/ophalen.py` zoekt de invoer op in de koppeltabel, vraagt toestemming waar dat moet (PDR-015), haalt het op bij `bronnen/` en geeft rijen terug: per bron een tabel met de sleutel en de gevraagde velden, elk met herkomst.
4. De afnemer zet de rijen in de engine (`registerDataSource`) en rekent opnieuw.

De Digitale assistent rekent niet (PDR-017) en bevat geen regellogica.

### Een wallet als bron

Een wallet is een van de bronnen in de koppeltabel, naast `kvk` en `bag`. Zo staat de Business Wallet nu al in `regelrouting.py`, voor het verbruik van de netbeheerder (een mock, PDR-008). Komt er een echte wallet, dan krijgt die een regel als `bron: wallet`; de laag `gegevens/` blijft gelijk.

De Digitale assistent bouwt en beheert zelf geen wallet. Een wallet vraagt ondertekende attestaties, sleutelbeheer en certificering (EU Business Wallet, eIDAS 2.0), en dat valt buiten deze PoC. Wat `gegevens/` wel volgt, is de vorm: een verzoek, toestemming waar dat moet (PDR-015), en een gegeven met herkomst.

### Later: een cel als bron

Wordt een bron een cel van de chronolexografie, dan wijst de koppeltabel naar die cel (`bron: cel:<naam>`) en vraagt `ophalen.py` de cel om een benoemd antwoord (`cel.yaml` van de cel). De afnemer en de koppeltabel houden dezelfde vorm.

## Volgorde

Elke stap een eigen PR, met gelijk gedrag na de verhuizing:

1. `bronnen/kvk.py` en `bronnen/bag.py` uit de KvK-server halen; MCP-server en CLI leunen erop.
2. `gegevens/` met de koppeltabel als gegevens, op de invoernamen van de regelrecht-engine; eerste regels voor het KvK-traject.
3. De andere bronnen naar `bronnen/`.
4. De oude engine eruit, na besluit over PDR-017.
5. `gesprek/` en `uitleg/` apart, na besluit over PDR-014.

## Open punten

- **Waar draait de engine als een trajectbranch wordt uitgevoerd?** Het `evaluate`-programma van regelrecht neemt geen databronnen aan. De WASM-engine kan het wel (`registerDataSource`); die vraagt Node naast Python. De andere mogelijkheid is dat de keten alleen bij de afnemer wordt getest.
- **Sleutels van de koppeltabel**: Nederlandse namen zoals hierboven, of die van `bindings.yaml` in regelrecht (`service`, `field`, `select_on`, `absent`), zodat een tabel later overgaat zonder vertaling?
- **PDR-014 en PDR-017** zijn nog niet vastgesteld (status Voorgesteld); stap 4 en 5 wachten daarop.
- `CLAUDE.md` vraagt `NEXT_STEPS.md` bij te werken vóór elke commit; dat bestand staat niet op `main`.
- Dit voorstel wordt een PDR zodra de indeling is gekozen.
