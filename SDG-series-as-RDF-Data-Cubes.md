In this section we describe the proposed representation of SDG statistical data (series) in the [RDF Data Cube Vocabulary](https://www.w3.org/TR/vocab-data-cube/) - currently, the most popular RDF vocabulary, and a W3C recommendation for representing statistical data. The RDF Data Cube representation is compatible with the [SDMX data model](https://sdmx.org/).

As an example we will use the following slice from the series [SP_DYN_ADKL](https://unstats-undesa.opendata.arcgis.com/datasets/b647b06cc7974a738d26dc75c9b76f23_0).

```
{
    "Age": "15-19",
    "Age_description": "15 to 19 years old",
    "F2000": "193.77567",
    "F2003": "151.83424",
    "F2005": "117.44485",
    "F2006": "126.22665",
    "F2007": "103",
    "F2008": "90",
    "F2009": "80",
    "F2011": "125.681",
    "F2013": "87",
    "FID": "1",
    "ISO3CD": "AFG",
    "Sex": "FEMALE",
    "Sex_description": "Female",
    "Units": "PER_1000_POP",
    "Units_description": "Per 1,000 population",
    "X": "66.02688198",
    "Y": "33.83160199",
    "geoAreaCode": "4",
    "geoAreaName": "Afghanistan",
    "latest_nature": "C",
    "latest_source": "Afghanistan 2015 Demographic and Health Survey",
    "latest_value": "87",
    "latest_year": "2013",
    "series_code": "SP_DYN_ADKL",
    "series_description": "Adolescent birth rate (per 1,000 women aged 15-19 years)",
    "series_release": "2018.Q2.G.01",
    "sliceId": "1"
}
```

The corresponding representation in RDF Data Cube vocabulary is captured via the following set of RDF triples:
```
PREFIX qb: <http://purl.org/linked-data/cube#>
PREFIX sdmx-attribute: <http://purl.org/linked-data/sdmx/2009/attribute#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdgdim: <http://data.un.org/kos/sdg/dim/>
PREFIX sdgu: <http://data.un.org/kos/sdg/unit/>

<http://data.un.org/kos/sdg/SP_DYN_ADKL> a qb:DataSet .
<http://data.un.org/kos/sdg/SP_DYN_ADKL> rdfs:label "SDG series SP_DYN_ADKL"@en .
<http://data.un.org/kos/sdg/SP_DYN_ADKL> rdfs:comment "Adolescent birth rate (per 1,000 women aged 15-19 years)"@en .
<http://data.un.org/kos/sdg/SP_DYN_ADKL> qb:structure <http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> .  
<http://data.un.org/kos/sdg/SP_DYN_ADKL> sdmx-attribute:unitMeasure sdgu:PER_1000_POP .
<http://data.un.org/kos/sdg/SP_DYN_ADKL> qb:slice <http://data.un.org/kos/sdg/SP_DYN_ADKL/1> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> a qb:DataStructureDefinition .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/1> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/2> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/3> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/4> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/5> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/1> qb:dimension sdgdim:age .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/2> qb:dimension sdgdim:sex .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/3> qb:dimension sdgdim:year .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/4> qb:dimension sdgdim:geoArea .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/5> qb:measure sdgdim:SP_DYN_ADKL .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:sliceKey <http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> a qb:SliceKey .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> rdfs:label "slice by years"@en;
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> rdfs:comment "Slice by grouping all years together, while fixing the specific values for all other dimensions."@en;
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgdim:age .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgdim:sex .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgdim:geoArea .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> a qb:Slice .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:sliceStructure <http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgdim:age <http://data.un.org/kos/sdg/dim/age/15_19> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgdim:sex <http://data.un.org/kos/sdg/dim/sex/FEMALE> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgdim:geoArea <http://data.un.org/kos/geo/4> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> sdgdim:year "2000" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> sdgdim:SP_DYN_ADKL "193.77567" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> sdgdim:year "2003" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> sdgdim:SP_DYN_ADKL "151.83424" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> sdgdim:year "2005" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> sdgdim:SP_DYN_ADKL "117.44485" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> sdgdim:year "2006" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> sdgdim:SP_DYN_ADKL "126.22665" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> sdgdim:year "2007" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> sdgdim:SP_DYN_ADKL "103" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> sdgdim:year "2008" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> sdgdim:SP_DYN_ADKL "90" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> sdgdim:year "2009" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> sdgdim:SP_DYN_ADKL "80" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> sdgdim:year "2011" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> sdgdim:SP_DYN_ADKL "125.681" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> sdgdim:year "2013" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> sdgdim:SP_DYN_ADKL "87" .

<http://data.un.org/kos/sdg/dim> a skos:ConceptScheme .
<http://data.un.org/kos/sdg/dim> skos:prefLabel "SDG Series dimensions and values"@en .

sdgdim:age a qb:DimensionProperty .
sdgdim:age a skos:Concept .
sdgdim:age skos:prefLabel "Age"@en .
sdgdim:age skos:inScheme <http://data.un.org/kos/sdg/dim> .

sdgdim:sex a qb:DimensionProperty .
sdgdim:sex a skos:Concept .
sdgdim:sex skos:prefLabel "Sex"@en .
sdgdim:sex skos:inScheme <http://data.un.org/kos/sdg/dim> .

sdgdim:year a qb:DimensionProperty .
sdgdim:year a skos:Concept .
sdgdim:year skos:prefLabel "Year"@en .
sdgdim:year skos:inScheme <http://data.un.org/kos/sdg/dim> .

sdgdim:geoArea a qb:DimensionProperty .
sdgdim:geoArea a skos:Concept .
sdgdim:geoArea skos:prefLabel "Geographic area"@en .
sdgdim:geoArea skos:inScheme <http://data.un.org/kos/sdg/dim> .

<http://data.un.org/kos/sdg/dim/age/15_19> a skos:Concept .
<http://data.un.org/kos/sdg/dim/age/15_19> skos:prefLabel "15 to 19 years old"@en .
<http://data.un.org/kos/sdg/dim/age/15_19> skos:broader sdgdim:age .
<http://data.un.org/kos/sdg/dim/age/15_19> skos:inScheme <http://data.un.org/kos/sdg/dim> .

<http://data.un.org/kos/sdg/dim/sex/FEMALE> a skos:Concept .
<http://data.un.org/kos/sdg/dim/sex/FEMALE> skos:prefLabel "Female"@en .
<http://data.un.org/kos/sdg/dim/sex/FEMALE> skos:broader sdgdim:sex .
<http://data.un.org/kos/sdg/dim/sex/FEMALE> skos:inScheme <http://data.un.org/kos/sdg/dim> .

<http://data.un.org/kos/geo/4> a skos:Concept .
<http://data.un.org/kos/geo/4> skos:prefLabel "Afganistan"@en .
<http://data.un.org/kos/geo/4> skos:broader sdgdim:geoArea .
<http://data.un.org/kos/geo/4> skos:inScheme <http://data.un.org/kos/sdg/dim> .

sdgdim:SP_DYN_ADKL a qb:MeasureProperty .
sdgdim:SP_DYN_ADKL a skos:Concept .
sdgdim:SP_DYN_ADKL skos:prefLabel "Adolescent birth rate (per 1,000 women aged 15-19 years)"@en .

<http://data.un.org/kos/sdg/unit> a skos:ConceptScheme .
<http://data.un.org/kos/sdg/unit> skos:prefLabel "SDG Series Units"@en .

sdgu:PER_1000_POP a skos:Concept .
sdgu:PER_1000_POP skos:prefLabel "Per 1,000 population"@en .
sdgu:PER_1000_POP skos:inScheme <http://data.un.org/kos/sdg/unit> .
```