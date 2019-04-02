The SDG knowledge organization system (KOS) consists currently of two parts:

* SDG ontology: [sdgs-ontology.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdgs-ontology.ttl)
* SDG KOS data [sdgs-kos.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdgs-kos.ttl)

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

The SDG KOS data describes all _instance data_ of the goal-target-indicator-series hierarchy. Further, it includes a selection of mappings to external vocabularies: 

* UNBIS and EuroVoc taxonomies (see also: [[Tagging information resources]]), which capture the keywords associated with specific SDG entities;
* the matching entities in the [SDG Interface Ontology](https://github.com/SDG-InterfaceOntology/sdgio), developed as another SDG-targeted linked data initiative within the UN structures;
* the matching SDG Goals in [Wikidata](https://www.wikidata.org/wiki/Q7649586).

## Access and querying

The SDG knowledge resources can be accessed and queried using the following tools and services:

1. via the VocBench3 knowledge editor available at http://35.231.89.123:1979/vocbench3 (user & password on request);
2. via the GraphDB (RDF store) dashboard and the corresponding SPARQL endpoint available at http://35.231.89.123:7200 (user & password on request);
3. via an open GraphQL service (see: [[GraphQL endpoint]]).
