# Voorbeelden

## Parkeren beëindigen als het gratis wordt

Optie 1:

- Schakel de integratie-optie **reservering automatisch beëindigen als parkeren gratis is** in.

Optie 2:

- Maak een automatisering op basis van de sensor **Betaald parkeren**, die naar `free` gaat als parkeren gratis wordt.

## Basis-automatisering

```yaml
alias: Bezoekersparkeren beëindigen als het gratis wordt
trigger:
  - platform: state
    entity_id: sensor.JOUW_BETAALD_GRATIS_SENSOR
    to: free
condition: []
action:
  # Haal de reserveringen van de vergunning op en beëindig de reserveringen die al zijn gestart.
  - service: city_visitor_parking.list_reservations
    data:
      device_id: JOUW_APPARAAT_ID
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
                device_id: JOUW_APPARAAT_ID
                reservation_id: "{{ repeat.item.reservation_id }}"
mode: single
```
