[Sustainable Development Links](http://34.66.148.181:3000) (SDL) is a simple web app demonstrating the value of linked data in connecting and discovering diverse types of SDG information resources. 

The end-to-end information extraction and discovery pipeline implemented and supported in the SDL comprises the following steps:

1. Extracting textual content from text documents (PDF, DOC, DOCX, HTML) - uploaded or via a URL. 
2. Extracting SDG-related concepts from UNBIS & EuroVoc SKOS taxonomies from extracted text.
3. Querying the live instance of the [[SDG Knowledge Organization System]] to find SDG entities (goals, targets, indicators, series) related directly of indirectly to the extracted concepts. 
4. Exposing the data about those entities via a JSON-LD api, built on top of the [[GraphQL endpoint]].

### Welcome screen 
![welcome](https://github.com/UNStats/LOD4Stats/raw/master/docs/SDL-welcome.png) 

### Document selection 
![anylaze](https://github.com/UNStats/LOD4Stats/raw/master/docs/SDL-analyze.png)

### Results
![welcome](https://github.com/UNStats/LOD4Stats/raw/master/docs/SDL-results.png)

