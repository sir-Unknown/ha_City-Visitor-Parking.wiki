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

## Bij het openen van een issue

Vermeld:

- Home Assistant-versie
- Integratieversie
- Gemeente en vergunningtype (geen inloggegevens)
- Stappen om het probleem te reproduceren en het verwachte resultaat
- Relevant fragment uit het foutopsporingslogboek
- Diagnostische gegevens (geredigeerd)
