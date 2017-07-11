### Save Configuration 
**Request**:
```
POST /configuration/delete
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
{}
```
-------------------------------------------------------------------------------------------------
