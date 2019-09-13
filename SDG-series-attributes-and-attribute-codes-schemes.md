TODO

```
<http://data.un.org/codes/sdg> a skos:ConceptScheme .
<http://data.un.org/codes/sdg> skos:prefLabel "UN SDG Data Series Attributes Scheme"@en .

sdgc:age a skos:Concept, rdfs:Class .
sdgc:age skos:inScheme <http://data.un.org/codes/sdg> .
sdgc:age skos:prefLabel "age"@en .
sdgc:ageCodes a skos:ConceptScheme .
sdgs:ageCodes skos:prefLabel "Coding scheme for attribute: age"@en .
<http://data.un.org/codes/sdg/age/Y15T19> skos:inScheme sdgc:ageCodes .
<http://data.un.org/codes/sdg/age/Y15T19> a skos:Concept, sdgc:age .
<http://data.un.org/codes/sdg/age/Y15T19> skos:prefLabel "15 to 19 years old"@en .
<http://data.un.org/codes/sdg/age/Y15T19> skos:notation "Y15T19" .

sdgc:sex a skos:Concept, rdfs:Class .
sdgc:sex skos:inScheme <http://data.un.org/codes/sdg> .
sdgc:sex skos:prefLabel "sex"@en .
sdgc:sexCodes a skos:ConceptScheme .
sdgs:sexCodes skos:prefLabel "Coding scheme for attribute: sex"@en .
<http://data.un.org/codes/sdg/sex/F> skos:inScheme sdgc:sexCodes .
<http://data.un.org/codes/sdg/sex/F> a skos:Concept, sdgc:sex .
<http://data.un.org/codes/sdg/sex/F> skos:prefLabel "Female"@en .
<http://data.un.org/codes/sdg/sex/F> skos:notation "F" .

sdgc:geoArea a skos:Concept, rdfs:Class  .
sdgc:geoArea skos:inScheme <http://data.un.org/codes/sdg> .
sdgc:geoArea skos:prefLabel "geographic area"@en .
sdgc:geoAreaCodes a skos:ConceptScheme .
sdgs:geoAreaCodes skos:prefLabel "Coding scheme for attribute: geographic area (UN M49 standard)"@en .
<http://data.un.org/codes/sdg/geoArea/004> skos:inScheme sdgc:geoAreaCodes .
<http://data.un.org/codes/sdg/geoArea/004> a skos:Concept, sdgc:geoArea .
<http://data.un.org/codes/sdg/geoArea/004> skos:prefLabel "Afghanistan"@en .
<http://data.un.org/codes/sdg/geoArea/004> skos:notation "004" .

sdgc:units a skos:Concept, rdfs:Class  .
sdgc:units skos:inScheme <http://data.un.org/codes/sdg> .
sdgc:units skos:prefLabel "unit of measurement"@en .
sdgc:unitsCodes a skos:ConceptScheme .
sdgc:unitsCodes skos:prefLabel "Units of measurement coding scheme"@en .
<http://data.un.org/codes/sdg/units/PER_1000_POP> skos:inScheme sdgc:unitsCodes .
<http://data.un.org/codes/sdg/units/PER_1000_POP> a skos:Concept, sdgc:units .
<http://data.un.org/codes/sdg/units/PER_1000_POP> skos:prefLabel "Per 1,000 population"@en .
<http://data.un.org/codes/sdg/units/PER_1000_POP> skos:notation "PER_1000_POP" .

sdgc:year a skos:Concept .
sdgc:year skos:inScheme <http://data.un.org/codes/sdg> .
sdgs:year skos:prefLabel "year"@en .
```

In order to represent geographical references used in the SDG data series, we developed a bespoke [RDF vocabulary](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-geo.ttl) derived from the [M49 standard](https://unstats.un.org/unsd/methodology/m49/). Further we mapped all countries to the corresponding ids in [GeoNames](https://www.geonames.org/) and [Wikidata](https://www.wikidata.org), and imported some of the relevant information. 

The following JOSN-LD object presents the geographical data about Canada:

```
{
  "@context": {
    "geoArea": "http://data.un.org/codes/sdg/geoArea/",
    "skos": "http://www.w3.org/2004/02/skos/core#"
  },
  "@id": "geoArea:004",
  "@type": [
    "skos:Concept",
    "http://data.un.org/codes/sdg/geoArea",
    "geoArea:co",
    "geoArea:dc",
    "geoArea:ldc"
  ],
  "geoArea:iso2code": "AF",
  "geoArea:iso3code": "AFG",
  "geoArea:m49code": "4",
  "skos:altLabel": [
    {
      "@language": "en",
      "@value": "Afghanistan"
    },
    {
      "@language": "fr",
      "@value": "Afghanistan (l')"
    }
  ],
  "skos:broader": [
    {
      "@id": "geoArea:dc"
    },
    {
      "@id": "geoArea:ldc"
    },
    {
      "@id": "geoArea:034"
    }
  ],
  "skos:exactMatch": [
    {
      "@id": "http://www.wikidata.org/entity/Q889"
    },
    {
      "@id": "https://www.geonames.org/1149361"
    }
  ],
  "skos:inScheme": {
    "@id": "http://data.un.org/codes/sdg/geoAreaCodes"
  },
  "skos:notation": "004",
  "skos:prefLabel": [
    {
      "@language": "es",
      "@value": "Afganistán"
    },
    {
      "@language": "en",
      "@value": "Afghanistan"
    },
    {
      "@language": "fr",
      "@value": "Afghanistan"
    },
    {
      "@language": "ru",
      "@value": "Афганистан"
    },
    {
      "@language": "ar",
      "@value": "أفغانستان"
    },
    {
      "@language": "zh",
      "@value": "阿富汗"
    }
  ]
}
```