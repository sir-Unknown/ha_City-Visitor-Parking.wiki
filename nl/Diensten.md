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
    response_variable: reservering
mode: single
```

Tijden zonder tijdzone-offset gebruiken de tijdzone van Home Assistant.

- **Nu starten:** een `start_time` op of vóór het huidige tijdstip start de reservering nu. DVS Portal, 2park en Rotterdam starten op de huidige minuut; Den Haag start op het huidige tijdstip.
- **Parkeergebied:** bij een vergunning met meerdere parkeergebieden kies je met het optionele `parking_area_id` het parkeergebied. Laat je het weg, dan wordt het standaard parkeergebied uit de [opties](Opties-en-Entiteiten) gebruikt. Een ID dat niet bij de vergunning hoort, wordt geweigerd. De ID's staan in de lijst `parking_areas` van `get_status`.
- **Eerst controleren, dan opnieuw proberen:** na een fout waarbij de uitkomst onbekend is (bijvoorbeeld een netwerkfout of time-out) controleert de integratie eerst de reserveringen bij de aanbieder. Is de reservering geboekt, dan slaagt de actie. Alleen als er niets is geboekt, probeert ze het opnieuw, na 2 seconden en daarna na 5 seconden, dus hooguit 3 pogingen. Mislukt de controle zelf, dan is de uitkomst onbekend en volgt er geen nieuwe poging. Een weigering door de aanbieder, ongeldige invoer of een mislukte aanmelding wordt nooit opnieuw geprobeerd.

De actie geeft de reservering terug zoals de aanbieder die heeft bevestigd:

```yaml
reservation_id: "JOUW_RESERVERING_ID"
start_time: "2026-03-26T10:00:00+00:00"
end_time: "2026-03-26T12:00:00+00:00"
status: planned  # active als de reservering al is gestart
attempts: 1
```

Mogelijke fouten:

- *De aanbieder heeft het starten van de reservering geweigerd*, met de reden van de aanbieder als die er een geeft.
- *De reservering is na 3 pogingen niet gestart.*
- *Het is onbekend of de reservering is gestart.* Controleer de parkeerapp of -website van de gemeente voordat je het opnieuw probeert.

Zie [Probleemoplossing](Probleemoplossing#reservering-start-niet) voor wat je kunt doen.

## Voorbeeld: reservering wijzigen

```yaml
alias: Bezoekersparkeren verlengen
sequence:
  - service: city_visitor_parking.update_reservation
    data:
      device_id: JOUW_APPARAAT_ID
      reservation_id: JOUW_RESERVERING_ID
      end_time: "2026-03-26T14:00:00+00:00"
    response_variable: reservering
mode: single
```

- **Tijden:** een nieuwe `start_time` of `end_time` wordt in de reservering zelf gewijzigd als de aanbieder dat ondersteunt. Welke velden een aanbieder kan wijzigen, verschilt; kan dat niet, dan wordt de reservering vervangen zoals hieronder.
- **Kenteken:** een ander `license_plate` vervangt de reservering. Er start een nieuwe reservering in hetzelfde parkeergebied, daarna wordt de oude beëindigd. Tijden die je weglaat, worden van de oude reservering overgenomen. Weigert de aanbieder de nieuwe reservering, dan blijft de oude staan. Het huidige kenteken telt niet als wijziging.
- **Eén reservering tegelijk:** een vergunning die maar één reservering tegelijk toestaat, of waarvan het saldo niet voor beide genoeg is, weigert de nieuwe reservering. Beëindig de reservering dan en start een nieuwe.

De actie geeft de reservering terug zoals `start_reservation` dat doet (zonder `attempts`). Na een vervanging is `reservation_id` die van de nieuwe reservering.

Mogelijke fouten:

- *De reservering staat niet in de laatste gegevens van de provider*: geef de starttijd, eindtijd en het kenteken zelf op, of controleer de reservering-ID.
- *De reservering met het nieuwe kenteken is gestart, maar de oude reservering kon niet worden beëindigd.* Beëindig de oude zelf.
- *De oude reservering is beëindigd, maar de nieuwe reservering is niet bevestigd.* Controleer de parkeerapp of -website van de gemeente voordat je die opnieuw start.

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
- `get_status` geeft de huidige betaalde/gratis status terug (`state` en `is_paid_now`), plus de effectieve en provider-vensters en de betaalde tijden van de provider (`paid_hours`). Deze velden op het hoogste niveau beschrijven het standaard parkeergebied. Bij een vergunning met parkeergebieden bevat `parking_areas` elk parkeergebied (standaard eerst) met `parking_area_id`, `name`, status en vensters; bij vergunningen zonder parkeergebieden is de lijst leeg.
- `get_entry_info` geeft niet-gevoelige metadata over de geconfigureerde vergunning terug.
