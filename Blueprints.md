# Blueprints

Ready-made automation blueprints are available to automate visitor parking registration without writing automations from scratch.

Automation blueprints are available in the repository:

- `blueprints/smart_parking_registration_en.yaml`
- `blueprints/smart_parking_registration_nl.yaml`

## What it does

The **Automatic Parking Registration** blueprint handles the full flow using zone detection, Bluetooth, and mobile notifications:

- Detects arrival in a configured zone and prompts to register a license plate
- Uses Bluetooth (car or car kit) to trigger notifications immediately on connect or disconnect
- Sends hourly reminders during an active reservation
- Notifies when a reservation is canceled externally or when leaving without registering

Available in English and Dutch.

## Import links

- English blueprint import:
  <https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsir-Unknown%2Fha_City-Visitor-Parking%2Fblob%2Fmain%2Fblueprints%2Fsmart_parking_registration_en.yaml>
- Dutch blueprint import:
  <https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsir-Unknown%2Fha_City-Visitor-Parking%2Fblob%2Fmain%2Fblueprints%2Fsmart_parking_registration_nl.yaml>

## Full reference

See [blueprints/README.md](https://github.com/sir-Unknown/ha_City-Visitor-Parking/blob/main/blueprints/README.md) for installation instructions and full configuration reference.
