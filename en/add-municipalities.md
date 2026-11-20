# Adding municipalities

Not a developer? You can [open an issue](https://github.com/sir-Unknown/ha_City-Visitor-Parking/issues/new) to request support for your municipality. Note that adding a new municipality requires active collaboration from your side: you will be asked to provide diagnostic logs, confirm which parking portal your municipality uses, and — if the parking system is not yet supported — possibly give the maintainer temporary access to your account so the API can be investigated. Without that cooperation the maintainer cannot add the municipality.

If you are a developer and want to contribute the support yourself, this page explains how — either as a quick `providers.yaml` change (when the parking system is already supported) or as a full new provider implementation.

## Architecture overview

Support for a municipality is split across two repositories:

| Repository | What it contains |
|---|---|
| [pyCityVisitorParking](https://github.com/sir-Unknown/pyCityVisitorParking) | Provider implementations — one per parking system (DVS Portal, 2park, The Hague, Rotterdam, …) |
| [ha_City-Visitor-Parking](https://github.com/sir-Unknown/ha_City-Visitor-Parking) | `providers.yaml` — maps each municipality to a provider and its URLs |

Adding a new municipality usually only requires a change to **`providers.yaml`** in the HA integration repository. A new provider implementation in the library is only needed when the municipality uses a parking system that is not yet supported.

## Step 1 — identify the parking system

Open the municipality's parking portal and note the URL. The URL determines which provider to use:

| URL pattern | Provider ID | Example |
|---|---|---|
| Contains `/DVSPortal/` or `/DVSWebAPI/` | `dvsportal` | `parkeren.nijmegen.nl`, `parkeren.leiden.nl` |
| `mijn.2park.nl` | `2park` | `mijn.2park.nl` |
| `bezoek.rotterdam.nl` | `rotterdam` | `bezoek.rotterdam.nl` |
| Other | New provider needed | `parkerendenhaag.denhaag.nl` |

To confirm, log in to the portal and open the browser's network tab. DVS Portal calls go to `/DVSWebAPI/api/…` or `/DVSPortal/api/…`. 2park calls go to `/gsmpark-app-www/json/…`.

## Step 2a — add an entry to `providers.yaml` (existing provider)

Most municipalities run DVS Portal or 2park, so adding them is a single-file change.

Open `custom_components/city_visitor_parking/providers.yaml` in the `ha_City-Visitor-Parking` repository and add a new entry.

### DVS Portal municipality

The API path is either `/DVSWebAPI/api` or `/DVSPortal/api`. Check the network tab of the portal to see which one is used. The GUI URL always ends in `/DVSPortal/`.

```yaml
<municipality_key>:
  municipality_name: Municipality Name
  provider_id: dvsportal
  base_url: "https://parkeren.<municipality>.nl"
  gui_url: "https://parkeren.<municipality>.nl/DVSPortal/"
  api_url: "/DVSWebAPI/api"
```

Replace `api_url` with `/DVSPortal/api` if that is the path the portal uses.

**Example — Leiden:**

```yaml
leiden:
  municipality_name: Leiden
  provider_id: dvsportal
  base_url: "https://parkeren.leiden.nl"
  gui_url: "https://parkeren.leiden.nl/DVSPortal/"
  api_url: "/DVSWebAPI/api"
```

### 2park municipality

All 2park municipalities share the same base URL. Only the `municipality_name` and the key change.

```yaml
<municipality_key>:
  municipality_name: Municipality Name
  provider_id: 2park
  base_url: "https://mijn.2park.nl"
  gui_url: "https://mijn.2park.nl/"
  api_url: "/gsmpark-app-www/json"
```

**Example — Harderwijk:**

```yaml
harderwijk:
  municipality_name: Harderwijk
  provider_id: 2park
  base_url: "https://mijn.2park.nl"
  gui_url: "https://mijn.2park.nl/"
  api_url: "/gsmpark-app-www/json"
```

### Field reference

| Field | Required | Description |
|---|---|---|
| `municipality_name` | Yes | Display name shown in the integration config flow. |
| `provider_id` | Yes | ID of the provider (`dvsportal`, `2park`, …). Must match a provider in pyCityVisitorParking. |
| `base_url` | Yes | Base URL of the parking portal, without a trailing slash (2park is the exception). |
| `gui_url` | No | Direct link to the portal UI, used for troubleshooting links. |
| `api_url` | No | API path appended to `base_url`. Overrides the provider's default when set. |

The YAML key (e.g. `leiden`, `bergen_op_zoom`) is an internal identifier. Use lowercase, replace spaces and hyphens with underscores, and drop accents. It must be unique within `providers.yaml`.

## Step 2b — implement a new provider (new parking system)

If the municipality uses a parking system not covered by any existing provider, a new provider must be implemented in the `pyCityVisitorParking` library first.

### Library-side: create the provider

Create a folder under `src/pycityvisitorparking/provider/<provider_id>/` with these files:

```
src/pycityvisitorparking/provider/<provider_id>/
  manifest.json
  __init__.py
  api.py
  const.py
  README.md
  CHANGELOG.md
```

The `<provider_id>` must be lowercase and match the `id` field in `manifest.json`.

**`manifest.json`** — declare capabilities:

```json
{
  "id": "<provider_id>",
  "name": "Display Name",
  "capabilities": {
    "favorite_update_fields": ["license_plate", "name"],
    "reservation_update_fields": ["end_time"],
    "balance_units": ["MINUTE"]
  }
}
```

Set `favorite_update_fields` to `[]` if the provider does not support updating favorites. Set `reservation_update_fields` to `[]` if reservation updates are not supported.

If a reservation needs a choice first (for example a zone or a parking machine), add `"reservation_target_selection"` to the capabilities: `"list"` when the user picks one of the targets from `list_reservation_targets()`, or `"free_input"` when that list only holds suggestions and the provider also accepts other IDs it can resolve. Leave it out when there is nothing to choose. The integration shows these reservation targets as parking areas.

**`__init__.py`** — export the provider class:

```python
from .api import Provider

__all__ = ["Provider"]
```

**`api.py`** — implement `BaseProvider` from `pycityvisitorparking.provider.base`. The class must implement all required async methods: `login`, `get_permit`, `list_reservations`, `start_reservation`, `update_reservation`, `end_reservation`, `list_favorites`, `add_favorite`, `update_favorite`, and `remove_favorite`.

Key implementation rules (see also `src/pycityvisitorparking/provider/README.md`):

- Accept credentials as `username` / `password` keyword arguments. Raise `ValidationError` for missing keys, `AuthError` for wrong credentials.
- Build request URLs with `base_url + api_uri` via `BaseProvider._build_url()`. Do not hardcode URLs in provider code.
- Return all timestamps as UTC ISO 8601 strings ending in `Z` (no microseconds).
- Normalize every license plate with `normalize_license_plate()`. Raise `ValidationError` for empty or invalid plates.
- Map all responses into the public dataclasses: `Permit`, `Reservation`, `Favorite`, `PaidHoursBlock`, and `ReservationTarget`.
- Include only paid windows in `Permit.paid_hours` using `filter_paid_hours()`. Each `ReservationTarget` has its own `paid_hours`.
- For providers with reservation targets, implement `list_reservation_targets()` (default target first, empty list when there is nothing to choose), validate `reservation_target_id` in `start_reservation` with `_validate_reservation_target_id()`, and return the booked target as `Reservation.reservation_target_id`.
- Treat a `start_reservation` `start_time` at or before now as "start now": start now, without a lead, with `self._start_not_before_now(start, whole_minute=...)` (`True` when the backend works with whole minutes), and send a later start unchanged. A backend that rejects the start must raise `ProviderError` with `error_code=ErrorCode.PROVIDER_REJECTED`, never fail silently.
- Use the injected `aiohttp.ClientSession`. Never make network calls at import time.
- Translate all network and HTTP errors into library exceptions. Never let raw `aiohttp` exceptions propagate.

Add tests under the provider folder (no live calls — use mocks and fixtures):

```
src/pycityvisitorparking/provider/<provider_id>/tests/
  test_mapping.py
  test_provider.py
```

Run the test suite before opening a PR:

```bash
cd /workspaces/pyCityVisitorParking
hatch run test:run
```

### Integration-side: register the municipality

After the new provider is released to PyPI and the library dependency is updated, add the municipality entry to `providers.yaml` exactly as described in [Step 2a](#step-2a--add-an-entry-to-providersyaml-existing-provider), using the new `provider_id`.

## Step 3 — update the README

Add the municipality to the supported municipalities table in `README.md` of the `ha_City-Visitor-Parking` repository.

## Step 4 — verify locally

Test the new entry before opening a PR:

1. Start Home Assistant locally (see [Development](Development)).
2. Add the integration and select the new municipality.
3. Log in with real credentials and confirm a permit is detected.
4. If using the DVS Portal provider, run the live check script to confirm all operations work:

```bash
cd /workspaces/pyCityVisitorParking
PYTHONPATH=src PROVIDER_ID=dvsportal BASE_URL=https://parkeren.<municipality>.nl \
  USERNAME=... PASSWORD=... \
  python scripts/provider_live_check.py
```

## PR checklist

**For a `providers.yaml`-only PR (`ha_City-Visitor-Parking`):**

- [ ] New entry added to `providers.yaml` with the correct `provider_id`, `base_url`, `gui_url`, and `api_url`.
- [ ] `municipality_name` matches the official Dutch name.
- [ ] Entry verified by logging in with real credentials.
- [ ] Municipality added to the supported municipalities table in `README.md`.

**For a new provider PR (`pyCityVisitorParking`):**

- [ ] All required files present: `manifest.json`, `__init__.py`, `api.py`, `const.py`, `README.md`, `CHANGELOG.md`.
- [ ] `manifest.json` `id` matches the folder name.
- [ ] `Provider` class inherits `BaseProvider` and implements all required methods.
- [ ] No network calls or side effects at import time.
- [ ] All timestamps are UTC ISO 8601 with `Z` and no microseconds.
- [ ] License plates normalized with `normalize_license_plate()`; `ValidationError` raised for invalid plates.
- [ ] Only paid windows in `Permit.paid_hours`.
- [ ] `start_reservation` follows the "start now" rule.
- [ ] Errors mapped to library exceptions; no raw `aiohttp` exceptions leaked.
- [ ] Tests added (no live calls); `pytest` passes.
- [ ] Provider `README.md` describes credentials, operations, limitations, and mapping notes.
- [ ] Provider `CHANGELOG.md` has an `Unreleased` section.

## Notes

- `Leidschendam-Voorburg` and `Schouwen-Duiveland` are commented out in `providers.yaml` because their portals have known issues. See the comments in that file for details.
- The `demo` provider is enabled only when `city_visitor_parking: demo: true` is set in `configuration.yaml`. Do not add real municipalities with `provider_id: demo`.
- Municipality base URLs must not be hardcoded in provider code. The integration supplies them via `providers.yaml` at runtime.
