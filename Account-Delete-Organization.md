### Delete Organization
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

```javascript
{     
     "deleted":true,
     "organizationId":"ORG-7E13A8165F288617B093"
}
```

-------------------------------------------------------------------------------------------------