# Blueprints

Kant-en-klare automatiserings-blueprints zijn beschikbaar om bezoekersparkeerregistratie te automatiseren zonder automations zelf te hoeven schrijven.

Blueprints zijn beschikbaar in de repository:

- `blueprints/smart_parking_registration_en.yaml`
- `blueprints/smart_parking_registration_nl.yaml`

## Wat doet het

De **Automatische Parkeerregistratie**-blueprint handelt de volledige flow af met behulp van zones, Bluetooth en mobiele notificaties:

- Detecteert aankomst in een geconfigureerde zone en vraagt om een kenteken te registreren
- Gebruikt Bluetooth (auto of carkit) om direct bij verbinding of verbreking een notificatie te sturen
- Stuurt elk uur een herinnering tijdens een actieve reservering
- Geeft een melding als een reservering extern geannuleerd wordt of als je vertrekt zonder te registreren

Beschikbaar in het Engels en Nederlands.

## Importeerlinks

- Engelstalige blueprint importeren:
  <https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsir-Unknown%2Fha_City-Visitor-Parking%2Fblob%2Fmain%2Fblueprints%2Fsmart_parking_registration_en.yaml>
- Nederlandstalige blueprint importeren:
  <https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsir-Unknown%2Fha_City-Visitor-Parking%2Fblob%2Fmain%2Fblueprints%2Fsmart_parking_registration_nl.yaml>

## Volledige referentie

Zie [blueprints/README.md](https://github.com/sir-Unknown/ha_City-Visitor-Parking/blob/main/blueprints/README.md) voor installatie-instructies en de volledige configuratiereferentie.
