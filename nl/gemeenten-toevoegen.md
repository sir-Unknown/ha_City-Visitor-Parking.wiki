# Gemeenten toevoegen

Geen ontwikkelaar? Je kunt een [issue aanmaken](https://github.com/sir-Unknown/ha_City-Visitor-Parking/issues/new) om ondersteuning voor jouw gemeente aan te vragen. Houd er rekening mee dat het toevoegen van een gemeente actieve medewerking van jouw kant vereist: je wordt gevraagd om diagnostische logs te leveren, te bevestigen welke parkeerportal jouw gemeente gebruikt, en — als het parkeersysteem nog niet ondersteund is — mogelijk de beheerder tijdelijk toegang te geven tot jouw account zodat de API onderzocht kan worden. Zonder die medewerking kan de beheerder de gemeente niet toevoegen.

Ben je wel een ontwikkelaar en wil je de ondersteuning zelf bijdragen? Deze pagina legt uit hoe — als een eenvoudige wijziging in `providers.yaml` (als het parkeersysteem al ondersteund wordt) of als een volledige nieuwe provider-implementatie.

## Architectuuroverzicht

Ondersteuning voor een gemeente is verdeeld over twee repositories:

| Repository | Inhoud |
|---|---|
| [pyCityVisitorParking](https://github.com/sir-Unknown/pyCityVisitorParking) | Provider-implementaties — één per parkeersysteem (DVS Portal, 2park, Den Haag, Rotterdam, …) |
| [ha_City-Visitor-Parking](https://github.com/sir-Unknown/ha_City-Visitor-Parking) | `providers.yaml` — koppelt elke gemeente aan een provider en de bijbehorende URLs |

Een nieuwe gemeente toevoegen vereist meestal alleen een wijziging in **`providers.yaml`** in de HA-integratie repository. Een nieuwe provider-implementatie in de bibliotheek is alleen nodig als de gemeente een parkeersysteem gebruikt dat nog niet ondersteund wordt.

## Stap 1 — identificeer het parkeersysteem

Open de parkeerportal van de gemeente en noteer de URL. De URL bepaalt welke provider gebruikt moet worden:

| URL-patroon | Provider ID | Voorbeeld |
|---|---|---|
| Bevat `/DVSPortal/` of `/DVSWebAPI/` | `dvsportal` | `parkeren.nijmegen.nl`, `parkeren.leiden.nl` |
| `mijn.2park.nl` | `2park` | `mijn.2park.nl` |
| `bezoek.rotterdam.nl` | `rotterdam` | `bezoek.rotterdam.nl` |
| Anders | Nieuwe provider nodig | `parkerendenhaag.denhaag.nl` |

Log in op de portal en open het netwerktabblad van de browser om dit te bevestigen. DVS Portal-aanroepen gaan naar `/DVSWebAPI/api/…` of `/DVSPortal/api/…`. 2park-aanroepen gaan naar `/gsmpark-app-www/json/…`.

## Stap 2a — voeg een entry toe aan `providers.yaml` (bestaande provider)

De meeste gemeenten gebruiken DVS Portal of 2park, waardoor toevoegen een wijziging in één bestand is.

Open `custom_components/city_visitor_parking/providers.yaml` in de `ha_City-Visitor-Parking` repository en voeg een nieuwe entry toe.

### DVS Portal gemeente

Het API-pad is `/DVSWebAPI/api` of `/DVSPortal/api`. Controleer het netwerktabblad van de portal om te zien welk pad gebruikt wordt. De GUI-URL eindigt altijd op `/DVSPortal/`.

```yaml
<gemeente_sleutel>:
  municipality_name: Gemeentenaam
  provider_id: dvsportal
  base_url: "https://parkeren.<gemeente>.nl"
  gui_url: "https://parkeren.<gemeente>.nl/DVSPortal/"
  api_url: "/DVSWebAPI/api"
```

Vervang `api_url` door `/DVSPortal/api` als de portal dat pad gebruikt.

**Voorbeeld — Leiden:**

```yaml
leiden:
  municipality_name: Leiden
  provider_id: dvsportal
  base_url: "https://parkeren.leiden.nl"
  gui_url: "https://parkeren.leiden.nl/DVSPortal/"
  api_url: "/DVSWebAPI/api"
```

### 2park gemeente

Alle 2park-gemeenten delen dezelfde basis-URL. Alleen `municipality_name` en de sleutel veranderen.

```yaml
<gemeente_sleutel>:
  municipality_name: Gemeentenaam
  provider_id: 2park
  base_url: "https://mijn.2park.nl"
  gui_url: "https://mijn.2park.nl/"
  api_url: "/gsmpark-app-www/json"
```

**Voorbeeld — Harderwijk:**

```yaml
harderwijk:
  municipality_name: Harderwijk
  provider_id: 2park
  base_url: "https://mijn.2park.nl"
  gui_url: "https://mijn.2park.nl/"
  api_url: "/gsmpark-app-www/json"
```

### Veldreferentie

| Veld | Verplicht | Beschrijving |
|---|---|---|
| `municipality_name` | Ja | Weergavenaam die getoond wordt in de configuratieflow van de integratie. |
| `provider_id` | Ja | ID van de provider (`dvsportal`, `2park`, …). Moet overeenkomen met een provider in pyCityVisitorParking. |
| `base_url` | Ja | Basis-URL van de parkeerportal, zonder afsluitende slash (2park is de uitzondering). |
| `gui_url` | Nee | Directe link naar de portal-UI, gebruikt voor probleemoplossingslinks. |
| `api_url` | Nee | API-pad dat toegevoegd wordt aan `base_url`. Overschrijft de standaard van de provider als ingesteld. |

De YAML-sleutel (bijv. `leiden`, `bergen_op_zoom`) is een interne identifier. Gebruik kleine letters, vervang spaties en koppeltekens door underscores, en verwijder accenten. De sleutel moet uniek zijn binnen `providers.yaml`.

## Stap 2b — implementeer een nieuwe provider (nieuw parkeersysteem)

Als de gemeente een parkeersysteem gebruikt dat niet door een bestaande provider wordt gedekt, moet er eerst een nieuwe provider geïmplementeerd worden in de `pyCityVisitorParking` bibliotheek.

### Bibliotheek: maak de provider aan

Maak een map aan onder `src/pycityvisitorparking/provider/<provider_id>/` met de volgende bestanden:

```
src/pycityvisitorparking/provider/<provider_id>/
  manifest.json
  __init__.py
  api.py
  const.py
  README.md
  CHANGELOG.md
```

De `<provider_id>` moet kleine letters bevatten en overeenkomen met het `id`-veld in `manifest.json`.

**`manifest.json`** — declareer de mogelijkheden:

```json
{
  "id": "<provider_id>",
  "name": "Weergavenaam",
  "capabilities": {
    "favorite_update_fields": ["license_plate", "name"],
    "reservation_update_fields": ["end_time"],
    "balance_units": ["MINUTE"]
  }
}
```

Stel `favorite_update_fields` in op `[]` als de provider het bijwerken van favorieten niet ondersteunt. Stel `reservation_update_fields` in op `[]` als het bijwerken van reserveringen niet ondersteund wordt.

Moet er voor een reservering eerst iets gekozen worden (bijvoorbeeld een zone of parkeerautomaat), voeg dan `"reservation_target_selection"` toe aan de capabilities: `"list"` als de gebruiker een van de targets uit `list_reservation_targets()` kiest, of `"free_input"` als die lijst alleen suggesties bevat en de provider ook andere ID's accepteert die hij zelf kan herleiden. Laat het weg als er niets te kiezen is. De integratie toont deze reserveringstargets als parkeergebieden.

**`__init__.py`** — exporteer de providerklasse:

```python
from .api import Provider

__all__ = ["Provider"]
```

**`api.py`** — implementeer `BaseProvider` uit `pycityvisitorparking.provider.base`. De klasse moet alle vereiste async methoden implementeren: `login`, `get_permit`, `list_reservations`, `start_reservation`, `update_reservation`, `end_reservation`, `list_favorites`, `add_favorite`, `update_favorite` en `remove_favorite`.

Belangrijke implementatieregels (zie ook `src/pycityvisitorparking/provider/README.md`):

- Accepteer inloggegevens als `username` / `password` keyword-argumenten. Gooi `ValidationError` voor ontbrekende sleutels, `AuthError` voor onjuiste inloggegevens.
- Bouw request-URLs met `base_url + api_uri` via `BaseProvider._build_url()`. Hardcode geen URLs in de providercode.
- Geef alle tijdstempels terug als UTC ISO 8601-strings eindigend op `Z` (zonder microseconden).
- Normaliseer elk kenteken met `normalize_license_plate()`. Gooi `ValidationError` voor lege of ongeldige kentekens.
- Zet alle responses om naar de publieke dataclasses: `Permit`, `Reservation`, `Favorite`, `PaidHoursBlock` en `ReservationTarget`.
- Neem alleen betaalde vensters op in `Permit.paid_hours` met `filter_paid_hours()`. Elk `ReservationTarget` heeft eigen `paid_hours`.
- Implementeer voor providers met reserveringstargets `list_reservation_targets()` (standaardtarget eerst, lege lijst als er niets te kiezen is), valideer `reservation_target_id` in `start_reservation` met `_validate_reservation_target_id()` en geef het geboekte target terug als `Reservation.reservation_target_id`.
- Behandel een `start_time` van `start_reservation` op of vóór nu als "nu starten": start nu, zonder aanlooptijd, met `self._start_not_before_now(start, whole_minute=...)` (`True` als de backend met hele minuten werkt), en stuur een latere start ongewijzigd door. Een backend die de start weigert, moet `ProviderError` met `error_code=ErrorCode.PROVIDER_REJECTED` gooien en mag nooit stil falen.
- Gebruik de geïnjecteerde `aiohttp.ClientSession`. Doe nooit netwerkverzoeken bij import.
- Vertaal alle netwerk- en HTTP-fouten naar bibliotheekexcepties. Laat nooit ruwe `aiohttp`-excepties doorlekken.

Voeg tests toe onder de providermap (geen live aanroepen — gebruik mocks en fixtures):

```
src/pycityvisitorparking/provider/<provider_id>/tests/
  test_mapping.py
  test_provider.py
```

Voer de testsuite uit voordat je een PR opent:

```bash
cd /workspaces/pyCityVisitorParking
hatch run test:run
```

### Integratie: registreer de gemeente

Nadat de nieuwe provider op PyPI is uitgebracht en de bibliotheekafhankelijkheid is bijgewerkt, voeg je de gemeente-entry toe aan `providers.yaml` zoals beschreven in [Stap 2a](#stap-2a--voeg-een-entry-toe-aan-providersyaml-bestaande-provider), met de nieuwe `provider_id`.

## Stap 3 — update de README

Voeg de gemeente toe aan de ondersteunde gemeenten-tabel in de `README.md` van de `ha_City-Visitor-Parking` repository.

## Stap 4 — verifieer lokaal

Test de nieuwe entry voordat je een PR opent:

1. Start Home Assistant lokaal (zie [Development](../en/Development)).
2. Voeg de integratie toe en selecteer de nieuwe gemeente.
3. Log in met echte inloggegevens en bevestig dat een vergunning gedetecteerd wordt.
4. Als je de DVS Portal provider gebruikt, voer dan het live check-script uit om te bevestigen dat alle operaties werken:

```bash
cd /workspaces/pyCityVisitorParking
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.<gemeente>.nl \
  USERNAME=... PASSWORD=... \
  python scripts/provider_live_check.py
```

## PR-checklist

**Voor een `providers.yaml`-only PR (`ha_City-Visitor-Parking`):**

- [ ] Nieuwe entry toegevoegd aan `providers.yaml` met de juiste `provider_id`, `base_url`, `gui_url` en `api_url`.
- [ ] `municipality_name` komt overeen met de officiële Nederlandse naam.
- [ ] Entry geverifieerd door in te loggen met echte inloggegevens.
- [ ] Gemeente toegevoegd aan de ondersteunde gemeenten-tabel in `README.md`.

**Voor een nieuwe provider PR (`pyCityVisitorParking`):**

- [ ] Alle vereiste bestanden aanwezig: `manifest.json`, `__init__.py`, `api.py`, `const.py`, `README.md`, `CHANGELOG.md`.
- [ ] `manifest.json` `id` komt overeen met de mapnaam.
- [ ] `Provider`-klasse erft van `BaseProvider` en implementeert alle vereiste methoden.
- [ ] Geen netwerkverzoeken of bijwerkingen bij import.
- [ ] Alle tijdstempels zijn UTC ISO 8601 met `Z` en zonder microseconden.
- [ ] Kentekens genormaliseerd met `normalize_license_plate()`; `ValidationError` gegooid voor ongeldige kentekens.
- [ ] Alleen betaalde vensters in `Permit.paid_hours`.
- [ ] `start_reservation` volgt de regel "nu starten".
- [ ] Fouten omgezet naar bibliotheekexcepties; geen ruwe `aiohttp`-excepties doorgelekt.
- [ ] Tests toegevoegd (geen live aanroepen); `pytest` slaagt.
- [ ] Provider `README.md` beschrijft inloggegevens, operaties, beperkingen en mapping-notities.
- [ ] Provider `CHANGELOG.md` heeft een `Unreleased`-sectie.

## Opmerkingen

- `Leidschendam-Voorburg` en `Schouwen-Duiveland` zijn uitgecommentarieerd in `providers.yaml` vanwege bekende problemen met hun portals. Zie de opmerkingen in dat bestand voor details.
- De `demo`-provider is alleen ingeschakeld als `city_visitor_parking: demo: true` is ingesteld in `configuration.yaml`. Voeg geen echte gemeenten toe met `provider_id: demo`.
- Basis-URLs van gemeenten mogen niet hardgecodeerd worden in de providercode. De integratie levert ze via `providers.yaml` tijdens runtime.
