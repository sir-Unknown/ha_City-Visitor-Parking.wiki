# Lovelace cards

## Card type

- `custom:city-visitor-parking-card`

## Minimal example

```yaml
type: custom:city-visitor-parking-card
title: Visitor parking
```

## Card modes

The card supports two display modes, selectable in the visual editor or via YAML.

### Start reservation

Use this mode to fill in a permit, visitor name, licence plate, and time window, then start a reservation.

For a permit with two or more parking areas, the form also shows a **Parking area** picker with the paid hours of the chosen parking area. The default parking area from the [integration options](Options-and-Entities) is preselected. Turn off **Show parking area** (`show_parking_area: false`) to hide the picker; the card then always uses the default parking area.

After a successful start the card shows "Your reservation started and runs until …" or, for a later start, "Your reservation is planned from … to …".

![Card configuration – start reservation](screenshots/kaartconfiguratie-reservering-starten.png)

The form before any reservation is active:

![Reservation form – empty](screenshots/card-reservering-formulier-leeg.png)

After submitting, the active reservation appears on the right:

![One active reservation](screenshots/card-reservering-actief-een.png)

Multiple permits can be used simultaneously — each reservation appears in the active list:

![Two active reservations](screenshots/card-reservering-twee-actief.png)

![Three active reservations](screenshots/card-reservering-drie-actief.png)

A second visitor can be registered while a reservation is already running:

![Second visitor being added](screenshots/card-reservering-tweede-bezoeker.png)

### Active reservations

Use this mode to show only the list of running reservations, without the booking form.

![Card configuration – active reservations](screenshots/kaartconfiguratie-actieve-reserveringen.png)

## Common options

- `title`
- `icon`
- `theme`
- `config_entry_id` (useful with multiple integration entries)
- `show_favorites`
- `show_start_time`
- `show_end_time`
- `show_parking_area` (default `true`)

## YAML dashboards resource

Add as `module` resource:

- `/city_visitor_parking/city-visitor-parking-card.js`

If you still use `city-visitor-parking-active-card.js`, see migration notes in the main repo.
