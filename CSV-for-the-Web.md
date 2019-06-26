Apart from describing the provenance- and subject-related metadata of datasets, covered in section [[Dataset metadata description]], W3C recommends also using additional vocabularies for describing the actual data structures and schemas of the datasets published online, in order to facilitate their automated processing. One such recommendation, [CSV for the Web](https://www.w3.org/TR/tabular-data-primer/), supports descriptions of columns in CSV files on different levels of granularity. As an example, the following JSON-LD file, which should accompany the publication of the CSV dataset https://opendata.arcgis.com/datasets/328c14863e3147c0a57ffcdc1e2e47a0_0.csv, provides basic, machine-accessible list of titles of all the columns included in the CSV file:

```
{
    "@context": "http://www.w3.org/ns/csvw",
    "url": "https://opendata.arcgis.com/datasets/328c14863e3147c0a57ffcdc1e2e47a0_0.csv",
    "tableSchema": {
        "columns": [
            {
                "titles": "series_release"
            },
            {
                "titles": "series_code"
            },
            {
                "titles": "series_description"
            },
            {
                "titles": "geoAreaCode"
            },
            {
                "titles": "X"
            },
            {
                "titles": "Y"
            },
            {
                "titles": "ISO3CD"
            },
            {
                "titles": "geoAreaName"
            },
            {
                "titles": "sliceId"
            },
            {
                "titles": "Age"
            },
            {
                "titles": "Units"
            },
            {
                "titles": "Age_description"
            },
            {
                "titles": "Units_description"
            },
            {
                "titles": "F2004"
            },
            {
                "titles": "F2005"
            },
            {
                "titles": "F2006"
            },
            {
                "titles": "F2007"
            },
            {
                "titles": "F2008"
            },
            {
                "titles": "F2009"
            },
            {
                "titles": "F2010"
            },
            {
                "titles": "F2011"
            },
            {
                "titles": "F2012"
            },
            {
                "titles": "F2013"
            },
            {
                "titles": "F2014"
            },
            {
                "titles": "F2015"
            },
            {
                "titles": "F2016"
            },
            {
                "titles": "last_5_years_mean"
            },
            {
                "titles": "latest_year"
            },
            {
                "titles": "latest_value"
            },
            {
                "titles": "latest_source"
            },
            {
                "titles": "latest_nature"
            },
            {
                "titles": "FID"
            }
        ]
    }
}
```