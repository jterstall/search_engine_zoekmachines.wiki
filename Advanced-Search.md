**Wat we gedaan hebben:**

We hebben er voor gekozen om gebruik te maken van de query_string in Elasticsearch.
In deze queries kunnen alle operators gebruikt worden die in [deze](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html) link wordt beschreven

Verder kan de gebruiker ervoor kiezen om op bepaalde jaren te zoeken door in de dropdown lijst een jaar te selecteren en kan de gebruiker ervoor kiezen om alleen in de titel, body of allebei te zoeken met behulp van vinkjes. Dit hebben we gedaan omdat de gebruiker zoveel mogelijk vrijheid moet hebben om zijn/haar zoekopdracht te specificeren.

Alles is functioneel in dit onderdeel. Een punt voor verbetering is echter dat de resultaten nog duplicates bevatten die er niet uitgehaald worden door het python script.

Met dit onderdeel zijn wij erg tevreden. Zoeken per jaar, titel en body werken naar behoren en ook kan de gebruiker hele specifieke queries uitvoeren als deze enige kennis van boolean queries heeft.
