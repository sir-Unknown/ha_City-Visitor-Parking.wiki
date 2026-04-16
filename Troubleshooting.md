# Troubleshooting

## Sign-in failed

Reauthenticate via **Settings -> Devices & services -> City Visitor Parking**.

## Cannot connect

- Check network connectivity
- Check whether municipality/provider is available

## No permits found

Confirm your account has an active visitor parking permit.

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

## When opening an issue

Include:

- Home Assistant version
- Integration version
- Municipality and permit type (no credentials)
- Steps to reproduce and expected result
- Relevant debug log excerpt
- Diagnostics (redacted)
