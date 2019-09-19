The SDG knowledge organization system consists of two parts:

* SDG ontology: [sdgs-ontology.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdgs-ontology.ttl)
* SDG taxonomy:  (i) [sdg-kos-goals-targets-indicators.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-kos-goals-targets-indicators.ttl); (ii) [sdg-kos-series-2019-Q2-G-01.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-kos-series-2019-Q2-G-01.ttl); 

The SDG ontology formalizes the basic _schema_ of the SDG goal-target-indicator-series hierarchy, as depicted in the following diagram:

![SDG ontology.](https://github.com/UNStats/LOD4Stats/raw/master/docs/ontology.png)

To further increase the semantic interoperability of the SDG data, the SDG ontology is aligned with the [SKOS Core Vocabulary](http://www.w3.org/2004/02/skos/core) -- one of most broadly adopted, lightweight W3C standards, intended for representing taxonomies and thesauri. This alignment rests on the following set of sub-class and sub-property axioms:

* `sdgo:Goal rdfs:subClassOf skos:Concept`
* `sdgo:Target rdfs:subClassOf skos:Concept`
* `sdgo:Indicator rdfs:subClassOf skos:Concept`
* `sdgo:Series rdfs:subClassOf skos:Concept`
* `sdgo:hasTarget rdfs:subPropertyOf skos:narrower`
* `sdgo:hasIndicator rdfs:subClassOf skos:narrower`
* `sdgo:hasSeries rdfs:subClassOf skos:narrower`

The SDG taxonomy describes all _instance data_ of the goal-target-indicator-series hierarchy (i.e., all individual goals, targets, indicators & series). Further, it includes a selection of mappings to external vocabularies: 

* UNBIS and EuroVoc taxonomies (see also: [[Tagging information resources]]), which capture the subjects/keywords associated with specific SDG entities [sdg-kos-subject-mappings.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-kos-subject-mappings.ttl);
* the matching entities in the [SDG Interface Ontology](https://github.com/SDG-InterfaceOntology/sdgio), developed as another SDG-targeted linked data initiative within the UN structures;
* the matching SDG Goals in [Wikidata](https://www.wikidata.org/wiki/Q7649586).

The following [JSON-LD](https://json-ld.org/spec/latest/json-ld/) object presents an example description of an SDG target 01.01 in SDG KOS dataset:

```
{
    "@context": {
        "subject": "http://purl.org/dc/terms/subject",
        "notation": "http://www.w3.org/2004/02/skos/core#notation",
        "prefLabel": "http://www.w3.org/2004/02/skos/core#prefLabel",
        "inScheme": "http://www.w3.org/2004/02/skos/core#inScheme",
        "exactMatch": "http://www.w3.org/2004/02/skos/core#exactMatch",
        "hasIndicator": "http://data.un.org/ontology/sdg#hasIndicator"
    },
    "@id": "http://data.un.org/kos/sdg/1.1",
    "@type": [
        "http://data.un.org/ontology/sdg#Target",
        "http://www.w3.org/2004/02/skos/core#Concept"
    ],
    "prefLabel": [
        {
            "@value": "By 2030, eradicate extreme poverty for all people everywhere, currently measured as people living on less than $1.25 a day",
            "@language": "en"
        },
        {
            "@value": "De aquí a 2030, erradicar para todas las personas y en todo el mundo la pobreza extrema (actualmente se considera que sufren pobreza extrema las personas que viven con menos de 1,25 dólares de los Estados Unidos al día)",
            "@language": "es"
        },
        {
            "@value": "D’ici à 2030, éliminer complètement l’extrême pauvreté dans le monde entier (s’entend actuellement du fait de vivre avec moins de 1,25 dollar des États‑Unis par jour)",
            "@language": "fr"
        },
    ],
    "hasIndicator": [
        {
            "@id": "http://data.un.org/kos/sdg/C010101"
        }
    ],
    "exactMatch": [
        {
            "@id": "http://purl.unep.org/sdg/SDGIO_00000057"
        }
    ],
    "subject": [
        {
            "@id": "http://metadata.un.org/thesaurus#1005064",
            "prefLabel": "POVERTY"
        },
        {
            "@id": "http://eurovoc.europa.eu/2281",
            "prefLabel": "poverty"
        },
        {
            "@id": "http://eurovoc.europa.eu/2062",
            "prefLabel": "standard of living"
        },
        {
            "@id": "http://metadata.un.org/thesaurus#1000544",
            "prefLabel": "BASIC NEEDS"
        },
        {
            "@id": "http://eurovoc.europa.eu/6781",
            "prefLabel": "basic needs"
        },
        {
            "@id": "http://metadata.un.org/thesaurus#1006166",
            "prefLabel": "STANDARD OF LIVING"
        }
    ],
    "notation": [
        "01.01",
        "1.1"
    ],
    "inScheme": {
        "@id": "http://data.un.org/kos/sdg"
    }
}
```

### Access and querying

The SDG knowledge resources can be accessed and queried using the following tools and services:

1. via the VocBench3 knowledge editor available at http://sdg-links.org:1979/vocbench3 (user & password on request);
2. via the GraphDB (RDF store) dashboard and the corresponding SPARQL endpoint available at http://sdg-links.org:7200 (user & password on request);
3. via an open GraphQL and JSON-LD services (see: [[Query endpoints]]).
