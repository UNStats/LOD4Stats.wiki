[Sustainable Development Links](http://linkedsdg.org) (SDL) is a demo web app utilising linked data techniques and resources for connecting and discovering diverse types of SDG information resources. 

The end-to-end information extraction and discovery pipeline implemented and supported in the SDL app comprises the following steps:

1. Extracting textual content from text documents (PDF, DOC, DOCX, HTML) - uploaded from the local machine or referenced via a URL. 
2. Extracting SDG-related concepts from UNBIS & EuroVoc SKOS taxonomies from the text obtained in step 1.
3. Extracting geographic areas from text obtained in step 1.
4. Querying the triple store with the [[SDG Knowledge Organization System]] to find SDG entities (goals, targets, indicators, series) related directly or indirectly to the extracted concepts. 
5. Exposing the data about those entities via a JSON-LD resource description API (see: [[Query endpoints]]).
6. Exposing the snippets of statistical data corresponding to selected data series and the extracted geographic areas.

### Sustainable Development Links - screenshot

<p align="center">
  <img src="https://github.com/UNStats/LOD4Stats/raw/master/docs/SDL-results.png">
</p>


### Underlying mechanism 

The key mechanism underpinning SDL is the one described in the section [Content linking](https://github.com/UNStats/LOD4Stats/wiki/Tagging-information-resources-and-linking-content#content-linking). Essentially, as the SDG entities and the uploaded text documents are described using subject tags (SKOS concepts URIs) from the same taxonomies (UNBIS & EuroVoc) it is possible to find and analyse existing paths between such resources using standard graph queries. Depending on the frequency of extracted concepts and the number of paths linking those concepts to the SDG entities, we are further able to determine the relevance of each entity to the submitted document. 

In the case of SDG entities, the subject tags are expected to be part of the existing, curated [[SDG Knowledge Organization System]]. Meanwhile, the tags over text documents are discovered by means of an automated concept extraction service. The use of well-curated, standard SKOS taxonomies (here UNBIS & EruoVoc) as the source of the subject tags, identifiable by URIs, is invaluable in this application, as the concepts are connected in semantically coherent graph structures (with sibling concepts/synonyms, broader concepts/parents) that can be traversed automatically with preservation of the intended meaning. Moreover, the multilingual labels for taxonomy concepts should enable easy transfer of concepts.

### Example

The combined value of the employed linked data artefacts and data processing services described above, enable discovery of the following sample path:

1. Document: [Conserve and sustainably use the oceans, seas and marine resources for sustainable development](http://www.transforming-tourism.org/goal-14-life-below-water.html)
2. Identified text passage with a keyword included: "[...] _beaches estuaries dune systems mangroves **marshes** lagoons swamps reefs etc are_ [...]"
3. The UNBIS concept extracted from the keyword via its synonym: [WETLANDS](http://metadata.un.org/thesaurus/1007000)
4. The path from the extracted concept to the subject tag associated with the SDG entity: [WETLANDS](http://metadata.un.org/thesaurus/1007000) -> [SURFACE WATERS](http://metadata.un.org/thesaurus/1006307) -> [WATER](http://metadata.un.org/thesaurus/030500)
5. The most relevant goal associated with the subject tag [WATER](http://metadata.un.org/thesaurus/030500): [06 Ensure availability and sustainable management of water and sanitation for all](http://sdg-links.org:8080/graphiql?query=%7B%0A%20%20Goal_GET_BY_ID(uris%3A%5B%22http%3A%2F%2Fdata.un.org%2Fkos%2Fsdg%2F06%22%5D)%20%7B%0A%20%20%20%20_id%0A%20%20%20%20label%0A%20%20%20%20exactMatch%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%7D%0A%20%20%20%20keywords%0A%20%20%20%20subject%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20prefLabel%20(lang%3A%22en%22)%0A%20%20%20%20%20%20%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)
6. The Wikidata resource associated with the identified SDG 6 and exposed via the JSON-LD describe API: [http://www.wikidata.org/entity/Q48741129](https://www.wikidata.org/wiki/Q48741129).

### Accessing concept extraction results

The results of the concept extraction from the submitted text documents (concept labels + URIs from UNBIS and EuroVoc + relative importance weights) can be downloaded directly from the app and possibly reused in other contexts, for instance, in order to fuel keyword search services on different document archive portals, such as [Voluntary National Reviews Database](https://sustainabledevelopment.un.org/vnrs/). 

The following [JSON file](https://github.com/UNStats/LOD4Stats/raw/master/docs/sample-extracted-concepts.json) contains sample extraction results from the document: [Conserve and sustainably use the oceans, seas and marine resources for sustainable development](http://www.transforming-tourism.org/goal-14-life-below-water.html).

