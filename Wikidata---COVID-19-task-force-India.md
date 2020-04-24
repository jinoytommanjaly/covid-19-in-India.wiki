[WHO](https://en.wikipedia.org/wiki/World_Health_Organization) has declared Coronavirus disease (COVID-19) as epidemic affecting 184 countries as Pandemic. The first case of the [2020 coronavirus pandemic in India](https://en.wikipedia.org/wiki/2020_coronavirus_pandemic_in_India) was reported on 30 January 2020 in Kerala State, originating from China.

A on-wiki page was created in Wikidata under [WikiProject India](https://www.wikidata.org/wiki/Wikidata:WikiProject_India/COVID-19_task_force) to co-ordinate the activities as the disease is spreading rapidly in different states of India.

As the part of this a task was set up to create items in Wikidata for daily bulletins published by Indian state government due to the COVID-19.

This area is archive of collections of Media bulletins published by different state governments of India.

The media bulletins published by various state goverments are linked to Wikidata for references. The items that are created fore each state can be accessed by using sparql qery which is given in descriptions of each state.
***
[Join the Wiki Project COVID-19](https://www.wikidata.org/wiki/Wikidata:WikiProject_COVID-19) to add resources and items related to COVID-19 in World and pick up a task and start contributing to the knowledge base.

[Join the Wiki Project task COVID-19 India](https://www.wikidata.org/wiki/Wikidata:WikiProject_India/COVID-19_task_force) to add resources and items related to COVID-19 in India and pick up a task and start contributing to the knowledge base.
***
#### For getting Media Bulletins of Kerala Government date wise (English and Malayalam)
##### Here is the query in SPARQL:
```SPARQL
SELECT ?item ?label ?publication_date ?full_work_available_at WHERE {
  ?item wdt:P31 wd:Q88163834.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".
    ?item rdfs:label ?label.
  }
  ?item wdt:P921 wd:Q87429464.
  OPTIONAL { ?item wdt:P577 ?publication_date. }
  OPTIONAL { ?item wdt:P953 ?full_work_available_at. }
}
ORDER BY DESC (?publication_date)
```
* [Try this query now](https://w.wiki/LAx)

#### For getting Media Bulletins of Tamil Nadu Government date wise (English)
##### Here is the query in SPARQL:
```SPARQL
SELECT ?item ?label ?publication_date ?full_work_available_at WHERE {
  ?item wdt:P31 wd:Q88163834.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".
    ?item rdfs:label ?label.
  }
  ?item wdt:P921 wd:Q87821841.
  OPTIONAL { ?item wdt:P577 ?publication_date. }
  OPTIONAL { ?item wdt:P953 ?full_work_available_at. }
}
ORDER BY DESC (?publication_date)
```
* [Try this query now](https://w.wiki/LAz)

#### For getting Media Bulletins of Karnataka Government date wise (English and Kannada)
##### Here is the query in SPARQL:
```SPARQL
SELECT ?item ?label ?publication_date ?full_work_available_at WHERE {
  ?item wdt:P31 wd:Q88163834.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".
    ?item rdfs:label ?label.
  }
  ?item wdt:P921 wd:Q87763738.
  OPTIONAL { ?item wdt:P577 ?publication_date. }
  OPTIONAL { ?item wdt:P953 ?full_work_available_at. }
}
ORDER BY DESC (?publication_date)
```
* [Try this query now](https://w.wiki/LAk)

#### For getting Media Bulletins of Delhi Government date wise (English)
##### Here is the query in SPARQL:
```SPARQL
SELECT ?item ?label ?publication_date ?full_work_available_at WHERE {
  ?item wdt:P31 wd:Q88163834.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".
    ?item rdfs:label ?label.
  }
  ?item wdt:P921 wd:Q87821864.
  OPTIONAL { ?item wdt:P577 ?publication_date. }
  OPTIONAL { ?item wdt:P953 ?full_work_available_at. }
}
ORDER BY DESC (?publication_date)
```
* [Try this query now](https://w.wiki/LB2)

#### For getting Media Bulletins of Telengana Government date wise (English)
##### Here is the query in SPARQL:
```SPARQL
SELECT ?item ?label ?publication_date ?full_work_available_at WHERE {
  ?item wdt:P31 wd:Q88163834.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".
    ?item rdfs:label ?label.
  }
  ?item wdt:P921 wd:Q87822053.
  OPTIONAL { ?item wdt:P577 ?publication_date. }
  OPTIONAL { ?item wdt:P953 ?full_work_available_at. }
}
ORDER BY DESC (?publication_date)
```
+ [Try this query now](https://w.wiki/LBN)

#### For getting Media Bulletins of West Bengal Government date wise (English)
##### Here is the query in SPARQL:
```SELECT ?item ?label ?publication_date ?full_work_available_at WHERE {
  ?item wdt:P31 wd:Q88163834.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en".
    ?item rdfs:label ?label.
  }
  ?item wdt:P921 wd:Q87833915.
  OPTIONAL { ?item wdt:P577 ?publication_date. }
  OPTIONAL { ?item wdt:P953 ?full_work_available_at. }
}
ORDER BY DESC (?publication_date)
```
+ [Try this query now](https://w.wiki/LG3)

#### For getting Media Bulletins of Gujarat Government date wise (Gujarati)
##### Here is the query in SPARQL:
```SELECT ?item ?itemLabel ?publication_date ?full_work_available_at WHERE {
  ?item wdt:P31 wd:Q88163834.
  ?item wdt:P921 wd:Q88097247.
  OPTIONAL { ?item wdt:P577 ?publication_date. }
  OPTIONAL { ?item wdt:P953 ?full_work_available_at. }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
ORDER BY DESC (?publication_date)
```
+ [Try this query now](https://w.wiki/NtT)