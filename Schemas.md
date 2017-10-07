# Inserting into Solr
The following define what data flowing into the respective Solr cores will look like.

## Generic Page
```javascript
{
    "id": "http://www.ubc.ca/about",
    "type": "genericPage",
    "siteName": "UBC",
    "keywords": ["keyword1", "keyword2"],
    "data": {
        "dateUpdated": "349857032985720387340587", // UTC timestamp
        "pageName": "About",
        "pageTitle": "About UBC",
        "content": "UBC is a great place..."
    }
}
```

# Extracting from Solr

The following define what data flowing out of the Sleuth API will look like.

## Generic Page
```javascript
{
    "url": "http://www.ubc.ca/about", // ID from insertion
    "type": "genericPage",
    "siteName": "UBC",
    "data": {
        "dateUpdated": "349857032985720387340587", // UTC timestamp
        "pageName": "About",
        "pageTitle": "About UBC",
        "blurb": "UBC is a great place."
    }
}
```