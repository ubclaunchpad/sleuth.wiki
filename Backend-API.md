## Search functionality

#### `GET /recent/`
Returns recent searches & results
* Parameters:
    + q - a string no longer than 512 characters

#### `GET /autocomp/`
Returns possible related queries given query (autocomplete)
* Parameters:
    + q - a string no longer than 512 characters

#### `GET /search/`
* General search for UBC related topic
* Parameters:
    + q - a string no longer than 512 characters
    + sort - relevance, hot, top, new
    + cwl - boolean value (returns CWL restricted content - must also send authentication if true)
    + categories - a string containing narrowed categories 

#### `GET /[category]/search`
* Search UBC related topic
* Parameters:
    + [category] 
	    - all - returns results grouped by several category cards
	    - academics, news, ubc, clubs, campus - returns results grouped by subcategory cards
    + q - a string no longer than 512 characters
    + sort - relevance, hot, top, new 

#### `GET /[category]/[subcategory]/search`
* Search UBC related topic
* Parameters:
    + [subcategory]
	    - e.g. category: `campus`
		- subcategory: `residence` - housing & resident specific events info
		- subcategory: `life` - campus events
		- subcategory: `food` - food on campus
	    - e.g. category: `academics`
		- subcategory: `profs`
		- subcategory: `courses`
	    - e.g. category: `news` - news regarding ubc
		- subcategory: `post` - news posts
		- subcategory: `events` - events 
	    - e.g. category: `ubc` - UBC domain specific searches
		- subcategory: `apsc` - faculty specific websites
		- subcategory: `admissions`
	    - e.g. category: `clubs` 
		- subcategory: `apsc`, `comm` - academically related clubs
		- subcategory: `ams` - all ams clubs
    + q - a string no longer than 512 characters
    + sort - relevance, hot, top, new
    + cwl - boolean value (returns CWL restricted content - must also send authentication if true)


## About functionality

#### `GET /api/v1/help`
* Returns general information regarding how to use site

#### `GET /api/v1/help/search`
* Returns information regarding how to use site for specific topic

#### `GET /api/v1/about`
* Returns information about Sleuth

#### `GET /api/v1/suggestions`
* Returns Sleuth suggestion page

#### `POST /api/v1/suggestions`
* Send suggestions to Sleuth