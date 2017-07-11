### Save Configuration 
**Request**:
```
POST /configuration/entries
``` 
```javascript
{
    "token":{
        "origin": <organizationid>,
	"token":  <api-key issued by the organization>
    },
    "collection":"<your collection name>"
}
```

**Response**: ```Status: 200 OK```
```javascript
entries: [{    
    "collection":"my_collection",
    "key":"key1"
    value:{...JSON OBJECT....}
},    
    "collection":"my_collection",
    "key":"key2"
    value:{...JSON OBJECT....}
}]
```
-------------------------------------------------------------------------------------------------
