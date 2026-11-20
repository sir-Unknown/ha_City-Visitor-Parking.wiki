# Configuratie

## Integratie toevoegen

1. Ga naar **Instellingen -> Apparaten & diensten**.
2. Selecteer **Integratie toevoegen**.
3. Zoek naar **City Visitor Parking**.
4. Selecteer jouw gemeente (of kies **Overig** voor handmatige provider-instelling).
5. Meld je aan en selecteer jouw vergunning.
6. Optioneel: stel een beschrijving in zodat meerdere entries gemakkelijk te onderscheiden zijn.

Voeg de integratie meerdere keren toe als je meerdere vergunningen wilt gebruiken.

## Demomodus

Om de integratie te proberen zonder een echt parkeeraccount, schakel je de demomodus in via `configuration.yaml`:

```yaml
city_visitor_parking:
  demo: true
```

Herstart Home Assistant en voeg de integratie daarna toe zoals gewoonlijk. Vier demogemeenten verschijnen in het keuzemenu — **Den Haag Demo**, **Eindhoven Demo**, **Groningen Demo** en **Rotterdam Demo**. Ze geven vaste gegevens terug en accepteren elke gebruikersnaam en elk wachtwoord. De vergunning van Rotterdam Demo heeft meerdere parkeergebieden, elk met eigen betaalde tijden, zodat je de keuze van het parkeergebied en de sensoren per parkeergebied kunt uitproberen.

Demomodus is standaard uitgeschakeld. Verwijder de optie (of stel deze in op `false`) om de demo-entries weer te verbergen.

## Herautenticatie

Een verlopen sessie wordt automatisch vernieuwd. Home Assistant vraagt om herautenticatie als de gemeente de opgeslagen inloggegevens weigert, bijvoorbeeld na een wachtwoordwijziging. Meldt de gemeente fouten op een andere manier, dan duurt dat ongeveer 15 minuten.

Inloggegevens bijwerken:

1. Open **Instellingen -> Apparaten & diensten**.
2. Open jouw **City Visitor Parking**-entry.
3. Start herautenticatie en werk de inloggegevens bij.
