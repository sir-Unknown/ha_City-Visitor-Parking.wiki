# Options and entities

## Options

- **Paid time windows**
  Define paid parking windows per weekday. Format: `HH:MM-HH:MM`. Multiple windows per day: `09:00-13:00, 14:00-17:30`.

- **Auto-end when free**
  End an active session automatically when parking becomes free.

- **Default parking area**
  Only for permits with several parking areas. The parking area that is preselected in the card and used when a reservation does not name a parking area. The paid parking sensors follow this parking area.

- **Description**
  Rename the config entry as shown in the UI. Useful to distinguish multiple entries.

## Entities

Entities are created per config entry. Find them via **Settings** > **Devices & services** > **City Visitor Parking** > your entry.

Typical sensors:

- Active sessions
- Remaining balance
- Paid parking: `paid` or `free` (including next change time)
- Paid parking start and paid parking end, also as reported by the provider
- Favorites (count)

Entities are created per config entry and grouped on one device per entry.

When an update from the municipality fails, all entities of that entry become **unavailable** until the next successful update. They do not keep showing the last known values. In automations, use `not_from: unavailable` on state triggers to ignore these transitions.

### Parking areas

Some permits cover several parking areas (for example in Rotterdam). For these permits, each parking area gets its own sensors: **Parking area *name* paid parking** (`paid` or `free`), and its paid parking start and end (also as reported by the provider). Sensors for a parking area that is added to the permit later appear automatically.

### Upgrading to v0.6.0

v0.6.0 renames the paid parking values. Home Assistant shows a one-time repair issue, **Paid parking values renamed**, after the upgrade.

| Where | Old | New |
|---|---|---|
| Paid parking sensor state | `chargeable` | `paid` (`free` stays) |
| Sensor attribute | `is_chargeable_now` | `is_paid_now` |
| `get_status` response | `zone_validity` | `paid_hours` |
| `get_status` response | `is_chargeable_now` | `is_paid_now` |

The sensor names now say "paid parking". Their unique IDs are migrated, so entity IDs and history stay: an old entity ID such as `sensor.…_permit_zone_availability` or `sensor.…_chargeable_window_start` keeps its object ID.

Update automations, scripts and templates that use the old values. You can then ignore the repair issue.

### Entity overview

Entities are visible on the device page in **Settings → Devices & services**.

For a permit with a monetary balance (e.g. euros):

![Entities – monetary balance](screenshots/dienst-sensoren-saldo-euro.png)

For a permit with a time balance (e.g. hours):

![Entities – time balance](screenshots/dienst-sensoren-saldo-tijd.png)
