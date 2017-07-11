### Save Configuration 
**Request**:
```
POST /configuration/entries
``` 
```javascript
{}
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
