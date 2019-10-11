In this section we describe the representation of SDG statistical data (series) in the [RDF Data Cube Vocabulary](https://www.w3.org/TR/vocab-data-cube/) - currently, the most popular RDF vocabulary, and a W3C recommendation for representing statistical data. The RDF Data Cube representation is compatible with the [SDMX data model](https://sdmx.org/). A number of modeling choices adopted here have been based on the recommendations established in the research survey "[On modeling linked open statistical data](https://www.sciencedirect.com/science/article/pii/S1570826818300544)", by Kalampokis, Et Al.

The complete representation of the SDG data series release `2019.Q2.G.01` is included in the files: [sdg-series-data-cubes-metadata.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-series-data-cubes-metadata.ttl) and [sdg-series-data-cubes.zip](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-series-data-cubes.zip).

As an example we use the following slice from the series [SP_DYN_ADKL](https://unstats-undesa.opendata.arcgis.com/datasets/b647b06cc7974a738d26dc75c9b76f23_0):

```
{
    "seriesCode": "SP_DYN_ADKL",
    "seriesDesc": "Adolescent birth rate (per 1,000 women aged 15-19 years)",
    "release": "2019.Q2.G.01",
    "geoAreaCode": "004",
    "geoAreaName": "Afghanistan",
    "ageCode": "Y15T19",
    "ageDesc": "15 to 19 years old",
    "sexCode": "F",
    "sexDesc": "Female",
    "unitsCode": "PER_1000_POP",
    "unitsDesc": "Per 1,000 population",
    "value_2000": "193.8",
    "value_2003": "151.8",
    "value_2005": "117.4",
    "value_2006": "126.2",
    "value_2007": "103.0",
    "value_2008": "90.0",
    "value_2009": "80.0",
    "value_2011": "125.7",
    "value_2013": "87.0",
    "value_2014": "77.2"
}
```

We assume the following prefix declarations:

```
PREFIX qb: <http://purl.org/linked-data/cube#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdgc: <http://data.un.org/codes/sdg/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX schema: <http://schema.org> 
```

Firstly, we define the metadata for all data cube dimension properties (`qb:DimensionProperty`), measure properties (`qb:MeasureProperty`) and the dedicated property for associating units with observed values (`sdgc:units`):

```
<http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> a qb:MeasureProperty .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> rdfs:label "Adolescent birth rate (per 1,000 women aged 15-19 years)"@en .

sdgc:age a qb:DimensionProperty .
sdgc:age qb:codeList sdgc:ageCodes .

sdgc:sex a qb:DimensionProperty .
sdgc:sex qb:codeList sdgc:sexCodes .

sdgc:geoArea a qb:DimensionProperty .
sdgc:geoArea qb:codeList sdgc:geoAreaCodes .

sdgc:year a qb:DimensionProperty .

sdgc:units rdfs:subPropertyOf <http://purl.org/linked-data/sdmx/2009/attribute#unitMeasure> .
sdgc:units qb:codeList sdgc:unitsCodes .
```
Note that all properties with dedicated set of coded values are linked to those corresponding code lists via `qb:codeList` predicate. A detailed description of the representation of all coded properties and their code values as SKOS concept schemes is provided in section [[SDG data cube properties and codes schemes]].

The complete metadata for cube properties for series release `2019.Q2.G.01` is included in the file: [sdg-series-data-cubes-metadata.ttl](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-series-data-cubes-metadata.ttl).

Further, we define RDF data cubes using the multi-layer representation involving `qb:DataSet`, `qb:DataStructureDefinition`, `qb:SliceKey`, `qb:Slice`, and `qb:Observation`. Every data series corresponds in this model to a unique data cube dataset (`http://data.un.org/kos/sdg/SP_DYN_ADKL`, which in fact is the URI of the series itself - see [[SDG knowledge organization system]]) and to a unique measure property that the series captures (`http://data.un.org/kos/sdg/SP_DYN_ADKL/measure`). 

```
<http://data.un.org/kos/sdg/SP_DYN_ADKL> a qb:DataSet .
<http://data.un.org/kos/sdg/SP_DYN_ADKL> schema:version "2019.Q2.G.01" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL> qb:structure <http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> .  
<http://data.un.org/kos/sdg/SP_DYN_ADKL> <http://data.un.org/codes/sdg/units> <http://data.un.org/codes/sdg/units/PER_1000_POP> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL> qb:slice <http://data.un.org/kos/sdg/SP_DYN_ADKL/1> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> a qb:DataStructureDefinition .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/1> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/2> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/3> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/4> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:component <http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/5> . 
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/1> qb:dimension sdgc:age .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/2> qb:dimension sdgc:sex .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/3> qb:dimension sdgc:year .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/4> qb:dimension sdgc:geoArea .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd/5> qb:measure <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/dsd> qb:sliceKey <http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> .
```

As SDG series are organized in slices along the temporal dimension, we follow the same convention and associate each dataset with a unique (temporal) slice key (`http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears`). Its role is to define the data structure for slices that group together all observations from different years while fixing the specific selection of code values for every other dimension but the year on the slice-level. 

```
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> a qb:SliceKey .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> rdfs:label "slice by years"@en;
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> rdfs:comment "Temporal slice of SP_DYN_ADKL (all years grouped together, while other dimensions fixed at specific values.)"@en;
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgc:age .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgc:sex .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> qb:componentProperty sdgc:geoArea .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> a qb:Slice .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:sliceStructure <http://data.un.org/kos/sdg/SP_DYN_ADKL/sliceByYears> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgc:age <http://data.un.org/codes/sdg/age/Y15T19> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgc:sex <http://data.un.org/codes/sdg/sex/F> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> sdgc:geoArea <http://data.un.org/codes/sdg/geoArea/004> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1> qb:observation <http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2014> .
```

Finally, each observation grouped within a specific slice contains the year of the observation and the value of the observed, measured property. To ease interpretation, the units already included on the dataset-level, are attached again to each observation. 

```
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> sdgc:year "2000"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "193.8" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2000> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> sdgc:year "2003"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "151.8" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2003> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> sdgc:year "2005"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "117.4" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2005> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> sdgc:year "2006"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "126.2" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2006> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> sdgc:year "2007"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "103.0" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2007> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> sdgc:year "2008"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "90.0" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2008> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> sdgc:year "2009"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "80.0" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2009> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> sdgc:year "2011"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "125.7" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2011> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> sdgc:year "2013"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "87.0" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2013> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .

<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2014> a qb:Observation .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2014> qb:dataSet <http://data.un.org/kos/sdg/SP_DYN_ADKL> .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2014> sdgc:year "2013"^^xsd:gYear .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2014> <http://data.un.org/kos/sdg/SP_DYN_ADKL/measure> "77.2" .
<http://data.un.org/kos/sdg/SP_DYN_ADKL/1/2014> sdmx-attribute:unitMeasure <http://data.un.org/codes/sdg/units/PER_1000_POP> .
```
The complete representation of statistical data for the series release `2019.Q2.G.01` is included in the file [sdg-series-data-cubes.zip](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/sdg-series-data-cubes.zip).