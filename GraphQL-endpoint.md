[GraphQL](https://graphql.org/) is a query language and a query execution runtime that can be usefully adapted to act as a JSON-LD API for serving linked data. As an example we have exposed a GraphQL endpoint for querying the [[SDG knowledge organization system]] at:

* UI: http://35.231.89.123:8080/graphiql
* Server: http://35.231.89.123:8080/graphql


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

[[shortcut](http://35.231.89.123:8080/graphiql?query=%7B%0A%20%20Indicator_GET%20%7B%0A%20%20%20%20_id%0A%20%20%20%20label(contains%3A%20%22waste%22)%0A%20%20%20%20subject%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%7D%0A%20%20%20%20keywords(lang%3A%20%22en%22)%0A%20%20%20%20hasSeries%20%7B%0A%20%20%20%20%20%20_id%0A%20%20%20%20%20%20label%0A%20%20%20%20%20%20notation%0A%20%20%20%20%20%20subject%20%7B%0A%20%20%20%20%20%20%20%20_id%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20keywords(lang%3A%20%22en%22)%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)]

```
{
  Series_GET {
    _id
    label
    keywords(lang: "en")
  }
}
```

[[shortcut](http://35.231.89.123:8080/graphiql?query=%7B%0A%20%20Series_GET%20%7B%0A%20%20%20%20_id%0A%20%20%20%20label%0A%20%20%20%20keywords(lang%3A%20%22en%22)%0A%20%20%7D%0A%7D%0A)]

These also demonstrate the logical inference capabilities of the underlying RDF triple store, inferring the _keywords_ from the labels of the concept tags associated with specific SDG entities (see: [[Tagging information resources]]).