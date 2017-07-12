### Delete Organization
**Usecase**:

As an organization owner  i want to delete my Organization. i am required to provide my Organization id.

---
**Request**:
```
POST /account/organization/delete 
```
```javascript
{
    "organizationId":"ORG-7E13A8165F288617B093",
    "token":{
         "origin":"google",
	 "token":<google_id_token>
     }
}
```

**Response**: ```Status: 200 OK```
```javascript
{     
     "deleted":true,
     "organizationId":"ORG-7E13A8165F288617B093"
}
```

-------------------------------------------------------------------------------------------------