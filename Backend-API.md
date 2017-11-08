Our database and services can be accessed via our API endpoints.
* [Search](https://github.com/ubclaunchpad/sleuth/wiki/Backend-API#apisearch)


# `/api/search/`
Accesses Sleuth's basic search functionality. ([source](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/views/views.py#L26))
#### Parameters
- `core`: (optional) the name of the core, aka database, to search in - searches all cores by default
- `q`: the term or phrase to search for
- `sort`: see Solr docs for sort syntax
- `start`: the index of the first result to return
- `rows`: the number of results to return starting from the start index
- `return`: (optional) the desired return fields. see [sleuth_backend.solr.models](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/solr/models.py) to see what data points are available for access - returns `id`, `updatedAt`, `name`, `description` by default. Note that `description` is nullable.
- `state`: (optional) a string to return in the response
#### Example Usage
```
http:// ... /api/search/?q=hello&core=genericPage&return=children
```
This will search the `genericPage` database for the word "hello" and return `id`, `updatedAt`, `name`, `description`, and `children`.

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