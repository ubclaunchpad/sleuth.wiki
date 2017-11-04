# Inserting into Solr
The following define what data flowing into the respective Solr cores will look like.
This page is usually up to date, but see [models](https://github.com/ubclaunchpad/sleuth/blob/master/sleuth_backend/solr/models.py) for the most up-to-date schemas.

## Generic Page
```javascript
{
    "id": "http://www.ubc.ca/about",
    "type": "genericPage",
    "siteName": "UBC",
    "updatedAt": "%Y-%m-%d %H:%M:%S", // UTC timestamp
    "pageName": "About",
    "content": "UBC is a great place...",
    "description": "UBC is a descriptions", // not always present
    "children": [link1, link2]
}
```

## Course Item
```javascript
{
    "id": "https://courses.students.ubc.ca/cs/main?pname=subjarea&tname=subjareas&req=3&dept=ELEC&course=201",
    "type": "courseItem",
    "name": "ELEC 201 Circuit Analysis I",
    "updatedAt": "%Y-%m-%d %H:%M:%S", // UTC timestamp
    "description": "The fundamentals of analysis of lumped...",
    "subjectId": "https://courses.students.ubc.ca/cs/main?pname=subjarea&tname=subjareas&req=1&dept=ELEC",
    "subjectData": ["ELEC Electrical Engineering","Faculty of Applied Science"]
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
        "dateUpdated": "%Y-%m-%d %H:%M:%S", // UTC timestamp
        "pageName": "About",
        "blurb": "UBC is a great place."
    }
}
```

## Course Item
```javascript
{
    "id": self.doc['id'],
    "type": self.doc['type'],
    "name": self.doc['name'],
    "data": {
        "updatedAt": self.doc['updatedAt'],
        "description": self.doc['description'],
        "subject": {
            "subjectId": self.doc['subjectId'],
            "subjectData": []
        }
     }
}
```