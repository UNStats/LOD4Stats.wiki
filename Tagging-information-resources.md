Different types of digital information resources (e.g., datasets, documents, SDG entities) can be described (annotated/tagged) with concepts of relevant shared taxonomies, such as:

* [UNBIS Thesaurus](http://metadata.un.org)
* [EuroVoc](https://publications.europa.eu/en/web/eu-vocabularies/th-dataset/-/resource/dataset/eurovoc)
* [GEMET](https://www.eionet.europa.eu/gemet/en/themes/)
* [AGROVOC](http://aims.fao.org/vest-registry/vocabularies/agrovoc)
* and others

Such annotations facilitate content cataloging, semantic search, and content linking (see: [[Content linking]]). 

The following example demonstrates a sample of UNBIS and EuroVoc annotations over the SDG target 01.01:

```
{
    "@context": {
        "subject": "http://purl.org/dc/terms/subject",
        "prefLabel": "http://www.w3.org/2004/02/skos/core#prefLabel"
    },
    "@id": "http://data.un.org/kos/sdg/01.01",
    "@type": [
        "http://data.un.org/ontology/sdg#Target",
        "http://www.w3.org/2004/02/skos/core#Concept"
    ],
    "prefLabel": "01.01 By 2030, eradicate extreme poverty for all people everywhere, currently measured as people living on less than $1.25 a day",
    "subject": [
        {
            "@id": "http://metadata.un.org/thesaurus#1005064",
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
            "@id": "http://metadata.un.org/thesaurus#1000544",
            "prefLabel": "BASIC NEEDS"
        },
        {
            "@id": "http://eurovoc.europa.eu/6781",
            "prefLabel": "basic needs"
        },
        {
            "@id": "http://metadata.un.org/thesaurus#1006166",
            "prefLabel": "STANDARD OF LIVING"
        }
    ]
}
```

To ease curation of annotations, **automated inference** can be used in order to propagate relevant tags from more generic to more specific content (e.g., from goals, to targets, to indicators, to series). Similarly, textual keywords can be inferred from the labels of annotation concepts. These basic inference patterns are depicted in the following figure:

![Tagging information resources.](https://github.com/UNStats/LOD4Stats/raw/master/docs/keyword-inference.png)

In the following example, all `subject` values of the indicator `01.03.01` are **inferred** to be at the same time subjects of all the series associated with that indicator. This is justified as the indicator is semantically subsumed by its subsidiary series. The series can, however, be associated with more specific subject annotations that are not propagated in the opposite direction, to the indicator. Analogically, all `keywords` values are inferred from the `prefLabel` values of each associated subject.

```
{
    "@context": {
        "hasSeries": "http://data.un.org/ontology/sdg#hasSeries",
        "keywords": "http://schema.org/keywords",
        "subject": "http://purl.org/dc/terms/subject",
        "prefLabel": "http://www.w3.org/2004/02/skos/core#prefLabel"
    },
    "@id": "http://data.un.org/kos/sdg/C010301",
    "prefLabel": "01.03.01 Proportion of population covered by social protection floors/systems, by sex, distinguishing children, unemployed persons, older persons, persons with disabilities, pregnant women, newborns, work-injury victims and the poor and the vulnerable",
    "subject": [
        {
            "@id": "http://metadata.un.org/thesaurus#1005064",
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
            "@id": "http://metadata.un.org/thesaurus#1000544",
            "prefLabel": "BASIC NEEDS"
        },
        {
            "@id": "http://eurovoc.europa.eu/6781",
            "prefLabel": "basic needs"
        },
        {
            "@id": "http://metadata.un.org/thesaurus#1005995",
            "prefLabel": "SOCIAL WELFARE"
        },
        {
            "@id": "http://metadata.un.org/thesaurus#1006166",
            "prefLabel": "STANDARD OF LIVING"
        }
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
    "hasSeries": [
        {
            "@id": "http://data.un.org/kos/sdg/SI_COV_WKINJRY",
            "prefLabel": "Proportion of employed population covered in the event of work injury (%)",
            "subject": [
                {
                    "@id": "http://metadata.un.org/thesaurus#1003238",
                    "prefLabel": "INSURANCE"
                },
                {
                    "@id": "http://eurovoc.europa.eu/4039",
                    "prefLabel": "occupational safety"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#050800",
                    "prefLabel": "INSURANCE"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1005995",
                    "prefLabel": "SOCIAL WELFARE"
                },
                {
                    "@id": "http://eurovoc.europa.eu/3151",
                    "prefLabel": "insurance"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1005064",
                    "prefLabel": "POVERTY"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1004552",
                    "prefLabel": "OCCUPATIONAL ACCIDENTS"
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
                    "@id": "http://metadata.un.org/thesaurus#1004561",
                    "prefLabel": "OCCUPATIONAL SAFETY"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1000544",
                    "prefLabel": "BASIC NEEDS"
                },
                {
                    "@id": "http://eurovoc.europa.eu/6781",
                    "prefLabel": "basic needs"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1006166",
                    "prefLabel": "STANDARD OF LIVING"
                }
            ],
            "keywords": [
                "OCCUPATIONAL SAFETY",
                "standard of living",
                "basic needs",
                "INSURANCE",
                "STANDARD OF LIVING",
                "occupational safety",
                "SOCIAL WELFARE",
                "OCCUPATIONAL ACCIDENTS",
                "POVERTY",
                "BASIC NEEDS",
                "insurance",
                "poverty"
            ]
        },
        {
            "@id": "http://data.un.org/kos/sdg/SI_COV_PENSN",
            "prefLabel": "Proportion of population above statutory pensionable age receiving a pension, by sex (%)",
            "subject": [
                {
                    "@id": "http://metadata.un.org/thesaurus#1005064",
                    "prefLabel": "POVERTY"
                },
                {
                    "@id": "http://eurovoc.europa.eu/2062",
                    "prefLabel": "standard of living"
                },
                {
                    "@id": "http://eurovoc.europa.eu/2281",
                    "prefLabel": "poverty"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1000544",
                    "prefLabel": "BASIC NEEDS"
                },
                {
                    "@id": "http://eurovoc.europa.eu/6781",
                    "prefLabel": "basic needs"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1000115",
                    "prefLabel": "AGEING PERSONS"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1005995",
                    "prefLabel": "SOCIAL WELFARE"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1004610",
                    "prefLabel": "OLD AGE BENEFITS"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1006166",
                    "prefLabel": "STANDARD OF LIVING"
                }
            ],
            "keywords": [
                "standard of living",
                "basic needs",
                "AGEING PERSONS",
                "STANDARD OF LIVING",
                "SOCIAL WELFARE",
                "OLD AGE BENEFITS",
                "POVERTY",
                "BASIC NEEDS",
                "poverty"
            ]
        },
        {
            "@id": "http://data.un.org/kos/sdg/SI_COV_UEMP",
            "prefLabel": "Proportion of unemployed persons receiving unemployment cash benefit, by sex (%)",
            "subject": [
                {
                    "@id": "http://metadata.un.org/thesaurus#1003238",
                    "prefLabel": "INSURANCE"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#050800",
                    "prefLabel": "INSURANCE"
                },
                {
                    "@id": "http://eurovoc.europa.eu/3151",
                    "prefLabel": "insurance"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1005995",
                    "prefLabel": "SOCIAL WELFARE"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1005064",
                    "prefLabel": "POVERTY"
                },
                {
                    "@id": "http://eurovoc.europa.eu/3332",
                    "prefLabel": "unemployment insurance"
                },
                {
                    "@id": "http://eurovoc.europa.eu/5974",
                    "prefLabel": "unemployment"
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
                    "@id": "http://metadata.un.org/thesaurus#1000544",
                    "prefLabel": "BASIC NEEDS"
                },
                {
                    "@id": "http://eurovoc.europa.eu/6781",
                    "prefLabel": "basic needs"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1006773",
                    "prefLabel": "UNEMPLOYMENT"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1006166",
                    "prefLabel": "STANDARD OF LIVING"
                },
                {
                    "@id": "http://metadata.un.org/thesaurus#1006774",
                    "prefLabel": "UNEMPLOYMENT INSURANCE"
                }
            ],
            "keywords": [
                "INSURANCE",
                "STANDARD OF LIVING",
                "UNEMPLOYMENT INSURANCE",
                "POVERTY",
                "poverty",
                "standard of living",
                "basic needs",
                "SOCIAL WELFARE",
                "unemployment",
                "UNEMPLOYMENT",
                "BASIC NEEDS",
                "unemployment insurance",
                "insurance"
            ]
        }
    ]
}
```

(try: [GraphQL query](http://35.231.89.123:8080/graphiql?query=%7B%0A%20%20Indicator_GET_BY_ID(uris%3A%5B%22http%3A%2F%2Fdata.un.org%2Fkos%2Fsdg%2FC010301%22%5D)%20%7B%0A%20%20%20%20_id%20%0A%20%20%20%20label%0A%20%20%20%20subject%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20prefLabel(lang%3A%22en%22)%0A%20%20%20%20%7D%0A%20%20%20%20keywords(lang%3A%22en%22)%0A%20%20%20%20hasSeries%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20label%0A%20%20%20%20%20%20subject%20%7B%0A%20%20%20%20%20%20%20%20_id%0A%20%20%20%20%20%20%20%20prefLabel(lang%3A%22en%22)%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20keywords(lang%3A%22en%22)%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A))


In a number of cases, (semi-)automated concept extraction and text annotation tools can be usefully involved to simplify discovery of relevant concepts to annotate the content. One such simplistic service is exposed at the URL http://35.231.89.123:5000 add extracts UNBIS and EuroVoc concepts from snippets of text, e.g.:

```
curl -X POST \
  http://35.231.89.123:5000 \
  -H 'Content-Type: application/json' \
  -H 'Postman-Token: 4d1ebbfa-49ce-4e5e-a86c-4484e2741138' \
  -H 'cache-control: no-cache' \
  -d '[
	{
		"text":"This chapter introduces newly developed concepts about sustainable hazardous waste management and treatment and describes the key elements of sustainable hazardous waste management in the context of current broader issues (e.g., renewable energy and climate change). It also discusses fundamentals and basic components of sustainable hazardous waste and presents technical options for sustainable hazardous waste treatment and remediation. Microorganisms play an important role in wastewater treatment because of their immense potential for immobilization and bio-accumulative properties. Next, the chapter explains disposal of hazardous waste and reviews adjustments to meet global challenges. The choice of disposal should be based on evaluation of economics and potential pollution risks. Finally, the chapter identifies future trends and challenges for sustainable hazardous waste management/treatment, providing research recommendations to help achieve the broader goals of sustainability.",
		"@id": "/url/document"
		
	}
]'
```


```
{
    "text": "This chapter introduces newly developed concepts about sustainable hazardous waste management and treatment and describes the key elements of sustainable hazardous waste management in the context of current broader issues (e.g., renewable energy and climate change). It also discusses fundamentals and basic components of sustainable hazardous waste and presents technical options for sustainable hazardous waste treatment and remediation. Microorganisms play an important role in wastewater treatment because of their immense potential for immobilization and bio-accumulative properties. Next, the chapter explains disposal of hazardous waste and reviews adjustments to meet global challenges. The choice of disposal should be based on evaluation of economics and potential pollution risks. Finally, the chapter identifies future trends and challenges for sustainable hazardous waste management/treatment, providing research recommendations to help achieve the broader goals of sustainability.",
    "@id": "/url/document",
    "matches": [
        {
            "url": "http://eurovoc.europa.eu/6103",
            "label": "hazardous waste",
            "start": 8,
            "end": 10
        },
        {
            "url": "http://metadata.un.org/thesaurus#1006571",
            "label": "hazardous waste management",
            "start": 8,
            "end": 11
        },
        {
            "url": "http://eurovoc.europa.eu/1158",
            "label": "waste management",
            "start": 9,
            "end": 11
        },
        {
            "url": "http://eurovoc.europa.eu/6103",
            "label": "hazardous waste",
            "start": 20,
            "end": 22
        },
        {
            "url": "http://eurovoc.europa.eu/1158",
            "label": "waste management",
            "start": 21,
            "end": 23
        },
        {
            "url": "http://eurovoc.europa.eu/754",
            "label": "renewable energy",
            "start": 32,
            "end": 34
        },
        {
            "url": "http://metadata.un.org/thesaurus#1002035",
            "label": "energy",
            "start": 33,
            "end": 34
        },
        {
            "url": "http://metadata.un.org/thesaurus#1001030",
            "label": "climate change",
            "start": 35,
            "end": 37
        },
        {
            "url": "http://eurovoc.europa.eu/5482",
            "label": "climate change",
            "start": 35,
            "end": 37
        },
        {
            "url": "http://metadata.un.org/thesaurus#1006935",
            "label": "waste treatment",
            "start": 55,
            "end": 57
        },
        {
            "url": "http://eurovoc.europa.eu/1158",
            "label": "waste treatment",
            "start": 55,
            "end": 57
        },
        {
            "url": "http://eurovoc.europa.eu/5740",
            "label": "microorganism",
            "start": 59,
            "end": 60
        },
        {
            "url": "http://eurovoc.europa.eu/612",
            "label": "wastewater",
            "start": 65,
            "end": 66
        },
        {
            "url": "http://metadata.un.org/thesaurus#1005837",
            "label": "wastewater",
            "start": 65,
            "end": 66
        },
        {
            "url": "http://metadata.un.org/thesaurus#1001880",
            "label": "economics",
            "start": 103,
            "end": 104
        },
        {
            "url": "http://eurovoc.europa.eu/3933",
            "label": "economics",
            "start": 103,
            "end": 104
        },
        {
            "url": "http://metadata.un.org/thesaurus#030400",
            "label": "pollution",
            "start": 106,
            "end": 107
        },
        {
            "url": "http://metadata.un.org/thesaurus#1005003",
            "label": "pollution",
            "start": 106,
            "end": 107
        },
        {
            "url": "http://eurovoc.europa.eu/2524",
            "label": "pollution",
            "start": 106,
            "end": 107
        },
        {
            "url": "http://metadata.un.org/thesaurus#1005576",
            "label": "risk",
            "start": 107,
            "end": 108
        },
        {
            "url": "http://eurovoc.europa.eu/3728",
            "label": "risk",
            "start": 107,
            "end": 108
        },
        {
            "url": "http://eurovoc.europa.eu/8458",
            "label": "challenge",
            "start": 115,
            "end": 116
        },
        {
            "url": "http://metadata.un.org/thesaurus#1005498",
            "label": "research",
            "start": 123,
            "end": 124
        },
        {
            "url": "http://eurovoc.europa.eu/2914",
            "label": "research",
            "start": 123,
            "end": 124
        },
        {
            "url": "http://metadata.un.org/thesaurus#180703",
            "label": "recommendations",
            "start": 124,
            "end": 125
        },
        {
            "url": "http://metadata.un.org/thesaurus#1005390",
            "label": "recommendations",
            "start": 124,
            "end": 125
        },
        {
            "url": "http://eurovoc.europa.eu/2926",
            "label": "recommendation",
            "start": 124,
            "end": 125
        },
        ...
    ]
}
```

