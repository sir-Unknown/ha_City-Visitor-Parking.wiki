# Options and entities

## Options

- **Paid time windows**
  Define paid parking windows per weekday. Format: `HH:MM-HH:MM`. Multiple windows per day: `09:00-13:00, 14:00-17:30`.

- **Auto-end when free**
  End an active session automatically when parking becomes free.

- **Description**
  Rename the config entry as shown in the UI. Useful to distinguish multiple entries.

## Entities

Entities are created per config entry. Find them via **Settings** > **Devices & services** > **City Visitor Parking** > your entry.

Typical sensors:

- Active sessions
- Remaining balance
- Paid or free (including next change time)
- Paid window start and paid window end
- Favorites (count)

Entities are created per config entry and grouped on one device per entry.

### Entity overview

Entities are visible on the device page in **Settings → Devices & services**.

For a permit with a monetary balance (e.g. euros):

![Entities – monetary balance](screenshots/dienst-sensoren-saldo-euro.png)

For a permit with a time balance (e.g. hours):

![Entities – time balance](screenshots/dienst-sensoren-saldo-tijd.png)
