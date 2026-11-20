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
  # Get the reservations of the permit, then end the ones that have started.
  - service: city_visitor_parking.list_reservations
    data:
      device_id: YOUR_DEVICE_ID
    response_variable: result
  - repeat:
      for_each: "{{ result.reservations }}"
      sequence:
        - if:
            - condition: template
              value_template: "{{ as_datetime(repeat.item.start_time) <= now() }}"
          then:
            - service: city_visitor_parking.end_reservation
              data:
                device_id: YOUR_DEVICE_ID
                reservation_id: "{{ repeat.item.reservation_id }}"
mode: single
```
