# Lovelace-kaarten

## Kaarttype

- `custom:city-visitor-parking-card`

## Minimaal voorbeeld

```yaml
type: custom:city-visitor-parking-card
title: Bezoekersparkeren
```

## Kaartmodi

De kaart ondersteunt twee weergavemodi, instelbaar via de visuele editor of via YAML.

### Reservering starten

Gebruik deze modus om een vergunning, bezoekernaam, kenteken en tijdvenster in te vullen en vervolgens een reservering te starten.

Bij een vergunning met twee of meer parkeergebieden toont het formulier ook een keuze **Parkeergebied**, met de betaalde tijden van het gekozen parkeergebied. Het standaard parkeergebied uit de [opties van de integratie](Opties-en-Entiteiten) is vooraf gekozen. Zet **Toon parkeergebied** (`show_parking_area: false`) uit om de keuze te verbergen; de kaart gebruikt dan altijd het standaard parkeergebied.

Na een geslaagde start toont de kaart "Je reservering is gestart en loopt tot …" of, bij een latere start, "Je reservering is gepland van … tot …".

![Kaartconfiguratie – reservering starten](screenshots/kaartconfiguratie-reservering-starten.png)

Het formulier voordat er een reservering actief is:

![Reserveringsformulier – leeg](screenshots/card-reservering-formulier-leeg.png)

Na het indienen verschijnt de actieve reservering aan de rechterkant:

![Één actieve reservering](screenshots/card-reservering-actief-een.png)

Meerdere vergunningen kunnen tegelijkertijd gebruikt worden — elke reservering verschijnt in de actieve lijst:

![Twee actieve reserveringen](screenshots/card-reservering-twee-actief.png)

![Drie actieve reserveringen](screenshots/card-reservering-drie-actief.png)

Een tweede bezoeker kan geregistreerd worden terwijl er al een reservering loopt:

![Tweede bezoeker wordt toegevoegd](screenshots/card-reservering-tweede-bezoeker.png)

### Actieve reserveringen

Gebruik deze modus om alleen de lijst met lopende reserveringen te tonen, zonder het boekingsformulier.

![Kaartconfiguratie – actieve reserveringen](screenshots/kaartconfiguratie-actieve-reserveringen.png)

## Algemene opties

- `title`
- `icon`
- `theme`
- `config_entry_id` (handig bij meerdere integratie-entries)
- `show_favorites`
- `show_start_time`
- `show_end_time`
- `show_parking_area` (standaard `true`)

## YAML-dashboard resource

Voeg toe als `module`-resource:

- `/city_visitor_parking/city-visitor-parking-card.js`

Als je nog `city-visitor-parking-active-card.js` gebruikt, zie dan de migratienotities in de hoofdrepository.
