# Diensten

De velden van diensten kunnen per gemeente en vergunning verschillen. Controleer **Ontwikkelaarshulpmiddelen -> Diensten** voor het exacte schema.

## Beschikbare diensten

- `city_visitor_parking.start_reservation`
- `city_visitor_parking.update_reservation`
- `city_visitor_parking.end_reservation`
- `city_visitor_parking.add_favorite`
- `city_visitor_parking.update_favorite`
- `city_visitor_parking.remove_favorite`
- `city_visitor_parking.list_reservations`
- `city_visitor_parking.list_favorites`
- `city_visitor_parking.get_status`
- `city_visitor_parking.get_entry_info`

## Routering met meerdere entries

Alle actiediensten worden gerouteerd via `device_id`, zodat elke aanroep precies één geconfigureerde entry bereikt.

## Voorbeeld: reservering starten

```yaml
alias: Bezoekersparkeren starten
sequence:
  - service: city_visitor_parking.start_reservation
    data:
      device_id: JOUW_APPARAAT_ID
      license_plate: JOUW_KENTEKEN
      start_time: "2026-03-26T10:00:00+00:00"
      end_time: "2026-03-26T12:00:00+00:00"
mode: single
```

## Voorbeeld: reservering beëindigen

```yaml
alias: Bezoekersparkeren beëindigen
sequence:
  - service: city_visitor_parking.end_reservation
    data:
      device_id: JOUW_APPARAAT_ID
      reservation_id: JOUW_RESERVERING_ID
mode: single
```

## Reacties van diensten

- `list_favorites` geeft ruwe kentekens terug.
- `list_reservations` kan ruwe kentekens en aanvullende details teruggeven indien beschikbaar.
- `get_status` geeft de huidige betaalde/gratis status terug, plus de effectieve en provider-vensters.
- `get_entry_info` geeft niet-gevoelige metadata over de geconfigureerde vergunning terug.
