The metadata of each _dataset_ associated with an SDG indicator should be described using either (or both) of the vocabularies:

* [Data Catalog Vocabulary](https://www.w3.org/TR/vocab-dcat/)
* [schema.org](http://schema.org)

Such metadata descriptions serve to provide an essential linkage between the abstract SDG entities, as represented in the SDG KOS, and the actual data relevant to their monitoring. This metadata can be then served via:

* [JSON-LD](https://json-ld.org/spec/latest/json-ld/)-enabled APIs for applications;
* as structured data markup in the code of static HTML websites about those datasets, to facilitate indexing datasets by [Google Dataset Search](https://toolbox.google.com/datasetsearch) engine. 

An example description of a dataset in [schema.org](http://schema.org) as a [JSON-LD](https://json-ld.org/spec/latest/json-ld/) object is presented below. It follows the [guidelines](https://developers.google.com/search/docs/data-types/dataset) by Google Dataset Search. 


(_cf._ [dataset-description.json](https://github.com/UNStats/LOD4Stats/blob/master/docs/dataset-description.json))
```
{
  "@context":"https://schema.org/",
  "@id":"http://data.un.org/kos/sdg/SG_HAZ_CMRMNTRL",
  "@type":"Dataset",
  "name":"Series SG_HAZ_CMRMNTRL: Compliance with the Montreal Protocol on hazardous waste and other chemicals.",
  "description":"Series SG_HAZ_CMRMNTRL (Indicator 12.4.1): Compliance with the Montreal Protocol on hazardous waste and other chemicals.",
  "identifier": "SG_HAZ_CMRMNTRL",
  "version": "2018.Q2.G.01",
  "url":"http://data.un.org/kos/sdg/SG_HAZ_CMRMNTRL",
  "sameAs":"http://www.sdg.org/datasets/aa7580f18abc4ba39980a815a936040b_0",
  "keywords":[
     "INDUSTRY > WASTE DISPOSAL > HAZARDOUS WASTE",
     "POLITICAL AND LEGAL QUESTIONS > INTERNATIONAL LAW > INTERNATIONAL INSTRUMENTS"
  ],
  "creator":{
     "@type":"Organization",
     "url": "https://unstats.un.org",
     "name":"United Nations Statistics Division Statistical Services Branch",
     "contactPoint":{
        "@type":"ContactPoint",
        "contactType": "customer service",
        "telephone":"+1 (212) 963 9851",
        "email":"statistics@un.org"
     }
  },
  "includedInDataCatalog":{
     "@type":"DataCatalog",
     "name":"unstats-undesa.opendata.arcgis.com"
  },
  "distribution":[
     {
        "@type":"DataDownload",
        "encodingFormat":"CSV",
        "contentUrl":"https://opendata.arcgis.com/datasets/aa7580f18abc4ba39980a815a936040b_0.csv"
     },
     {
      "@type":"DataDownload",
      "encodingFormat":"GDB",
      "contentUrl":"https://opendata.arcgis.com/datasets/aa7580f18abc4ba39980a815a936040b_0.gdb"
   }
  ],
  "temporalCoverage":"2018-04-01/2018-06-30",
  "spatialCoverage":{
     "@type":"Place",
     "geo":{
        "@type":"GeoShape",
        "box":"-180.0 -85.06 180.0 85.06"
     }
  }
}
```

[GraphQL query](http://35.231.89.123:8080/graphiql?query=%7B%0A%20%20Dataset_GET(limit%3A%2010)%20%7B%0A%20%20%20%20_id%0A%20%20%20%20_type%0A%20%20%20%20name%0A%20%20%20%20description%0A%20%20%20%20identifier%0A%20%20%20%20url%0A%20%20%20%20sameAs%0A%20%20%20%20keywords(lang%3A%20"en")%0A%20%20%20%20creator%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20_type%0A%20%20%20%20%20%20url%0A%20%20%20%20%20%20name%0A%20%20%20%20%20%20contactPoint%20%7B%0A%20%20%20%20%20%20%20%20_type%0A%20%20%20%20%20%20%20%20contactType%0A%20%20%20%20%20%20%20%20telephone%0A%20%20%20%20%20%20%20%20email%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%20%20includedInDataCatalog%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20_type%0A%20%20%20%20%20%20name%0A%20%20%20%20%20%20url%0A%20%20%20%20%7D%0A%20%20%20%20distribution%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20_type%0A%20%20%20%20%20%20encodingFormat%0A%20%20%20%20%20%20contentUrl%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)