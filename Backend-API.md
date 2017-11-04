Our database and services can be accessed via our RESTful endpoints.

## `/api/search/`
Accesses Sleuth's basic search functionality.
#### Parameters
- `core`: (optional) the name of the core, aka database, to search in - searches all cores by default
- `q`: the term or phrase to search for
- `sort`: see Solr docs for sort syntax
- `start`: the index of the first result to return
- `rows`: the number of results to return starting from the start index
- `return`: (optional) the desired return fields. see [sleuth_backend.solr.models](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/solr/models.py) to see what data points are available for access - returns `id`, `updatedAt`, `name`, `description` by default.
#### Example Usage
```
http:// ... /api/search/?q=hello&core=genericPage&return=children
```
This will search the `genericPage` database for the word "hello" and return `id`, `updatedAt`, `name`, `description`, and `children`.