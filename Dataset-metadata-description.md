The basic _metadata of each dataset (series)_ should be described using either (or both) of the vocabularies:

* [Data Catalog Vocabulary](https://www.w3.org/TR/vocab-dcat/) (DCAT)
* [schema.org](http://schema.org)

Such metadata descriptions serve to provide an essential linkage between the abstract SDG entities, as represented in the SDG KOS, and the actual data relevant to their monitoring. This metadata can be then served via:

* [JSON-LD](https://json-ld.org/spec/latest/json-ld/)-enabled APIs for applications;
* as structured data markup in the code of static HTML websites about those datasets, to facilitate indexing datasets by [Google Dataset Search](https://toolbox.google.com/datasetsearch) engine. 

## Schema.org example

An example description of a dataset in [schema.org](http://schema.org) as a [JSON-LD](https://json-ld.org/spec/latest/json-ld/) object is presented below. It follows the [guidelines](https://developers.google.com/search/docs/data-types/dataset) by Google Dataset Search. 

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

Note, that as JSON-LD can be seen as merely a different serialization of the RDF data model, descriptions as above can be naturally connected to the rest of the [[SDG knowledge organization system]] by shared identifiers of data series (e.g.: `http://data.un.org/kos/sdg/SG_HAZ_CMRMNTRL`) and additional mappings from the SDG ontology to the schema.org vocabulary that have been introduced. 

The currently available set of dataset metadata descriptions is included in the file: 
[sdg-dataset-metadata.jsonld](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-dataset-metadata.jsonld) (or in TTL [sdg-dataset-metadata.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-dataset-metadata.ttl)). Note that the version of series described in that way is older than the one used in SDG KOS. 

This object has been generated directly from the RDF graph using the following live 
[GraphQL query](http://sdg-links.org:8080/graphiql?query=%7B%0A%20%20Dataset_GET(limit%3A%2010)%20%7B%0A%20%20%20%20_id%0A%20%20%20%20_type%0A%20%20%20%20name%0A%20%20%20%20description%0A%20%20%20%20identifier%0A%20%20%20%20url%0A%20%20%20%20sameAs%0A%20%20%20%20keywords(lang%3A%20%22en%22)%0A%20%20%20%20creator%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20_type%0A%20%20%20%20%20%20url%0A%20%20%20%20%20%20name%0A%20%20%20%20%20%20contactPoint%20%7B%0A%20%20%20%20%20%20%20%20_type%0A%20%20%20%20%20%20%20%20contactType%0A%20%20%20%20%20%20%20%20telephone%0A%20%20%20%20%20%20%20%20email%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%20%20includedInDataCatalog%20%7B%0A%20%20%20%20%20%20_type%0A%20%20%20%20%20%20name%0A%20%20%20%20%20%20url%0A%20%20%20%20%7D%0A%20%20%20%20distribution%20%7B%0A%20%20%20%20%20%20_type%0A%20%20%20%20%20%20encodingFormat%0A%20%20%20%20%20%20contentUrl%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A) (see section: [[Query endpoints]]).


## DCAT example

An analogical description can be achieved using the [DCAT vocabulary](https://www.w3.org/TR/vocab-dcat/), which is an alternative vocabulary claimed to be supported by the Google Dataset Search service for for facilitating discovery of datasets online. Below is the corresponding description of the series `http://data.un.org/kos/sdg/SG_HAZ_CMRMNTRL`:

```
{
  "@context": {
    "@vocab": "http://www.w3.org/ns/dcat#",
    "foaf": "http://xmlns.com/foaf/0.1/",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "vcard": "http://www.w3.org/2006/vcard/ns#",
    "dct":  "http://purl.org/dc/terms/",
    "locn":  "http://www.w3.org/ns/locn#",
    "geo":  "http://www.opengis.net/ont/geosparql#"
  },
  "@id":"http://data.un.org/kos/sdg/SG_HAZ_CMRMNTRL",
  "@type":"Dataset",
  "title":"Series SG_HAZ_CMRMNTRL: Compliance with the Montreal Protocol on hazardous waste and other chemicals.",
  "description":"Series SG_HAZ_CMRMNTRL (Indicator 12.4.1): Compliance with the Montreal Protocol on hazardous waste and other chemicals.",
  "identifier": "SG_HAZ_CMRMNTRL",
  "keyword":[
     "INDUSTRY > WASTE DISPOSAL > HAZARDOUS WASTE",
     "POLITICAL AND LEGAL QUESTIONS > INTERNATIONAL LAW > INTERNATIONAL INSTRUMENTS"
  ],
  "landingPage":"http://www.sdg.org/datasets/aa7580f18abc4ba39980a815a936040b_0",
  "publisher":{
     "@type":"foaf:Organization",
     "rdfs:label":"United Nations Statistics Division Statistical Services Branch"
  },
  "contactPoint":{
     "@type":"vcard:Contact",
     "vcard:tel":"+1 (212) 963 9851",
     "vcard:email":"statistics@un.org"
  },
  "includedInDataCatalog":{
     "@type":"DataCatalog",
     "name":"unstats-undesa.opendata.arcgis.com"
  },
  "distribution":[
     {
        "@type":"Distribution",
        "format":"CSV",
        "downloadUrl":"https://opendata.arcgis.com/datasets/aa7580f18abc4ba39980a815a936040b_0.csv"
     },
     {
      "@type":"Distribution",
      "format":"GDB",
      "downloadUrl":"https://opendata.arcgis.com/datasets/aa7580f18abc4ba39980a815a936040b_0.gdb"
   }
  ],
  "temporal":"2018-04-01/2018-06-30",
  "spatial":{
     "@type":"dct:Location",
     "locn:geometry": {
        "@type":"geo:wktLiteral",
        "@value": "ENVELOPE (-180.0 -85.06 180.0 85.06)"
     }
  }
}
```

**Note**: since schema.org initiative has much more commercial backing at the moment and growing adoption momentum, we strongly recommend following the schema.org representation in the future.

## CSV for the Web 

Apart from describing the provenance- and subject-related metadata of datasets, covered above, W3C recommends also using additional vocabularies for describing the actual data structures and schemas of the datasets published online, in order to facilitate their automated processing. One such recommendation, [CSV for the Web](https://www.w3.org/TR/tabular-data-primer/), supports descriptions of columns in CSV files on different levels of granularity. As an example, the following JSON-LD file, which should accompany the publication of the CSV dataset https://opendata.arcgis.com/datasets/328c14863e3147c0a57ffcdc1e2e47a0_0.csv, provides basic, machine-accessible list of titles of all the columns included in the CSV file:

```
{
    "@context": "http://www.w3.org/ns/csvw",
    "url": "https://opendata.arcgis.com/datasets/328c14863e3147c0a57ffcdc1e2e47a0_0.csv",
    "tableSchema": {
        "columns": [
            {
                "titles": "series_release"
            },
            {
                "titles": "series_code"
            },
            {
                "titles": "series_description"
            },
            {
                "titles": "geoAreaCode"
            },
            {
                "titles": "X"
            },
            {
                "titles": "Y"
            },
            {
                "titles": "ISO3CD"
            },
            {
                "titles": "geoAreaName"
            },
            {
                "titles": "sliceId"
            },
            {
                "titles": "Age"
            },
            {
                "titles": "Units"
            },
            {
                "titles": "Age_description"
            },
            {
                "titles": "Units_description"
            },
            {
                "titles": "F2004"
            },
            {
                "titles": "F2005"
            },
            {
                "titles": "F2006"
            },
            {
                "titles": "F2007"
            },
            {
                "titles": "F2008"
            },
            {
                "titles": "F2009"
            },
            {
                "titles": "F2010"
            },
            {
                "titles": "F2011"
            },
            {
                "titles": "F2012"
            },
            {
                "titles": "F2013"
            },
            {
                "titles": "F2014"
            },
            {
                "titles": "F2015"
            },
            {
                "titles": "F2016"
            },
            {
                "titles": "last_5_years_mean"
            },
            {
                "titles": "latest_year"
            },
            {
                "titles": "latest_value"
            },
            {
                "titles": "latest_source"
            },
            {
                "titles": "latest_nature"
            },
            {
                "titles": "FID"
            }
        ]
    }
}
```

# HTML embedded dataset metadata descriptions

The [[dataset metadata description]]s, expressed as JSON-LD objects in terms of [`schema.org`](http://schema.org) or [DCAT](https://www.w3.org/TR/vocab-dcat/) vocabularies, can be embedded in the HTML websites about the corresponding SDG series in order to be crawled and index by [Google Dataset Search](https://toolbox.google.com/datasetsearch) service. 

Such HTML pages are currently published at: [`http://klarman.me/un-sdgs-pages/`](http://klarman.me/un-sdgs-pages/). The script for generating them from the [source JSON file](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/dataset-metadata-descriptions.json), along with the pages themselves is available on the [`gh-pages`](https://github.com/UNStats/LOD4Stats/tree/gh-pages) branch of this repository ([*](https://github.com/UNStats/LOD4Stats/wiki/HTML-embedded-structured-data#-footnote)).  On inspecting the source HTML code of any those pages (e.g., in Chrome you can right-click and choose `View page source`) you can find the section containing the corresponding JSON-LD object within the `<script type="application/ld+json"> ... </script>` tags. For instance, for [`http://klarman.me/un-sdgs-pages/series_html/SI_COV_VULN.html`](http://klarman.me/un-sdgs-pages/series_html/SI_COV_VULN.html) you will find the following section in the HTML code:

```
  <script type="application/ld+json">
{
    "@id": "http://data.un.org/kos/sdg/SI_COV_VULN",
    "@type": "Dataset",
    "name": "Proportion of vulnerable population receiving social assistance cash benefit (%)",
    "description": "(Indicator: 1.3.1; Series: SI_COV_VULN) Proportion of vulnerable population receiving social assistance cash benefit (%)",
    "identifier": "SI_COV_VULN",
    "url": "http://www.sdg.org/datasets/indicator-1-3-1-proportion-of-vulnerable-population-receiving-social-assistance-cash-benefit-percent",
    "sameAs": [
        "http://www.sdg.org/datasets/5fc1939dcfa54d678a2c7bb654f558df",
        "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df"
    ],
    "keywords": [
        "standard of living",
        "basic needs",
        "STANDARD OF LIVING",
        "SOCIAL WELFARE",
        "POVERTY",
        "BASIC NEEDS",
        "poverty"
    ],
    "creator": {
        "@id": "http://data.un.org/kos/sdg/unsd",
        "@type": "Organization",
        "url": "https://unstats.un.org",
        "name": "United Nations Statistics Division Statistical Services Branch",
        "contactPoint": {
            "@type": "ContactPoint",
            "contactType": "customer service",
            "telephone": "+1 (212) 963 9851",
            "email": "statistics@un.org"
        }
    },
    "includedInDataCatalog": {
        "@type": "DataCatalog",
        "name": "Open SDG Data Hub",
        "url": "http://www.sdg.org/#catalog"
    },
    "distribution": [
        {
            "@type": "DataDownload",
            "encodingFormat": "KML",
            "contentUrl": "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df_0.kml"
        },
        {
            "@type": "DataDownload",
            "encodingFormat": "CSV",
            "contentUrl": "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df_0.csv"
        },
        {
            "@type": "DataDownload",
            "encodingFormat": "GDB",
            "contentUrl": "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df_0.gdb"
        }
    ],
    "@context": "http://schema.org/"
}
  </script>
```

Furthermore, you can verify that the structured data is accessible to Google indexing mechanism, by using Googles [Structured data testing tool](https://search.google.com/structured-data/testing-tool/u/0/#url=http%3A%2F%2Fklarman.me%2Fun-sdgs-pages%2Fseries_html%2FSI_COV_VULN.html).

### (*) Footnote 
Note that from there, the websites can be automatically published over GitHub by selecting `gh-pages branch` as the source of GitHub pages in the settings of this repository (see [GitHub help](https://help.github.com/en/articles/configuring-a-publishing-source-for-github-pages)).
