[Sustainable Development Links](http://34.66.148.181:3000) (SDL) is a demo web app exploiting linked data techniques and resources for connecting and discovering diverse types of SDG information resources. 

The end-to-end information extraction and discovery pipeline implemented and supported in the SDL app comprises the following steps:

1. Extracting textual content from text documents (PDF, DOC, DOCX, HTML) - uploaded from the local machine or referenced via a URL. 
2. Extracting SDG-related concepts from UNBIS & EuroVoc SKOS taxonomies from the text obtained in step 1.
3. Querying the triple store with the [[SDG Knowledge Organization System]] to find SDG entities (goals, targets, indicators, series) related directly or indirectly to the extracted concepts. 
4. Exposing the data about those entities via a JSON-LD resource description API (see: [[Query endpoints]]).

### Welcome screen 
![welcome](https://github.com/UNStats/LOD4Stats/raw/master/docs/SDL-welcome.png) 

### Document selection 
![anylaze](https://github.com/UNStats/LOD4Stats/raw/master/docs/SDL-analyze.png)

### Results
![welcome](https://github.com/UNStats/LOD4Stats/raw/master/docs/SDL-results.png)

### Underlying mechanism 

The key mechanism underpinning SDL is the one described in the section [[Content linking]]. Essentially, as the SDG entities and the uploaded text documents are described using subject tags (SKOS concepts URIs) from the same taxonomies (UNBIS & EuroVoc) it is possible to find and analyse existing paths between such resources using standard graph queries. Depending on the frequency of extracted concepts and the number of paths linking those concepts to the SDG entities, we are further able to determine the relevance of each entity to the submitted document. 

In the case of SDG entities, the subject tags are expected to be part of the existing, curated [[SDG Knowledge Organization System]]. Meanwhile, the tags over text documents are discovered by means of an automated concept extraction service. The use of well-curated SKOS taxonomies (here UNBIS & EruoVoc) as the source of the subject tags, identifiable by URIs, is invaluable in this application, as the concepts are connected in semantically coherent graph structures that can be traversed automatically with preservation of the intended meaning. 


