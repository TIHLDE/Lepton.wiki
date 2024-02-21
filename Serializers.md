I Django refererer en serializer til et verktøy som brukes til å konvertere komplekse datatyper, som modeller og spørringer, til JSON-format som kan sendes via HTTP-forespørsler. Dette gjør det enklere å sende data mellom klienter og servere i en webapplikasjon. Serializers i Django hjelper også til med å validere data før de blir lagret i databasen, og de kan også brukes til å deserialisere data, altså konvertere JSON-data tilbake til Python-objekter. Dette er spesielt nyttig for å håndtere data i API-er.


## Serializer arv
I likhet med modeller har vi en egendefinert klasse som vi arver fra. Denne klassen er valgfri, men er absolutt nødvendig hvis man har en modell som er koblet til en fil. Du kan lese mer om denne klassen og hvordan vi håndterer filopplastning [her.](https://github.com/TIHLDE/Lepton/wiki/Filopplastning)


Det er dermed to måter å definere en serializer klasse på. Enten å arve fra filopplastningklassen slik:

```python
from app.common.serializers import BaseModelSerializer

class MySerializer(BaseModelSerializer):
    ...
```

Eller at man arver fra Django sin BaseModel (vår BaseModelSerializer gjør dette også):

```python
from rest_framework import serializers

class MySerializer(serializers.ModelSerializer):
    ...
```

## Validert data
En av oppgavene til en serializer er å hente inn data som den validerer opp mot en valgt modell. Dette fungerer ved at Django har innebygd funksjonalitet som sjekker om innsendt data er riktig datatyper slik som vi har spesifisert i modellen.

```python
from rest_framework import serializers

class MySerializer(serializers.ModelSerializer):
    class Meta:
        model = MyModel
        fields = (
            "id",
            "title",
            "description"
        )
```

Her ser vi et eksempel på hvordan man velger hvilken model vi skal bruke, og hvilke felter i modellen som skal valideres. Det er ikke alltid vi trenger å validere alle felter fra modellen, men det er viktig å vite at det er kun de spesifiserte feltene som kommer videre. Hvis du fyller inn en body til en POST request med "username" også, vil dette bli filtrert bort etter at den har kjørt gjennom serializern, fordi det ikke er en del av den validerte dataen.

## Utfylling av data fra fremmednøkkel
Slik vi så i eksempelet over validerer data for utvalgte felter fra en modell. Men si vi har en fremmednøkkel til User modellen i vår modell. Da vil user feltet kun returnere id til User. 

```python
from rest_framework import serializers

class MySerializer(serializers.ModelSerializer):
    user = UserSerializer(many=False)

    class Meta:
        model = MyModel
        fields = (
            "id",
            "title",
            "description",
            "user"
        )
```

I dette tilfellet velger vi å spesifisere at feltet "user" skal hente data fra UserSerializer. Dette vil si at hvis UserSerializer har feltene user_id og first_name definert, vil vi få et JSON objekt med denne dataen.

## Egendefinert felt
Et annet vanlig eksempel er at man ønsker å velge selv hva som skal komme fra et felt. Et eksempel på dette er hvis vi vil at title skal legge ved "Tittel:" på starten av title.

```python
from rest_framework import serializers

class MySerializer(serializers.ModelSerializer):
    user = UserSerializer(many=False)
    title = serializers.SerializerMethodField()

    class Meta:
        model = MyModel
        fields = (
            "id",
            "title",
            "description",
            "user"
        )

    def get_title(self, obj):
        return f"Tittel: {obj.title}"
```
Her ser vi hvordan vi kan definere at title skal være en SerializerMethodField. Dette vil si at vi kan lage en funksjon som må ha navnet get_<feltnavn>. Her kan vi returnere hva som skal vises. Så i vårt tilfelle returnerer vi at title skal returnere en streng med "Tittel:" i starten.


