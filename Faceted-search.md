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