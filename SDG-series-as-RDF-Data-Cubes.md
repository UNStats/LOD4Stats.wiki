This section we describe the proposed representation of SDG statistical data (series) in the [RDF Data Cube Vocabulary](https://www.w3.org/TR/vocab-data-cube/) - currently, the most popular RDF vocabulary, recommended by W3C, for representing statistical data. The RDF Data Cube representation is compatible with the [SDMX data model](https://sdmx.org/).

As an example we will use the following record from the series [SP_DYN_ADKL](https://unstats-undesa.opendata.arcgis.com/datasets/b647b06cc7974a738d26dc75c9b76f23_0).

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
PREFIX sdgp: <http://data.un.org/kos/sdg/property/>
PREFIX sdgv: <http://data.un.org/kos/sdg/value/>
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
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/1> qb:dimension sdgp:age .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/2> qb:dimension sdgp:sex .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/3> qb:dimension sdgp:year .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/4> qb:dimension sdgp:geoArea .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/comp/5> qb:measure sdgp:SP_DYN_ADKL .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:sliceKey <http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> a qb:SliceKey .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> rdfs:label "slice by years"@en;
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> rdfs:comment "Slice by grouping all years together, while fixing the specific values for all other dimensions."@en;
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgp:age .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgp:sex .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgp:geoArea .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> a qb:Slice .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:sliceStructure <http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgp:age sdgv:15_19 .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgp:sex sdgv:FEMALE .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgp:geoArea <http://data.un.org/kos/geo/4> .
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
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> sdgp:year "2000" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> sdgp:SP_DYN_ADKL "193.77567" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> sdgp:year "2003" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> sdgp:SP_DYN_ADKL "151.83424" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> sdgp:year "2005" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> sdgp:SP_DYN_ADKL "117.44485" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> sdgp:year "2006" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> sdgp:SP_DYN_ADKL "126.22665" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> sdgp:year "2007" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> sdgp:SP_DYN_ADKL "103" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> sdgp:year "2008" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> sdgp:SP_DYN_ADKL "90" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> sdgp:year "2009" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> sdgp:SP_DYN_ADKL "80" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> sdgp:year "2011" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> sdgp:SP_DYN_ADKL "125.681" .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> sdgp:year "2013" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> sdgp:SP_DYN_ADKL "87" .

<http://data.un.org/kos/sdg/dv> a skos:ConceptScheme .
<http://data.un.org/kos/sdg/dv> skos:prefLabel "SDG Series dimensions and values"@en .

sdgp:age a qb:DimensionProperty .
sdgp:age a skos:Concept .
sdgp:age skos:prefLabel "Age"@en .
sdgp:age skos:inScheme <http://data.un.org/kos/sdg/dv> .

sdgp:sex a qb:DimensionProperty .
sdgp:sex a skos:Concept .
sdgp:sex skos:prefLabel "Sex"@en .
sdgp:sex skos:inScheme <http://data.un.org/kos/sdg/dv> .

sdgp:year a qb:DimensionProperty .
sdgp:year a skos:Concept .
sdgp:year skos:prefLabel "Year"@en .
sdgp:year skos:inScheme <http://data.un.org/kos/sdg/dv> .

sdgp:geoArea a qb:DimensionProperty .
sdgp:geoArea a skos:Concept .
sdgp:geoArea skos:prefLabel "Geographic area"@en .
sdgp:geoArea skos:inScheme <http://data.un.org/kos/sdg/dv> .

sdgv:15_19 a skos:Concept .
sdgv:15_19 skos:prefLabel "15 to 19 years old"@en .
sdgv:15_19 skos:broader sdgp:age .
sdgv:15_19 skos:inScheme <http://data.un.org/kos/sdg/dv> .

sdgv:FEMALE a skos:Concept .
sdgv:FEMALE skos:prefLabel "Female"@en .
sdgv:FEMALE skos:broader sdgp:sex .
sdgv:FEMALE skos:inScheme <http://data.un.org/kos/sdg/dv> .

<http://data.un.org/kos/geo/4> a skos:Concept .
<http://data.un.org/kos/geo/4> skos:prefLabel "Afganistan" .
<http://data.un.org/kos/geo/4> skos:broader sdgp:geoArea .
<http://data.un.org/kos/geo/4> skos:inScheme <http://data.un.org/kos/sdg/dv> .

sdgp:SP_DYN_ADKL a qb:MeasureProperty .
sdgp:SP_DYN_ADKL a skos:Concept .
sdgp:SP_DYN_ADKL skos:prefLabel "Adolescent birth rate (per 1,000 women aged 15-19 years)"@en .

<http://data.un.org/kos/sdg/unit> a skos:ConceptScheme .
<http://data.un.org/kos/sdg/unit> skos:prefLabel "SDG Series Units"@en .

sdgu:PER_1000_POP a skos:Concept .
sdgu:PER_1000_POP skos:prefLabel "Per 1,000 population"@en .
sdgu:PER_1000_POP skos:inScheme <http://data.un.org/kos/sdg/unit> .
```