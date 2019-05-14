# Mappings

Some of the SDG entities are mapped to external resources representing the same concepts in other vocabularies (currently [SDGIO](https://www.ebi.ac.uk/ols/ontologies/sdgio) and [Wikidata](https://www.wikidata.org/). The dedicated property for encoding the mappings is `skos:exactMatch`. For example, the following are the mappings for all SDG goals:

```
<http://data.un.org/kos/sdg/01> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000035> .
<http://data.un.org/kos/sdg/01> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q50214636> .
<http://data.un.org/kos/sdg/02> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000036> .
<http://data.un.org/kos/sdg/02> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q50215926> .
<http://data.un.org/kos/sdg/03> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000037> .
<http://data.un.org/kos/sdg/03> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q50216838> .
<http://data.un.org/kos/sdg/04> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000038> .
<http://data.un.org/kos/sdg/04> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581209> .
<http://data.un.org/kos/sdg/05> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000039> .
<http://data.un.org/kos/sdg/05> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581210> .
<http://data.un.org/kos/sdg/06> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000040> .
<http://data.un.org/kos/sdg/06> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q48741129> .
<http://data.un.org/kos/sdg/07> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000041> .
<http://data.un.org/kos/sdg/07> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581213> .
<http://data.un.org/kos/sdg/08> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000042> .
<http://data.un.org/kos/sdg/08> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581217> .
<http://data.un.org/kos/sdg/09> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000043> .
<http://data.un.org/kos/sdg/09> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581219> .
<http://data.un.org/kos/sdg/10> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000044> .
<http://data.un.org/kos/sdg/10> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581222> .
<http://data.un.org/kos/sdg/11> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000045> .
<http://data.un.org/kos/sdg/11> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581228> .
<http://data.un.org/kos/sdg/12> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000046> .
<http://data.un.org/kos/sdg/12> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581232> .
<http://data.un.org/kos/sdg/13> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000047> .
<http://data.un.org/kos/sdg/13> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581236> .
<http://data.un.org/kos/sdg/14> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000048> .
<http://data.un.org/kos/sdg/14> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581239> .
<http://data.un.org/kos/sdg/15> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000049> .
<http://data.un.org/kos/sdg/15> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581245> .
<http://data.un.org/kos/sdg/16> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000050> .
<http://data.un.org/kos/sdg/16> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581248> .
<http://data.un.org/kos/sdg/17> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://purl.unep.org/sdg/SDGIO_00000051> .
<http://data.un.org/kos/sdg/17> <http://www.w3.org/2004/02/skos/core#exactMatch> <http://www.wikidata.org/entity/Q53581254> .
```

The presence of mappings allows for exploring/fetching additional data from external RDF graphs, following the fundamental concept of the web of data. The following federated SPARQL query, executed over the UN-SDG SPARQL endpoint, associates each goal in the SDG KOS with the corresponding subject descriptions and images for those goals in Wikidata:

```
PREFIX sdgo: <http://data.un.org/ontology/sdg#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT * WHERE {
	  GRAPH <http://data.un.org/kos/sdg> {  
        ?x a sdgo:Goal .
        ?x skos:exactMatch ?y .
        FILTER(CONTAINS(str(?y), "wikidata"))
    }
    
    SERVICE <https://query.wikidata.org/bigdata/namespace/wdq/sparql> {
        ?y <http://www.wikidata.org/prop/direct/P921> ?wikiSubject .
        ?wikiSubject rdfs:label ?lab .
        FILTER (lang(?lab)="en")
        ?y <http://www.wikidata.org/prop/direct/P18> ?image .
    }
}
```
[Query shortcut](http://35.231.89.123:7200/sparql?name=&infer=false&sameAs=true&query=PREFIX+sdgo%3A+%3Chttp%3A%2F%2Fdata.un.org%2Fontology%2Fsdg%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT+*+WHERE+%7B%0A%09++GRAPH+%3Chttp%3A%2F%2Fdata.un.org%2Fkos%2Fsdg%3E+%7B++%0A++++++++%3Fx+a+sdgo%3AGoal+.%0A++++++++%3Fx+skos%3AexactMatch+%3Fy+.%0A++++++++FILTER(CONTAINS(str(%3Fy)%2C+%22wikidata%22))%0A++++%7D%0A++++%0A++++SERVICE+%3Chttps%3A%2F%2Fquery.wikidata.org%2Fbigdata%2Fnamespace%2Fwdq%2Fsparql%3E+%7B%0A++++++++%3Fy+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2FP921%3E+%3FwikiSubject+.%0A++++++++%3FwikiSubject+rdfs%3Alabel+%3Flab+.%0A++++++++FILTER+(lang(%3Flab)%3D%22en%22)%0A++++++++%3Fy+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2FP18%3E+%3Fimage+.%0A++++%7D%0A%7D%0A)