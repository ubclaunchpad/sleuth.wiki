## User functionality
#### `GET /api/v1/me`
* Returns the identity of the user currently authenticated via OAuth.
* For users who want CWL functionality, we would need to store their CWL credentials.

#### `GET /api/v1/me/prefs`
* Return the preference settings of the logged in user

#### `PATCH /api/v1/me/prefs`
* Posts changes to preference settings of the logged in user


## Search functionality

#### `GET /search/`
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
	    - academics, news, ubc, clubs, campuslife - returns results grouped by subcategory cards
    + q - a string no longer than 512 characters
    + sort - relevance, hot, top, new 

#### `GET /[category]/[subcategory]/search`
* Search UBC related topic
* Parameters:
    + [subcategory]
	    - e.g. category: campuslife
		- subcategory: food
	    - e.g. category: courses
		- subcategory: professors
		- subcategory: courses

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