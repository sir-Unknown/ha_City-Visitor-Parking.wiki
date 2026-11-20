# Probleemoplossing

## Aanmelden mislukt

Herautenticeer via **Instellingen -> Apparaten & diensten -> City Visitor Parking**.

## Sensoren zijn niet beschikbaar

De laatste update bij de gemeente is mislukt. De integratie meldt zich zelf opnieuw aan als een sessie is verlopen, hooguit één keer per 15 minuten, dus een korte storing herstelt meestal vanzelf. Blijven de sensoren niet beschikbaar, bekijk dan de volgende secties en schakel foutopsporing via het logboek in.

## Kan geen verbinding maken

- Controleer de netwerkverbinding.
- Controleer of de gemeente/provider beschikbaar is.

## Geen vergunningen gevonden

Controleer of jouw account een actieve bezoekersparkeervergunning heeft.

## Reservering start niet

`start_reservation` en de kaart kunnen melden:

- **De aanbieder heeft het starten van de reservering geweigerd** (soms met de reden van de aanbieder). De gemeente heeft niets geboekt en de integratie probeert het niet opnieuw. Los de oorzaak op en probeer het opnieuw.
- **De reservering is na N pogingen niet gestart.** Er is niets geboekt; de integratie heeft vóór elke nieuwe poging gecontroleerd. Controleer de parkeerapp of -website van de gemeente en probeer het later opnieuw.
- **Het is onbekend of de reservering is gestart.** De integratie kon na een fout de reserveringen niet controleren. Controleer de parkeerapp of -website van de gemeente voordat je het opnieuw probeert, zodat je niet dubbel boekt.

Zie [Diensten](Diensten#voorbeeld-reservering-starten) voor hoe de controle en de nieuwe pogingen werken.

## Reparatiemelding "Waarden van betaald parkeren hernoemd"

Deze melding verschijnt eenmalig na de upgrade naar v0.6.0. Pas automatiseringen, scripts en templates aan die `chargeable`, `is_chargeable_now` of `zone_validity` gebruiken en negeer daarna de melding. Zie [Upgraden naar v0.6.0](Opties-en-Entiteiten#upgraden-naar-v060).

## Entiteit-ID's zijn te lang

Elke vergunning krijgt één apparaat met de naam `{gemeente} - {vergunning-ID}`, en de entiteit-ID's beginnen met die naam. Sommige gemeenten, zoals Rotterdam, gebruiken lange vergunning-ID's. Voor kortere entiteit-ID's hernoem je het apparaat via **Instellingen** → **Apparaten & diensten** → **Apparaten** en laat je Home Assistant ook de entiteit-ID's hernoemen. Pas daarna automatiseringen en dashboards aan die de oude entiteit-ID's gebruiken.

## Foutopsporing via logboek inschakelen

Log alle City Visitor Parking-activiteit (integratie + providers):

```yaml
logger:
  default: info
  logs:
    custom_components.city_visitor_parking: debug
    pycityvisitorparking: debug
```

Om logging te beperken tot een specifieke provider:

```yaml
logger:
  default: info
  logs:
    custom_components.city_visitor_parking: debug
    pycityvisitorparking.provider.the_hague: debug
```

Beschikbare logger-namen per provider:

| Provider | Logger-naam |
|---|---|
| Den Haag | `pycityvisitorparking.provider.the_hague` |
| 2park | `pycityvisitorparking.provider.2park` |
| DVSportal | `pycityvisitorparking.provider.dvsportal` |
| Rotterdam | `pycityvisitorparking.provider.rotterdam` |

## Bij het openen van een issue

Vermeld:

- Home Assistant-versie
- Integratieversie
- Gemeente en vergunningtype (geen inloggegevens)
- Stappen om het probleem te reproduceren en het verwachte resultaat
- Relevant fragment uit het foutopsporingslogboek
- Diagnostische gegevens (geredigeerd; ze bevatten het tijdstip van de laatste geslaagde update)
