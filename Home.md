This repository contains documentation and implementation guidelines for a **proof-of-concept linked data infrastructure** for describing, relating, and exposing information about diverse **information resources relevant to UN SDGs**: SDG entities, data series, documents, reference taxonomies and identifiers. 

Building on the principles of linked data, the infrastructure employs a selection of broadly supported, machine-accessible vocabularies, identifiers, and service types for representing and sharing the meaning of the information resources over the Web. 

Specifically, the proposed proof-of-concept aims to cover aspects described in [this note](https://github.com/UNStats/LOD4Stats/blob/master/docs/Linked%20data%20infrastructure%20for%20UN-SDGs.pdf) and illustrated in the following diagram:

![overview.](https://github.com/UNStats/LOD4Stats/raw/master/docs/overview-figure.png)


## Scope note:

The three major themes and their specific aspects and use-cases that have been broadly considered in scoping this PoC are as follows:

### I. DATASET DESCRIPTION

This theme is concerned with expressing and utilizing metadata over a dataset in order to enable discoverability of that dataset and facilitating interpretation of its content / provenance / scope, etc, in external or internal search and integration services. 

1. using schema.org or DCAT annotations tailored towards Google Dataset Search, as described in Google's guidelines.
2. using CSV for the Web (CSVW) (a semantic approach to describing CSV tables)
3. tagging datasets with concepts from relevant taxonomies (UN-BIS + EuroVoc) for describing the general content and context of the dataset
4. facilitating registration of datasets and their description using interactive tools publishing static websites with structured data embedding for the registered datasets, in ordered to be crawled and indexed by major search engines.

### II. DATA DESCRIPTION

This theme is concerned with representing and serving/consuming statistical data in a fully-fledged linked data-compliant formats and environments. 

1. using RDF Data Cube Vocabulary, SCOVO vocabulary, and general good practice recommendations, building up on current and previous experiences of several National Statistics Offices
2. determining a set of reference identifiers for representing specific (and shared across different datasets) dimensions of data (e.g., temporal, spatial, conceptual, etc.); setting up a service and relevant vocabularies to serve and reference such identifiers form RDF Cube datasets (and possibly also from CSVW metadata descriptions to describe table columns) 
3. aiming to serve the disaggrergated data as valid JSON-LD objects. 
4. serving statistical data (as RDF in JSON-LD) using GraphQL.

### III. CONTENT LINKING

This theme is about effectively linking different types of content in a meaningful and useful manner, based on semantic annotations provided on different levels, as described in parts I and II above:

1. determining similarity/relatedness of different content items based on their semantic annotations, e.g.:
* finding out which datasets are relevant to which SDG indicators based on the taxonomy tags
* linking unstructured documents (e.g. in the legal domain) to statistical datasets and SDG indicators based on the (semi-) automatically extracted concepts 
2. facilitating semantic search over the existing resources combining different techniques exploiting features of semantic (structured) and unstructured data (e.g., text, keyword frequencies, etc) understanding and exploring the complementary role of other AI technologies in supporting those tasks (e.g., NLP & concept extraction, data mining, etc)

