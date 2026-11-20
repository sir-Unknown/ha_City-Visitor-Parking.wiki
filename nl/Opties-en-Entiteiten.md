# Opties en entiteiten

## Opties

- **Betaalde tijdvensters**
  Definieer betaalde parkeervensters per weekdag. Indeling: `UU:MM-UU:MM`. Meerdere vensters per dag: `09:00-13:00, 14:00-17:30`.

- **Automatisch beëindigen als gratis**
  Beëindig een actieve sessie automatisch als parkeren gratis wordt.

- **Standaard parkeergebied**
  Alleen voor vergunningen met meerdere parkeergebieden. Het parkeergebied dat in de kaart vooraf is gekozen en dat wordt gebruikt als een reservering geen parkeergebied noemt. De sensoren voor betaald parkeren volgen dit parkeergebied.

- **Beschrijving**
  Hernoem de configuratie-entry zoals weergegeven in de UI. Handig om meerdere entries te onderscheiden.

## Entiteiten

Entiteiten worden aangemaakt per configuratie-entry. Vind ze via **Instellingen** > **Apparaten & diensten** > **City Visitor Parking** > jouw entry.

Typische sensoren:

- Actieve sessies
- Resterend saldo
- Betaald parkeren: `paid` of `free` (inclusief tijdstip van volgende wijziging)
- Start en einde betaald parkeren, ook zoals de provider ze doorgeeft
- Favorieten (aantal)

Entiteiten worden gegroepeerd op één apparaat per entry.

Als een update bij de gemeente mislukt, worden alle entiteiten van die entry **niet beschikbaar** tot de volgende geslaagde update. Ze blijven dus niet de laatst bekende waarden tonen. Gebruik in automatiseringen `not_from: unavailable` bij statustriggers om deze overgangen te negeren.

### Parkeergebieden

Sommige vergunningen gelden voor meerdere parkeergebieden (bijvoorbeeld in Rotterdam). Bij deze vergunningen krijgt elk parkeergebied eigen sensoren: **Parkeergebied *naam*: betaald parkeren** (`paid` of `free`), en de start en het einde van betaald parkeren (ook zoals de provider ze doorgeeft). Sensoren voor een parkeergebied dat later aan de vergunning wordt toegevoegd, verschijnen vanzelf.

### Upgraden naar v0.6.0

v0.6.0 hernoemt de waarden van betaald parkeren. Na de upgrade toont Home Assistant eenmalig een reparatiemelding, **Waarden van betaald parkeren hernoemd**.

| Waar | Oud | Nieuw |
|---|---|---|
| Status van de sensor Betaald parkeren | `chargeable` | `paid` (`free` blijft) |
| Sensorattribuut | `is_chargeable_now` | `is_paid_now` |
| Reactie van `get_status` | `zone_validity` | `paid_hours` |
| Reactie van `get_status` | `is_chargeable_now` | `is_paid_now` |

De sensornamen noemen nu "betaald parkeren". De unieke ID's worden gemigreerd, dus entiteit-ID's en geschiedenis blijven behouden: een oud entiteit-ID zoals `sensor.…_permit_zone_availability` of `sensor.…_chargeable_window_start` houdt zijn object-ID.

Pas automatiseringen, scripts en templates aan die de oude waarden gebruiken. Daarna kun je de reparatiemelding negeren.

### Entiteitenoverzicht

Entiteiten zijn zichtbaar op de apparaatpagina in **Instellingen → Apparaten & diensten**.

Voor een vergunning met een monetair saldo (bijv. euro's):

![Entiteiten – monetair saldo](screenshots/dienst-sensoren-saldo-euro.png)

Voor een vergunning met een tijdsaldo (bijv. uren):

![Entiteiten – tijdsaldo](screenshots/dienst-sensoren-saldo-tijd.png)
