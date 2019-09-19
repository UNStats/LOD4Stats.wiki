Different types of digital information resources (e.g., datasets, documents, SDG entities) can be described (annotated/tagged) with concepts of relevant shared taxonomies, such as:

* [UNBIS Thesaurus](http://metadata.un.org)
* [EuroVoc](https://publications.europa.eu/en/web/eu-vocabularies/th-dataset/-/resource/dataset/eurovoc)
* [GEMET](https://www.eionet.europa.eu/gemet/en/themes/)
* [AGROVOC](http://aims.fao.org/vest-registry/vocabularies/agrovoc)
* and others

Such annotations facilitate content cataloging, semantic search, and content linking (see: [[Content linking]]). 

The following example demonstrates a sample of UNBIS and EuroVoc annotations over the SDG target 1.1:

```
{
    "@context": {
        "subject": "http://purl.org/dc/terms/subject",
        "prefLabel": "http://www.w3.org/2004/02/skos/core#prefLabel"
    },
    "@id": "http://data.un.org/kos/sdg/1.1",
    "@type": [
        "http://data.un.org/ontology/sdg#Target",
        "http://www.w3.org/2004/02/skos/core#Concept"
    ],
    "prefLabel": "By 2030, eradicate extreme poverty for all people everywhere, currently measured as people living on less than $1.25 a day",
    "subject": [
        {
            "@id": "http://metadata.un.org/thesaurus/1005064",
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
            "@id": "http://metadata.un.org/thesaurus/1000544",
            "prefLabel": "BASIC NEEDS"
        },
        {
            "@id": "http://eurovoc.europa.eu/6781",
            "prefLabel": "basic needs"
        },
        {
            "@id": "http://metadata.un.org/thesaurus/1006166",
            "prefLabel": "STANDARD OF LIVING"
        }
    ]
}
```

All such annotations are included in [sdg-kos-subject-mappings.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-kos-subject-mappings.ttl).