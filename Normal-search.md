# Normal search

Voor de normale search hebben wij gekozen om de query te laten matchen met alleen de text. Dit is de query die wij gebruiken voor onze normal search:

```
query = {
            "query" : {
                "query_string": {
                    "fields": ["text"],
                    "query": search
                }
            },
}
```

Voor de ranking hebben wij gebruik gemaakt van de build-in ranking in elasticsearch. De normal search werkt redelijk goed, alleen soms worden er dubbele resultaten getoond, zoals bij de query japan. De kwaliteit van onze normal search is daarom ook niet optimaal, maar wij zijn tevreden over de resultaten. We hebben gebruik gemaakt van Apache en xampp om zo een webpagina te gebruiken als onze layout van onze zoekmachine.

# SERP
Als de gebruiker zijn query heeft ingevoerd dan laat de resultaten pagina alle resultaten zien met titel, datum en beschrijving. De beschrijving laat de zin zien waar het query woord is gevonden, het query woord is dik gedrukt. Ook is er te zien hoeveel hits er zijn en hoeveel tijd het heeft gekost om het op te zoeken. Er is een hyperlink geplaatst op de titel van het artikel en deze brengt je naar een pagina waar een foto met het krant artikel te zien is.