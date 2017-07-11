### Delete Organization ApiKey

**Request**:
```
POST /account/organization/api-key/delete
``` 
```
{
  "organizationId":"ORG-F5F2368AD9DC827E6287",
  "apiKeyName":"my-read-only"
  "token":{
     "origin":"google",
     "token":<google_token_id>
  }
}
```

**Response**: ```Status: 200 OK```
```javascript
{
  "apiKeys":[{
    "name":"my-read-only",
    "claims":{"permissions-level":"read"},
    "key":"eyJhbGciOi.......coLKzGG7yh9deAPUAL1w"
  }],
  "id":"ORG-F5F2368AD9DC827E6287",
  "name":"test-org",
  "email":"test@email.com",
  "ownerId":"107014542032303883606"
}
```
-------------------------------------------------------------------------------------------------
