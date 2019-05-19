As mentioned in section [[Tagging information resources]], SDG entities are associated with tags (or keywords) that capture the key subjects that this entity is about, e.g., _hunger_, _poverty_, _pollution_, etc. Currently, these tags are encoded as strings (originating from the UN-BIS taxonomy), and associated only with SDG series. In order to 



### Inference

To ease curation of such annotations, **automated inference** can be used in order to propagate relevant tags from more generic to more specific content (e.g., from goals, to targets, to indicators, to series). Similarly, textual keywords can be inferred from the labels of annotation concepts. These basic inference patterns are depicted in the following figure:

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
