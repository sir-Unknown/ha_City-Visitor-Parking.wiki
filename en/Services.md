# Services

Service fields can differ per municipality and permit. Check **Developer Tools -> Services** for the exact schema.

## Available services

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

## Routing with multiple entries

All action services are routed by `device_id`, so each call targets exactly one configured entry.

## Example: start reservation

```yaml
alias: Start visitor parking
sequence:
  - service: city_visitor_parking.start_reservation
    data:
      device_id: YOUR_DEVICE_ID
      license_plate: YOUR_LICENSE_PLATE
      start_time: "2026-03-26T10:00:00+00:00"
      end_time: "2026-03-26T12:00:00+00:00"
    response_variable: reservation
mode: single
```

Times without a time zone offset use the Home Assistant time zone.

- **Start now:** a `start_time` at or before the current time starts the reservation now. DVS Portal, 2park and Rotterdam start at the current minute; The Hague starts at the current time.
- **Parking area:** for a permit with several parking areas, the optional `parking_area_id` selects the parking area. Leave it out to use the default parking area from the [options](Options-and-Entities). An ID that does not belong to the permit is refused. Find the IDs in the `parking_areas` list of `get_status`.
- **Check before retry:** after an error that leaves the outcome unknown (for example a network error or a time-out), the integration checks the provider's reservations first. If the reservation was booked, the action succeeds. Only if nothing was booked does it try again, after 2 seconds and then after 5 seconds, so 3 attempts at most. If the check itself fails, the result is unknown and there is no retry. A refusal by the provider, invalid input or a sign-in failure is never retried.

The action returns the reservation as the provider confirmed it:

```yaml
reservation_id: "YOUR_RESERVATION_ID"
start_time: "2026-03-26T10:00:00+00:00"
end_time: "2026-03-26T12:00:00+00:00"
status: planned  # active when the reservation has already started
attempts: 1
```

Possible errors:

- *The provider refused to start the reservation*, with the provider's reason when it gives one.
- *The reservation was not started after 3 attempts.*
- *It is unknown whether the reservation was started.* Check the municipality's parking app or website before you try again.

See [Troubleshooting](Troubleshooting#reservation-does-not-start) for what to do.

## Example: update reservation

```yaml
alias: Extend visitor parking
sequence:
  - service: city_visitor_parking.update_reservation
    data:
      device_id: YOUR_DEVICE_ID
      reservation_id: YOUR_RESERVATION_ID
      end_time: "2026-03-26T14:00:00+00:00"
    response_variable: reservation
mode: single
```

- **Times:** a new `start_time` or `end_time` is changed in place when the provider supports it. Which fields a provider can change differs; when it cannot, the reservation is replaced as below.
- **License plate:** a different `license_plate` replaces the reservation. A new reservation is started in the same parking area, then the old one is ended. Times you leave out are taken from the old reservation. If the new reservation is refused, the old one stays. The current license plate counts as no change.
- **One reservation at a time:** a permit that allows only one reservation at a time, or whose balance does not cover both, refuses the new reservation. End the reservation and start a new one instead.

The action returns the reservation like `start_reservation` does (without `attempts`). After a replacement, `reservation_id` is the new one.

Possible errors:

- *The reservation is not in the latest data from the provider*: provide the start time, end time, and license plate yourself, or check the reservation ID.
- *The reservation with the new license plate was started, but the old reservation could not be ended.* End the old one yourself.
- *The old reservation was ended, but the new reservation was not confirmed.* Check the municipality's parking app or website before you start it again.

## Example: end reservation

```yaml
alias: End visitor parking
sequence:
  - service: city_visitor_parking.end_reservation
    data:
      device_id: YOUR_DEVICE_ID
      reservation_id: YOUR_RESERVATION_ID
mode: single
```

## Service responses

- `list_favorites` returns raw license plates.
- `list_reservations` can return raw license plates and additional details when available.
- `get_status` returns the current paid/free state (`state` and `is_paid_now`) plus the effective and provider windows and the provider's paid hours (`paid_hours`). These top-level fields describe the default parking area. For a permit with parking areas, `parking_areas` lists each parking area (default first) with its `parking_area_id`, `name`, state and windows; it is empty for permits without parking areas.
- `get_entry_info` returns non-sensitive metadata about the configured permit.
