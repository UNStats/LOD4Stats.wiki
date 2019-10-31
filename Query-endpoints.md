While SPARQL is a very expressive query language and remains the most powerful tool for accessing RDF data in a triple store, exposing an open SPARQL endpoint as a main entry point to a linked data repository presents a number of challenges, including the steep learning curve of SPARQL and a potential traffic burden on the service itself (see: [Querying DBpedia with GraphQL](https://medium.com/@sklarman/querying-linked-data-with-graphql-959e28aa8013) for more background). In many scenarios, it is recommended to enable such access via more restrictive and easier to manage linked data services. Two such prototypical endpoints - GraphQL and a JSON-LD API - are provided for accessing the [[SDG Knowledge Organization System]].


## GraphQL service

[GraphQL](https://graphql.org/) is a query language and a query execution runtime that can be usefully adapted to act as a JSON-LD API for serving linked data. As an example we have exposed a GraphQL endpoint for querying the [[SDG knowledge organization system]] at:

* UI: http://sdg-links.org:8080/graphiql
* Server: http://sdg-links.org:8080/graphql


The following are a few example queries:

```
{
  Indicator_GET {
    _id
    label(contains: "waste")
    subject {
        _id
      }
    keywords(lang: "en")
    hasSeries {
      _id
      label
      notation
      subject {
        _id
      }
      keywords(lang: "en")
    }
  }
}
```

[[shortcut](http://sdg-links.org:8080/graphiql?query=%7B%0A%20%20Indicator_GET%20%7B%0A%20%20%20%20_id%0A%20%20%20%20label(contains%3A%20%22waste%22)%0A%20%20%20%20subject%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%7D%0A%20%20%20%20keywords(lang%3A%20%22en%22)%0A%20%20%20%20hasSeries%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20label%0A%20%20%20%20%20%20notation%0A%20%20%20%20%20%20subject%20%7B%0A%20%20%20%20%20%20%20%20_id%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20keywords(lang%3A%20%22en%22)%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)]

```
{
  Series_GET {
    _id
    label
    keywords(lang: "en")
  }
}
```

[[shortcut](http://sdg-links.org:8080/graphiql?query=%7B%0A%20%20Series_GET%20%7B%0A%20%20%20%20_id%0A%20%20%20%20label%0A%20%20%20%20keywords(lang%3A%20%22en%22)%0A%20%20%7D%0A%7D%0A)]

These also demonstrate the logical inference capabilities of the underlying RDF triple store, inferring the _keywords_ from the labels of the concept tags associated with specific SDG entities (see: [[Tagging information resources]]).

## `Describe` service

The `describe` service, exposed at http://sdg-links.org:8080/describe, is a basic REST API endpoint serving descriptions of SDG entities as linked data. The service is built on top of the GraphQL server (see above) and returns a JSON-LD object with all relevant data about a requested SDG entity, whose shape is configurable via a predefined GraphQL query, and depends on the entity's type. The endpoint accepts `POST` requests with the body including a JSON object with two properties:

1. `uri`: the URI of the requested SDG entity 
2. `type`: the URI of the type of that entity (`http://metadata.un.org/sdg/ontology#Goal`, `http://metadata.un.org/sdg/ontology#Target`, `http://metadata.un.org/sdg/ontology#Indicator`, `http://metadata.un.org/sdg/ontology#Series`). 

For instance, the following request will return the description of the SDG series `AG_PRD_FIESMSI`:

```
curl -X POST \
  http://sdg-links.org:8080/describe \
  -H 'Content-Type: application/json' \
  -d '{
	"uri": "http://metadata.un.org/sdg/AG_PRD_FIESMSI",
	"type": "http://metadata.un.org/sdg/Series"
}'
```

The service can be easily enhanced to automatically discover the type of the requested entity. Also, if run on the domain `http://metadata.un.org/`, it can be adapted to serve the data simply by resolving the entities' URIs.
