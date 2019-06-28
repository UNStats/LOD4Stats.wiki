The [[dataset metadata description]]s, expressed as JSON-LD objects in terms of [`schema.org`](http://schema.org) or [DCAT](https://www.w3.org/TR/vocab-dcat/) vocabularies, can be embedded in the HTML websites about the corresponding SDG series in order to be crawled and index by [Google Dataset Search](https://toolbox.google.com/datasetsearch) service. 

Such HTML pages are currently published at: [`http://klarman.me/un-sdgs-pages/`](http://klarman.me/un-sdgs-pages/). The script for generating them from the [source JSON file](https://github.com/UNStats/LOD4Stats/blob/master/sdg-data/dataset-metadata-descriptions.json), along with the pages themselves is available on the [`gh-pages`](https://github.com/UNStats/LOD4Stats/tree/gh-pages) branch of this repository ([*](https://github.com/UNStats/LOD4Stats/wiki/HTML-embedded-structured-data#-footnote)).  On inspecting the source HTML code of any those pages (e.g., in Chrome you can right-click and choose `View page source`) you can find the section containing the corresponding JSON-LD object within the `<script type="application/ld+json"> ... </script>` tags. For instance, for [`http://klarman.me/un-sdgs-pages/series_html/SI_COV_VULN.html`](http://klarman.me/un-sdgs-pages/series_html/SI_COV_VULN.html) you will find the following section in the HTML code:

```
  <script type="application/ld+json">
{
    "@id": "http://data.un.org/kos/sdg/SI_COV_VULN",
    "@type": "Dataset",
    "name": "Proportion of vulnerable population receiving social assistance cash benefit (%)",
    "description": "(Indicator: 1.3.1; Series: SI_COV_VULN) Proportion of vulnerable population receiving social assistance cash benefit (%)",
    "identifier": "SI_COV_VULN",
    "url": "http://www.sdg.org/datasets/indicator-1-3-1-proportion-of-vulnerable-population-receiving-social-assistance-cash-benefit-percent",
    "sameAs": [
        "http://www.sdg.org/datasets/5fc1939dcfa54d678a2c7bb654f558df",
        "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df"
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
    "creator": {
        "@id": "http://data.un.org/kos/sdg/unsd",
        "@type": "Organization",
        "url": "https://unstats.un.org",
        "name": "United Nations Statistics Division Statistical Services Branch",
        "contactPoint": {
            "@type": "ContactPoint",
            "contactType": "customer service",
            "telephone": "+1 (212) 963 9851",
            "email": "statistics@un.org"
        }
    },
    "includedInDataCatalog": {
        "@type": "DataCatalog",
        "name": "Open SDG Data Hub",
        "url": "http://www.sdg.org/#catalog"
    },
    "distribution": [
        {
            "@type": "DataDownload",
            "encodingFormat": "KML",
            "contentUrl": "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df_0.kml"
        },
        {
            "@type": "DataDownload",
            "encodingFormat": "CSV",
            "contentUrl": "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df_0.csv"
        },
        {
            "@type": "DataDownload",
            "encodingFormat": "GDB",
            "contentUrl": "https://opendata.arcgis.com/datasets/5fc1939dcfa54d678a2c7bb654f558df_0.gdb"
        }
    ],
    "@context": "http://schema.org/"
}
  </script>
```

Furthermore, you can verify that the structured data is accessible to Google indexing mechanism, by using Googles [Structured data testing tool](https://search.google.com/structured-data/testing-tool/u/0/#url=http%3A%2F%2Fklarman.me%2Fun-sdgs-pages%2Fseries_html%2FSI_COV_VULN.html).

### (*) Footnote 
Note that from there, the websites can be automatically published over GitHub by selecting `gh-pages branch` as the source of GitHub pages in the settings of this repository (see [GitHub help](https://help.github.com/en/articles/configuring-a-publishing-source-for-github-pages)).
