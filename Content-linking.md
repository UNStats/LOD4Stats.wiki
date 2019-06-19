Different types of content described via shared taxonomy subjects can be linked together to facilitate content discovery and semantic search. One such content linking mechanism is implemented in the live demo application [Sustainable Development Links](http://34.66.148.181:3000). 

The adopted approach involves measuring (and ranking) semantic similarity between two resources, by evaluating the path distances between their annotations within the same taxonomy. For instance, in the following example, a document and a series are semantically similar, as they share one annotation, while also being associated with other two annotations that are closely related to each other within their original taxonomy (one `skos:broader` "hop away").

![Linking documents with datasets view taxonomy concepts.](https://github.com/UNStats/LOD4Stats/raw/master/docs/content-linking-by-tags.png)

