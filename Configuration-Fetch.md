### Fetch Configuration 
**Request**:
```
POST /configuration/fetch
``` 
```javascript
{
    "token":{
        "origin": <organizationid>,
	"token":  <api-key issued by the organization>
    },
    "collection":"<your collection name>",
    "key":"<your json object key>"
}
```

**Response**: ```Status: 200 OK```
```javascript
{
    "value":{....your json object....},
    "key":"<unique key for your json object>"
}
```
-------------------------------------------------------------------------------------------------
