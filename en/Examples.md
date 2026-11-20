# Examples

## End parking when it becomes free

Option 1:

- Enable the integration option **auto-end reservation when free**.

Option 2:

- Build an automation based on the **Paid parking** sensor, which changes to `free` when parking becomes free.

## Skeleton automation

```yaml
alias: End visitor parking when it becomes free
trigger:
  - platform: state
    entity_id: sensor.YOUR_PAID_FREE_SENSOR
    to: free
condition: []
action:
  - service: city_visitor_parking.end_reservation
    data:
      license_plate: YOUR_LICENSE_PLATE
mode: single
```
