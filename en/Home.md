# City Visitor Parking

Manage Dutch municipality visitor parking permits directly from Home Assistant.

## Quick start

1. Install the integration (HACS or manual).
2. Add **City Visitor Parking** in **Settings -> Devices & services**.
3. Select municipality, sign in, and choose a permit.
4. Use services or the Lovelace card to start/end reservations.

## Use cases

- Start a visitor parking session from a dashboard card or an automation.
- Update/extend a running session when plans change.
- End a session manually or automatically when parking becomes free.
- Monitor paid/free status and remaining balance.
- Use favorites to quickly select license plates.

## Supported functionality

- Authenticate with the provider portal.
- List and select permits.
- Start, update, and end sessions.
- Manage favorites (add, update, remove).
- List favorites and reservations for automations.
- Create sensors for status and balance.

## Supported municipalities

Supported providers are defined in `custom_components/city_visitor_parking/providers.yaml`.

- Apeldoorn
- Bloemendaal
- Delft
- Den Haag
- 's-Hertogenbosch
- Doetinchem (via Buha)
- Groningen
- Haarlem
- Harlingen
- Heemstede
- Heerenveen
- Heerlen
- Hengelo
- Katwijk
- Leiden
- Leidschendam-Voorburg
- Middelburg
- Nijmegen
- Nissewaard
- Oldenzaal
- Rijswijk
- Roermond
- Rotterdam
- Schouwen-Duiveland
- Sittard-Geleen
- Smallingerland
- Súdwest-Fryslân
- Veere
- Venlo
- Vlissingen
- Waadhoeke
- Waalwijk
- Weert
- Zaanstad
- Zevenaar
- Zutphen
- Zwolle

If your municipality/provider is missing, open an issue and include your municipality name and permit type (no credentials).

## Known limitations

- Paid/free status is based on the configured paid time windows.
- Available service fields can differ per municipality/provider.
- `update_reservation` may not be available for every provider or may have provider-specific constraints.
- Provider portals can change without notice, which can break sign-in or session actions.

## Data update

- Data is refreshed periodically to keep sensors and session state up to date.
- Home Assistant will refresh after service calls (start/update/end) so changes show quickly.

The exact polling interval is defined in the integration and may vary by provider and Home Assistant scheduling.

## Documentation

- [Installation](Installation)
- [Configuration](Configuration)
- [Options & entities](Options-and-Entities)
- [Services](Services)
- [Lovelace cards](Lovelace-Cards)
- [Blueprints](Blueprints)
- [Troubleshooting](Troubleshooting)
- [Privacy](Privacy)
- [Examples](Examples)
- [Development](Development)
- [Nederlands](Nederlands)

## Project links

- Repository: <https://github.com/sir-Unknown/ha_City-Visitor-Parking>
- Issues: <https://github.com/sir-Unknown/ha_City-Visitor-Parking/issues>
- Library: <https://github.com/sir-Unknown/pyCityVisitorParking>
