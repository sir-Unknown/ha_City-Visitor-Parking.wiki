# Lovelace cards

## Card type

- `custom:city-visitor-parking-card`

## Minimal example

```yaml
type: custom:city-visitor-parking-card
title: Visitor parking
```

## Common options

- `title`
- `icon`
- `theme`
- `config_entry_id` (useful with multiple integration entries)
- `show_favorites`
- `show_start_time`
- `show_end_time`

## YAML dashboards resource

Add as `module` resource:

- `/city_visitor_parking/city-visitor-parking-card.js`

If you still use `city-visitor-parking-active-card.js`, see migration notes in the main repo.
