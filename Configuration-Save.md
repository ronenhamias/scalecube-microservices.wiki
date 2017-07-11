### Save Configuration 
**Request**:
```
POST /configuration/save
``` 
```javascript
{
    "token":{
        "origin": <organizationid>,
	"token":  <api-key issued by the organization>
    },
    "collection":"<your collection name>",
    "key":"<your object key>",
    "value":{....your json object....}
}
```

**Response**: ```Status: 200 OK```
```javascript
{}
```
-------------------------------------------------------------------------------------------------
