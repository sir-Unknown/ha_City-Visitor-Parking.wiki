# Troubleshooting

## Sign-in failed

Reauthenticate via **Settings -> Devices & services -> City Visitor Parking**.

## Sensors are unavailable

The last update from the municipality failed. The integration signs in again by itself when a session has expired, at most once every 15 minutes, so a short outage usually recovers without action. If the sensors stay unavailable, check the next sections and enable debug logging.

## Cannot connect

- Check network connectivity
- Check whether municipality/provider is available

## No permits found

Confirm your account has an active visitor parking permit.

## Reservation does not start

`start_reservation` and the card can report:

- **The provider refused to start the reservation** (sometimes with the provider's reason). The municipality did not book it and the integration does not retry. Fix the cause and try again.
- **The reservation was not started after N attempts.** Nothing was booked; the integration checked before each new attempt. Check the municipality's parking app or website, then try again later.
- **It is unknown whether the reservation was started.** The integration could not check the reservations after an error. Check the municipality's parking app or website before you try again, so you do not book twice.

See [Services](Services#example-start-reservation) for how the check and retry work.

## Repair issue "Paid parking values renamed"

This issue appears once after the upgrade to v0.6.0. Update automations, scripts and templates that use `chargeable`, `is_chargeable_now` or `zone_validity`, then ignore the issue. See [Upgrading to v0.6.0](Options-and-Entities#upgrading-to-v060).

## Entity IDs are too long

Each permit gets one device named `{municipality} - {permit ID}`, and its entity IDs start with that name. Some municipalities, such as Rotterdam, use long permit IDs. For shorter entity IDs, rename the device under **Settings** → **Devices & services** → **Devices** and let Home Assistant rename the entity IDs as well. Then update automations and dashboards that use the old entity IDs.

## Enable debug logging

Log all City Visitor Parking activity (integration + providers):

```yaml
logger:
  default: info
  logs:
    custom_components.city_visitor_parking: debug
    pycityvisitorparking: debug
```

To limit logging to a specific provider:

```yaml
logger:
  default: info
  logs:
    custom_components.city_visitor_parking: debug
    pycityvisitorparking.provider.the_hague: debug
```

Available provider logger names:

| Provider | Logger name |
|---|---|
| The Hague | `pycityvisitorparking.provider.the_hague` |
| 2park | `pycityvisitorparking.provider.2park` |
| DVSportal | `pycityvisitorparking.provider.dvsportal` |
| Rotterdam | `pycityvisitorparking.provider.rotterdam` |

## When opening an issue

Include:

- Home Assistant version
- Integration version
- Municipality and permit type (no credentials)
- Steps to reproduce and expected result
- Relevant debug log excerpt
- Diagnostics (redacted; they include the time of the last successful update)
