# Faceted search

Wij hebben ervoor gekozen om de user te laten zoeken op een jaartal van de artikelen. Op de SERP is een dropdown menu aanwezig waar de gebruiker een jaartal kan kiezen. De query die we hiervoor gebruiken.
```
query= {
                "query": {
                    "bool": {
                        "must": [
                        {
                            "query_string": {
                                "fields" : field,
                                "query" : search
                            }
                        },
                        {
                            "range" : {
                                "date": {
                                    "gte": year + "||/y",
                                    "lte": year + "||/y",
                                    "format": "yyyy"
                                }
                            }
                        }
                        ]
                    }
                },
}
```

Hierbij filtert hij de query met het gekozen jaartal van de gebruiker. De resultaten bestaan daardoor alleen maar uit hits met het gekozen jaartal. Meerdere facets waren niet mogelijk met de data die wij hadden opgeslagen in json. De kwaliteit van deze faceted search is optimaal, omdat hij altijd op het goeie jaartal zoekt. Er verbeter punt kan zijn dat je op meerdere jaartallen te gelijk kan zoeken.