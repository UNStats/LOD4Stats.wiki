Some of the SDG entities are mapped to external resources representing the same concepts in other vocabularies (currently [SDGIO](https://www.ebi.ac.uk/ols/ontologies/sdgio) and [Wikidata](https://www.wikidata.org/)). The designated property for representing such mappings is `skos:exactMatch`. For example, the following are the mappings for all SDG goals:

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

The mappings are part of the KOS file: [sdg-kos-goals-targets-indicators.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-kos-goals-targets-indicators.ttl). 

The presence of mappings allows for exploring/fetching additional data from external RDF graphs, following the fundamental concept of the linked open data. The following federated SPARQL query, executed over the UN-SDG SPARQL endpoint, associates each goal in the SDG KOS with the corresponding subject descriptions and images for those goals in Wikidata:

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
[Query shortcut](http://sdg-links.org:7200/sparql?name=&infer=false&sameAs=true&query=PREFIX+sdgo%3A+%3Chttp%3A%2F%2Fdata.un.org%2Fontology%2Fsdg%23%3E%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT+*+WHERE+%7B%0A%09++GRAPH+%3Chttp%3A%2F%2Fdata.un.org%2Fkos%2Fsdg%3E+%7B++%0A++++++++%3Fx+a+sdgo%3AGoal+.%0A++++++++%3Fx+skos%3AexactMatch+%3Fy+.%0A++++++++FILTER(CONTAINS(str(%3Fy)%2C+%22wikidata%22))%0A++++%7D%0A++++%0A++++SERVICE+%3Chttps%3A%2F%2Fquery.wikidata.org%2Fbigdata%2Fnamespace%2Fwdq%2Fsparql%3E+%7B%0A++++++++%3Fy+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2FP921%3E+%3FwikiSubject+.%0A++++++++%3FwikiSubject+rdfs%3Alabel+%3Flab+.%0A++++++++FILTER+(lang(%3Flab)%3D%22en%22)%0A++++++++%3Fy+%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2FP18%3E+%3Fimage+.%0A++++%7D%0A%7D%0A)

**Results**:

```
|x                            |y                                       |wikiSubject                             |lab                    |image                                                                                       |
|-----------------------------|----------------------------------------|----------------------------------------|-----------------------|--------------------------------------------------------------------------------------------|
|http://data.un.org/kos/sdg/01|http://www.wikidata.org/entity/Q50214636|http://www.wikidata.org/entity/Q10294   |poverty                |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%201.png |
|http://data.un.org/kos/sdg/01|http://www.wikidata.org/entity/Q50214636|http://www.wikidata.org/entity/Q131201  |sustainable development|http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%201.png |
|http://data.un.org/kos/sdg/02|http://www.wikidata.org/entity/Q50215926|http://www.wikidata.org/entity/Q165947  |hunger                 |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%202.png |
|http://data.un.org/kos/sdg/02|http://www.wikidata.org/entity/Q50215926|http://www.wikidata.org/entity/Q131201  |sustainable development|http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%202.png |
|http://data.un.org/kos/sdg/03|http://www.wikidata.org/entity/Q50216838|http://www.wikidata.org/entity/Q15854939|welfare                |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%203.png |
|http://data.un.org/kos/sdg/03|http://www.wikidata.org/entity/Q50216838|http://www.wikidata.org/entity/Q31207   |health care            |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%203.png |
|http://data.un.org/kos/sdg/03|http://www.wikidata.org/entity/Q50216838|http://www.wikidata.org/entity/Q131201  |sustainable development|http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%203.png |
|http://data.un.org/kos/sdg/04|http://www.wikidata.org/entity/Q53581209|http://www.wikidata.org/entity/Q131201  |sustainable development|http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%204.png |
|http://data.un.org/kos/sdg/04|http://www.wikidata.org/entity/Q53581209|http://www.wikidata.org/entity/Q8434    |education              |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%204.png |
|http://data.un.org/kos/sdg/05|http://www.wikidata.org/entity/Q53581210|http://www.wikidata.org/entity/Q113453  |gender equality        |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%205.png |
|http://data.un.org/kos/sdg/06|http://www.wikidata.org/entity/Q48741129|http://www.wikidata.org/entity/Q283     |water                  |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%206.png |
|http://data.un.org/kos/sdg/06|http://www.wikidata.org/entity/Q48741129|http://www.wikidata.org/entity/Q949149  |sanitation             |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%206.png |
|http://data.un.org/kos/sdg/07|http://www.wikidata.org/entity/Q53581213|http://www.wikidata.org/entity/Q3406659 |energy production      |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%207.png |
|http://data.un.org/kos/sdg/08|http://www.wikidata.org/entity/Q53581217|http://www.wikidata.org/entity/Q189833  |economic growth        |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%208.png |
|http://data.un.org/kos/sdg/09|http://www.wikidata.org/entity/Q53581219|http://www.wikidata.org/entity/Q8148    |industry               |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%209.png |
|http://data.un.org/kos/sdg/09|http://www.wikidata.org/entity/Q53581219|http://www.wikidata.org/entity/Q121359  |infrastructure         |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%209.png |
|http://data.un.org/kos/sdg/09|http://www.wikidata.org/entity/Q53581219|http://www.wikidata.org/entity/Q174165  |innovation             |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%209.png |
|http://data.un.org/kos/sdg/10|http://www.wikidata.org/entity/Q53581222|http://www.wikidata.org/entity/Q13416790|social equality        |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2010.png|
|http://data.un.org/kos/sdg/11|http://www.wikidata.org/entity/Q53581228|http://www.wikidata.org/entity/Q515     |city                   |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2011.png|
|http://data.un.org/kos/sdg/11|http://www.wikidata.org/entity/Q53581228|http://www.wikidata.org/entity/Q486972  |human settlement       |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2011.png|
|http://data.un.org/kos/sdg/12|http://www.wikidata.org/entity/Q53581232|http://www.wikidata.org/entity/Q192270  |consumption            |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2012.png|
|http://data.un.org/kos/sdg/12|http://www.wikidata.org/entity/Q53581232|http://www.wikidata.org/entity/Q739302  |production             |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2012.png|
|http://data.un.org/kos/sdg/13|http://www.wikidata.org/entity/Q53581236|http://www.wikidata.org/entity/Q125928  |climate change         |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2013.png|
|http://data.un.org/kos/sdg/14|http://www.wikidata.org/entity/Q53581239|http://www.wikidata.org/entity/Q37813   |ecosystem              |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2014.png|
|http://data.un.org/kos/sdg/14|http://www.wikidata.org/entity/Q53581239|http://www.wikidata.org/entity/Q3       |life                   |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2014.png|
|http://data.un.org/kos/sdg/14|http://www.wikidata.org/entity/Q53581239|http://www.wikidata.org/entity/Q47041   |biodiversity           |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2014.png|
|http://data.un.org/kos/sdg/15|http://www.wikidata.org/entity/Q53581245|http://www.wikidata.org/entity/Q37813   |ecosystem              |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2015.png|
|http://data.un.org/kos/sdg/15|http://www.wikidata.org/entity/Q53581245|http://www.wikidata.org/entity/Q47041   |biodiversity           |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2015.png|
|http://data.un.org/kos/sdg/16|http://www.wikidata.org/entity/Q53581248|http://www.wikidata.org/entity/Q178706  |institution            |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2016.png|
|http://data.un.org/kos/sdg/16|http://www.wikidata.org/entity/Q53581248|http://www.wikidata.org/entity/Q454     |peace                  |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2016.png|
|http://data.un.org/kos/sdg/16|http://www.wikidata.org/entity/Q53581248|http://www.wikidata.org/entity/Q180684  |conflict               |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2016.png|
|http://data.un.org/kos/sdg/16|http://www.wikidata.org/entity/Q53581248|http://www.wikidata.org/entity/Q5167661 |justice                |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2016.png|
|http://data.un.org/kos/sdg/17|http://www.wikidata.org/entity/Q53581254|http://www.wikidata.org/entity/Q728646  |partnership            |http://commons.wikimedia.org/wiki/Special:FilePath/Sustainable%20Development%20Goal%2017.png|

```