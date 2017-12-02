Our database and services can be accessed via our API endpoints.
* [Search](https://github.com/ubclaunchpad/sleuth/wiki/Backend-API#apisearch)
* [Get a document by ID](https://github.com/ubclaunchpad/sleuth/wiki/Backend-API#apigetdocument)


# `/api/search/`
Accesses Sleuth's basic search functionality. ([source](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/views/views.py))
#### Parameters
- `q`: the term or phrase to search for
- `type`: (optional) the name of the datatype, aka core, to search in - searches all types by default. Multiple cores can be requested at once
- `sort`: (optional) see Solr docs for sort syntax
- `start`: (optional) the index of the first result to return
- `rows`: (optional) the number of results to return starting from the start index
- `return`: (optional) the desired return fields. see [sleuth_backend.solr.models](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/solr/models.py) to see what data points are available for access - returns `id`, `updatedAt`, `name`, `description` by default.
- `state`: (optional) a string to return in the response
#### Example Usage
```
http:// ... /api/search/?q=hello&type=genericPage&return=links
```
This will search the `genericPage` database for the word "hello" and return `id`, `updatedAt`, `name`, `description`, and `children`. Note that despite being a default field, `description` is nullable.

#### Example Response
```
{
    "data": [
        {
            "type": <core name>,
            "response": {
                "numFound": <number of results found for query>,
                "start": <index of first result (paging option)>,
                "docs": [
                    {
                        <document format depends on core>
                    }, {
                        <see sleuth_backend.solr.models for core schemas>
                    }
                ]
            },
            "highlighting": {
                "<id of first document>": {
                    "content": ['this is the highlight of the first result']
                },
                "<id of second document>": {
                    "content" ['this is the highlight of the second result']
                }
            }
        },
        {
            "type": <other core name>,
            "response": { ... },
            "highlighting": { ... }
        }
    ],
    "request": { <data about your original request, state will be here too> }
}
```


# `/api/getdocument/`
Retrieve a single document from Sleuth's database by ID (a document's url). ([source](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/views/views.py))
#### Parameters
- `id`: the id to search for and retrieve
- `type`: (optional) the name of the core to look for the ID in - all cores by default. Multiple cores can be requested at once
- `return`: (optional) the desired return fields - see [sleuth_backend.solr.models](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/solr/models.py)
- `state`: (optional) any string to be returned in response

#### Example Usage
```
http://localhost:8000/api/getdocument/?id=https://www.ubc.ca/
```
This will search all data types for the id "`https://www.ubc.ca/`" and return `id`, `updatedAt`, `name`, and `description`

#### Example Response
```
{
    "data": {
        "type": <core name>,
        "doc": { <document format depends on core> }
    },
    "request": { <data about your original request> }
}
```