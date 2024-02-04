Django er et rammeverk som gjør det for oss som utviklere, lettere å utvikle et REST API. Dette vil si at vi kan benytte oss av innebygd funksjonalitet til å håndtere forespørsler fra frontend, og sende tilbake svar på disse forespørslene.

## Er Django svart magi?
Som ny utvikler i Django sitt økosystem så kan det virke som om django utøver magi. Dette er så klart ikke sant, men det er derimot mye kode og filer som kjører i bakgrunnen av Django som gjør at man kan utføre mye funksjonalitet med lite kode. På godt og vondt er dette noe som gjør Django til et kraftig verktøy, men som kan være forvirrende å forstå og lære.

## Fremgangsmåte
Django sin arkitektur er bygd opp ved det man kaller "apps". Dette vil si at man kan kategorisere ulike endepunkt i sine egne apps. En app er rett og slett en egen mappe, som inneholder et sett med egne mapper som har ulike funksjonaliteter.

```
app/
├─ content/
   ├─ models/
   ├─ serializers/
   ├─ views/
   ├─ apps.py
   ├─ urls.py
```
 