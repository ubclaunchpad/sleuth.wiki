## Search functionality

#### `GET /recent/`
Returns recent searches & results

#### `GET /autocomp/`
Returns possible related queries given a query (autocomplete)
* Parameters:
    + q - a search string no longer than 512 characters

#### `GET /search/`
* General search for UBC related topic
* Parameters:
    + q - a search string no longer than 512 characters
    + sort - relevance, hot, top, new

#### `GET /[category]/search`
* Search UBC related topic
* Parameters:
    + [category] 
	    - all - returns results grouped by several category cards
	    - academics, news, ubc, clubs, campus - returns results grouped by subcategory cards
    + q - a string no longer than 512 characters
    + sort - relevance, hot, top, new 

## About functionality

#### `POST /api/v1/suggestions`
* Send suggestions to Sleuth