# City Visitor Parking

Beheer bezoekersparkeervergunningen van Nederlandse gemeenten direct vanuit Home Assistant.

## Snel starten

1. Installeer de integratie (HACS of handmatig).
2. Voeg **City Visitor Parking** toe via **Instellingen -> Apparaten & diensten**.
3. Selecteer je gemeente, meld je aan en kies een vergunning.
4. Gebruik diensten of de Lovelace-kaart om reserveringen te starten en te beëindigen.

## Toepassingen

- Start een bezoekersparkeersessie vanuit een dashboardkaart of een automatisering.
- Werk een lopende sessie bij of verleng deze als plannen veranderen.
- Beëindig een sessie handmatig of automatisch als parkeren gratis wordt.
- Monitor de betaalde/gratis status en het resterende saldo.
- Gebruik favorieten om snel kentekens te selecteren.

## Ondersteunde functionaliteit

- Authenticeren bij de providerportal.
- Vergunningen weergeven en selecteren.
- Sessies starten, bijwerken en beëindigen.
- Favorieten beheren (toevoegen, bijwerken, verwijderen).
- Favorieten en reserveringen weergeven voor automatiseringen.
- Sensoren aanmaken voor status en saldo.

## Ondersteunde gemeenten

Ondersteunde providers zijn gedefinieerd in `custom_components/city_visitor_parking/providers.yaml`.

- Apeldoorn
- Bloemendaal
- Delft
- Den Haag
- 's-Hertogenbosch
- Doetinchem (via Buha)
- Groningen
- Haarlem
- Harlingen
- Heemstede
- Heerenveen
- Heerlen
- Hengelo
- Katwijk
- Leiden
- Leidschendam-Voorburg
- Middelburg
- Nijmegen
- Nissewaard
- Oldenzaal
- Rijswijk
- Roermond
- Rotterdam
- Schouwen-Duiveland
- Sittard-Geleen
- Smallingerland
- Súdwest-Fryslân
- Veere
- Venlo
- Vlissingen
- Waadhoeke
- Waalwijk
- Weert
- Zaanstad
- Zevenaar
- Zutphen
- Zwolle

Staat jouw gemeente er niet bij? Open dan een issue met de naam van je gemeente en het vergunningtype (geen inloggegevens).

## Bekende beperkingen

- De betaalde/gratis status is gebaseerd op de geconfigureerde betaalde tijdvensters.
- De beschikbare dienstvelden kunnen per gemeente/provider verschillen.
- `update_reservation` is mogelijk niet beschikbaar bij elke provider of kent provider-specifieke beperkingen.
- Providerportals kunnen zonder voorafgaande kennisgeving wijzigen, wat aanmelden of sessieacties kan verstoren.

## Gegevensverversing

- Gegevens worden periodiek vernieuwd om sensoren en sessiestatus actueel te houden.
- Home Assistant vernieuwt na dienstaanroepen (starten/bijwerken/beëindigen) zodat wijzigingen snel zichtbaar zijn.

Het exacte polling-interval is gedefinieerd in de integratie en kan per provider en Home Assistant-planning variëren.

## Documentatie

- [Installatie](Installatie)
- [Configuratie](Configuratie)
- [Opties & entiteiten](Opties-en-Entiteiten)
- [Diensten](Diensten)
- [Lovelace-kaarten](Lovelace-Cards)
- [Blueprints](Blueprints)
- [Probleemoplossing](Probleemoplossing)
- [Privacy](Privacy)
- [Voorbeelden](Voorbeelden)
- [Ontwikkeling](Ontwikkeling)
- [Gemeenten toevoegen](gemeenten-toevoegen)
- [English](../en/Home)

## Projectlinks

- Repository: <https://github.com/sir-Unknown/ha_City-Visitor-Parking>
- Issues: <https://github.com/sir-Unknown/ha_City-Visitor-Parking/issues>
- Bibliotheek: <https://github.com/sir-Unknown/pyCityVisitorParking>
