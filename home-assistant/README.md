# Home Assistant – dashboard "Onderweg"

Dashboard voor woon-werkverkeer: file/reistijd, vertrektijden bus 436, weer, wind, regen en zon.

| Bestand | Wat |
|---|---|
| `packages/woon_werk.yaml` | Helpers, OVapi-bus-sensor, vertraging- en vertrekadviessensoren, file-melding |
| `dashboards/woon_werk.yaml` | Het dashboard (sections-weergave) |

## Installatie

1. **Packages aanzetten** in `configuration.yaml` (als dat nog niet zo is):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   Zet `packages/woon_werk.yaml` in `/config/packages/`.

2. **Integraties toevoegen** (Instellingen → Apparaten & diensten → Integratie toevoegen):
   - **Waze Travel Time** – twee keer:
     - naam `Woon werk`, herkomst `zone.home`, bestemming `Tobias Asserlaan 1, Bergschenhoek` → `sensor.woon_werk`
     - naam `Werk woon`, herkomst `Tobias Asserlaan 1, Bergschenhoek`, bestemming `zone.home` → `sensor.werk_woon`
     - regio *EU*, eventueel "vermijd tolwegen/veerponten" naar wens.
   - **Buienradar** – levert `weather.buienradar`, `camera.buienradar` (radarbeeld) en sensoren.
     Zet bij de entiteiten de uitgeschakelde sensoren aan die het dashboard gebruikt:
     windsnelheid, windstoten, windrichting, windkracht, neerslag, neerslagvoorspelling totaal, zoninstraling.
   - **Workday** (Nederland) → `binary_sensor.workday_sensor`, voor de melding.
   - **Sun** staat standaard aan; zet `sensor.sun_next_rising` / `sensor.sun_next_setting` aan als ze uit staan.

3. **Bushalte instellen.** OVapi werkt met een *TimingPointCode* (TPC) per halte en rijrichting.
   - Zoek je halte op via `http://v0.ovapi.nl/line/` (lijnen) of op een site als
     [ovzoeker.nl](https://ovzoeker.nl) / drgl.nl; de TPC is een getal van 8 cijfers.
   - Controleer in de browser: `http://v0.ovapi.nl/tpc/<TPC>` moet passages met `"LinePublicNumber": "436"` tonen.
   - Vervang `TPC_HIER` in het package. Wil je ook de terugrit: tweede `rest`-blok met de halte bij je werk.

4. **Notify-actie**: het package gebruikt `notify.mobile_app_iphone_van_jan_dirk` (afgeleid van de telefoonnaam "iPhone van Jan Dirk").
   Controleer onder Ontwikkelhulpmiddelen → Acties dat deze actie zo heet; zo niet, pas de naam in het package aan.

5. Configuratie controleren en herstarten.

6. **Dashboard**: Instellingen → Dashboards → Dashboard toevoegen ("Onderweg") → ⋮ → *Raw configuration editor* → inhoud van `dashboards/woon_werk.yaml` plakken.

7. Op het dashboard: stel **gewenste aankomst**, **normale reistijd** (reistijd zonder file) en **meldingsdrempel** in.

## Hoe het werkt

- **File**: Waze geeft de actuele reistijd incl. file; vertraging = actuele reistijd − je normale reistijd.
  Het attribuut `route` toont welke weg Waze kiest (bijv. "A15 - A16").
- **Vertrekadvies**: gewenste aankomst − actuele reistijd − 5 min marge.
- **Melding**: op werkdagen 15 min vóór het vertrekadvies een push als de vertraging boven de drempel ligt, met meteen de volgende bus 436 als alternatief.
- **Bus 436**: realtime (KV78) via OVapi, elke minuut; vervallen ritten worden doorgestreept.
  OVapi is een gratis, onofficiële dienst – als die eruit ligt, toont de kaart "Geen vertrekken bekend".

Entiteitsnamen van Buienradar/Waze kunnen bij jou iets anders heten (taal of naam die je kiest). Klopt er een kaart niet, check de entity-id onder Instellingen → Entiteiten.
