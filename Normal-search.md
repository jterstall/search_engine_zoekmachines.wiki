Voor de normale search hebben wij gekozen voor de volgende query:
    query = {
                "query" : {
                     "query_string": {
                         "fields": field,
                         "query": search
                    }
                },
    }