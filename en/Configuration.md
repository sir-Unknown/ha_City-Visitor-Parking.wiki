# Configuration

## Add integration

1. Go to **Settings -> Devices & services**.
2. Select **Add integration**.
3. Search for **City Visitor Parking**.
4. Select your municipality (or choose **Other** for manual provider setup).
5. Sign in and select your permit.
6. Optional: set a description so multiple entries stay easy to distinguish.

Add the integration multiple times if you want multiple permits.

## Demo mode

To try the integration without a real parking account, enable demo mode in `configuration.yaml`:

```yaml
city_visitor_parking:
  demo: true
```

Restart Home Assistant, then add the integration as usual. Four demo municipalities appear in the dropdown — **Den Haag Demo**, **Eindhoven Demo**, **Groningen Demo**, and **Rotterdam Demo**. They return fixed data and accept any username and password. The Rotterdam Demo permit has several parking areas, each with its own paid hours, so you can try the parking area picker and the per-parking-area sensors.

Demo mode is off by default. Remove the option (or set it to `false`) to hide the demo entries again.

## Reauthentication

An expired session is renewed automatically. Home Assistant asks for reauthentication when the municipality rejects the stored credentials, for example after a password change. If the municipality reports errors in another way, this takes about 15 minutes.

To update credentials:

1. Open **Settings -> Devices & services**.
2. Open your **City Visitor Parking** entry.
3. Start reauthentication and update credentials.
