Wordclouds hebben wij niet geïmplementeerd in onze zoekmachine. We hebben geprobeerd om de [Significant Terms Aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-significantterms-aggregation.html) van elasticsearch te gebruiken:

`"aggregations": {
                "wordCloudInfo" : {
                    "significant_terms" : {"field": "title"}
                }
            }`

Deze significante termen halen wij nu uit de titel maar hebben wij geprobeerd om uit de tekst te halen. Dit bleek echter teveel geheugen te kosten en daardoor is de keuze gemaakt om de titel te gebruiken om de wordcloud te genereren. De aggregation geeft terug een lijst met termen en de score op basis van een score-metriek die elasticsearch heeft uitgekozen. De resultaten zien er als volgt uit voor de term "Japan":

`
{u'wordCloudInfo': 
{u'buckets': 
[{u'bg_count': 2709, u'score': 3.5607888766668463, u'key': u'japan', u'doc_count': 2067}, {u'bg_count': 11495, u'score': 2.001816130376008, u'key': u'wall', u'doc_count': 3225}, {u'bg_count': 11423, u'score': 1.9907918052823375, u'key': u'street', u'doc_count': 3206}, {u'bg_count': 7597, u'score': 1.9848144498548275, u'key': u'wisselkoersen', u'doc_count': 2603}, {u'bg_count': 19187, u'score': 1.5381766457405017, u'key': u'beurs', u'doc_count': 3680}, {u'bg_count': 14228, u'score': 1.3845198747727907, u'key': u'york', u'doc_count': 3000}, {u'bg_count': 14848, u'score': 1.3568932123473816, u'key': u'new', u'doc_count': 3036}, {u'bg_count': 1393, u'score': 1.0542530229244678, u'key': u'beleggingsinstellingen', u'doc_count': 808}, {u'bg_count': 4761, u'score': 0.808140271763186, u'key': u'tokio', u'doc_count': 1319}, {u'bg_count': 2813, u'score': 0.7648462165370259, u'key': u'japanse', u'doc_count': 983}], u'doc_count': 49762}}
`

Het idee was om deze termen te gebruiken om een wordcloud te genereren maar dat is ons uiteindelijk niet gelukt om in php via python te doen. Deze functionaliteit is er dus niet, alleen de data is er.



