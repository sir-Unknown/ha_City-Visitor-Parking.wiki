# Opties en entiteiten

## Opties

- **Betaalde tijdvensters**
  Definieer betaalde parkeervensters per weekdag. Indeling: `UU:MM-UU:MM`. Meerdere vensters per dag: `09:00-13:00, 14:00-17:30`.

- **Automatisch beëindigen als gratis**
  Beëindig een actieve sessie automatisch als parkeren gratis wordt.

- **Beschrijving**
  Hernoem de configuratie-entry zoals weergegeven in de UI. Handig om meerdere entries te onderscheiden.

## Entiteiten

Entiteiten worden aangemaakt per configuratie-entry. Vind ze via **Instellingen** > **Apparaten & diensten** > **City Visitor Parking** > jouw entry.

Typische sensoren:

- Actieve sessies
- Resterend saldo
- Betaald of gratis (inclusief tijdstip van volgende wijziging)
- Begin en einde van het betaalde venster
- Favorieten (aantal)

Entiteiten worden gegroepeerd op één apparaat per entry.

Als een update bij de gemeente mislukt, worden alle entiteiten van die entry **niet beschikbaar** tot de volgende geslaagde update. Ze blijven dus niet de laatst bekende waarden tonen. Gebruik in automatiseringen `not_from: unavailable` bij statustriggers om deze overgangen te negeren.

### Entiteitenoverzicht

Entiteiten zijn zichtbaar op de apparaatpagina in **Instellingen → Apparaten & diensten**.

Voor een vergunning met een monetair saldo (bijv. euro's):

![Entiteiten – monetair saldo](screenshots/dienst-sensoren-saldo-euro.png)

Voor een vergunning met een tijdsaldo (bijv. uren):

![Entiteiten – tijdsaldo](screenshots/dienst-sensoren-saldo-tijd.png)
