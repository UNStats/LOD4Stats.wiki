The SDG knowledge organization system (KOS) consists currently of two parts:

* SDG ontology: [sdgs-ontology.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdgs-ontology.ttl)
* SDG kos data [sdgs-kos.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdgs-kos.ttl)

The SDG ontology formalizes the basic schema of the SDG goal-target-indicator-series hierarchy, as depicted in the following diagram:

![SDG ontology.](https://github.com/UNStats/LOD4Stats/raw/master/docs/ontology.png)

The SDG KOS data describes all instances of the goal-target-indicator-series hierarchy. Additionally, it also includs: 

* (a selection of) their tags from UNBIS and EuroVoc taxonomies (see also: [[Tagging information resources]])
* mappings to the matching entities from the [SDG Interface Ontology](https://github.com/SDG-InterfaceOntology/sdgio), developed as another SDG-driven linked data initiative within the UN structures.

## Access and querying

The SDG knowledge resources can be accessed and queried using the following tools and services:

1. via the VocBench3 knowledge editor available at http://35.231.89.123:1979/vocbench3 (user & password on request);
2. via the GraphDB (RDF store) dashboard and the corresponding SPARQL endpoint available at http://35.231.89.123:7200 (user & password on request);
3. via an open GraphQL service (see: [[GraphQL endpoint]]).
