### Update Organization
**Usecase**:

As an organization owner i want to update my Organization details. i am required to provide my Organization id name or email i wish to update.

---
**Request**:
```
POST /account/organization/update
``` 
```
{
   "organizationId":"ORG-EA594287D79613BB40CB",
   "name":"my-org",
   "email":"my.org@email.com",
   "token":{
      "origin":"google",
      "token":<google_token_id>
   }
}
```

**Response**: ```Status: 200 OK```
```javascript
{
  "apiKeys":[],
  "id":"ORG-EA594287D79613BB40CB",
  "name":"test-org",
  "email":"test@email.com",
  "ownerId":"107014542032303883606"
}
```
-------------------------------------------------------------------------------------------------
