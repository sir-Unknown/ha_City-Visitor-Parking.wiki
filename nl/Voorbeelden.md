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
  - service: city_visitor_parking.end_reservation
    data:
      license_plate: JOUW_KENTEKEN
mode: single
```
