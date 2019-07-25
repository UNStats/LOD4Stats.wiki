In order to represent geographical references used in the SDG data series, we developed a bespoke [RDF vocabulary](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-geo.ttl) derived from the [M49 standard](https://unstats.un.org/unsd/methodology/m49/). Further we mapped all countries to the corresponding ids in GeoNames and Wikidata, and imported some of the relevant information. 

The following JOSN-LD object presents the geographical data about Canada:

```
{
  "@context": {
    "@vocab": "http://data.un.org/ontology/sdg#"
  },
  "@id": "http://data.un.org/kos/geo/124",
  "@type": [
    "Country",
    "http://www.w3.org/2004/02/skos/core#Concept"
  ],
  "http://www.w3.org/2004/02/skos/core#prefLabel": "Canada",
  "iso2code": "CA",
  "iso3code": "CAN",
  "m49code": "124",
  "http://www.w3.org/2004/02/skos/core#altLabel": [
    {
      "@language": "ar",
      "@value": "كندا"
    },
    {
      "@language": "en",
      "@value": "Canada"
    },
    {
      "@language": "en-ca",
      "@value": "Canada"
    },
    {
      "@language": "en-gb",
      "@value": "Canada"
    },
    {
      "@language": "es",
      "@value": "Canadá"
    },
    {
      "@language": "fr",
      "@value": "Canada"
    },
    {
      "@language": "fr",
      "@value": "Canada (le)"
    },
    {
      "@language": "ru",
      "@value": "Канада"
    },
    {
      "@language": "zh",
      "@value": "加拿大"
    },
    {
      "@language": "zh-cn",
      "@value": "加拿大"
    }
  ],
  "http://www.w3.org/2004/02/skos/core#broader": [
    {
      "@id": "http://data.un.org/kos/geo/21"
    },
    {
      "@id": "http://data.un.org/kos/geo/DevelopedCountry"
    }
  ],
  "http://www.w3.org/2004/02/skos/core#exactMatch": [
    {
      "@id": "http://www.wikidata.org/entity/Q16"
    },
    {
      "@id": "https://www.geonames.org/6251999"
    }
  ],
  "flag": {
    "@id": "http://commons.wikimedia.org/wiki/Special:FilePath/Flag%20of%20Canada%20%28Pantone%29.svg"
  },
}
```