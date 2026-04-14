# Examples

## End parking when it becomes free

Option 1:

- Enable the integration option **auto-end reservation when free**.

Option 2:

- Build an automation based on the `permit_zone_availability` sensor.

## Skeleton automation

```yaml
alias: End visitor parking when free
trigger:
  - platform: state
    entity_id: sensor.YOUR_ZONE_AVAILABILITY_SENSOR
    to: free
condition: []
action:
  - service: city_visitor_parking.list_reservations
    data:
      device_id: YOUR_DEVICE_ID
mode: single
```
