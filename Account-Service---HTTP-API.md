### Token Login
Token login is used as the first call to the account service after user has acquired OAuth token with the authentication service for example google token. it can also be used for Getting information about the currently OAuth authenticated user.
to become a known account user must call this API.

**Request**:
```
POST /account/users/token/login
``` 
```javascript
{
  origin:"google", 
  token:"<google_token_id>"
}
```

**Response**: ```Status: 200 OK```
```javascript
{
  "id":"<xxxxxxxxxxxxxxxxxx>",
  "email":"user.name@gmail.com",
  "emailVerified":true,
  "name":"<full user name>",
  "pictureUrl":"https://lh3.googleusercontent.com/xxxxxxx/photo.jpg",
  "locale":"en",
  "familyName":"user last name",
  "givenName":"user first name",
  "claims":null
}
```
-------------------------------------------------------------------------------------------------

### Search User 
**Request**:
```
POST /account/users/search
``` 
```javascript
{
  "fullNameOrEmail":"<part of name or email query>",
  "token":{
    "origin":"google",
    "token":<google_token_id>
  }
}
```

**Response**: ```Status: 200 OK```
```javascript
{
  "users":[
    {
      "id":"<xxxxxxxxxxxxxxxxxx>",
      "email":"user.name@gmail.com",
      "emailVerified":true,
      "name":"user name",
      "pictureUrl":"https://lh3.googleusercontent.com/-D6tHvFNG8L4/s96-c/photo.jpg",
      "locale":"en",
      "familyName":"Nachmias",
      "givenName":"Ronen",
      "claims":null
    }
  ]
}
```
-------------------------------------------------------------------------------------------------

### Create Organization
**Request**:
```
POST /account/organization/create
``` 
```
{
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
  "id":"ORG-F5G2368AD9CC827E6287",
  "name":"test-org",
  "email":"test@email.com",
  "ownerId":"107014542032303883606"
}
```
-------------------------------------------------------------------------------------------------

### Add Organization ApiKey
```
POST /account/organization/api-key/add
``` 
```
{
  "organizationId":"xxxxxxxxxxxxx",
  "token":{
     "origin":"google",
     "token":<google_token_id>
  },
  "apiKeyName":"my-read-only",
  "claims":{"permissions-level":"read"}
}
```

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

### Get User Organizations Membership
```javascript
{
   "organizations":[{
     "apiKeys":[{
     "name":"my-write-read",
     "claims":{"permissions-level":"write"},
     "key":"eyJhbGciOiJIUzI1NiJ9.exxxxxxxxxxyJqdGkiOiJPUMfvoyOtczjkivWHAHdE"},
   {
     "name":"my-read-only",
     "claims":{"permissions-level":"read"},
     "key":"eyJhbGciOiJIUzI1NiJ9.eyJqdGkiOixxxxxxxx._WpfxjRWkqHEUocTK0L3ohf"
   }],
     "id":"ORG-F5F2368AD9DC827E6287",
     "name":"test-org","email":"test@email.com",
     "ownerId":"107014542334356888606"}
   ]
}
```
-------------------------------------------------------------------------------------------------

### Get Organization Members
```javascript
{  
  "members":[{
     "user":{
      "id":"107014542045553888606",
      "email":"user.name@gmail.com",
      "emailVerified":true,
      "name":"User Name",
      "pictureUrl":"https://lh3.googleusercontent.com/xxxxxxx/photo.jpg",
      "locale":"en",
      "familyName":"Nachmias",
      "givenName":"Ronen",
      "claims":null
    },
    "role":"owner"
  }]
}
```
-------------------------------------------------------------------------------------------------

### Get Organization
-------------------------------------------------------------------------------------------------
### Delete Organization
-------------------------------------------------------------------------------------------------
### Update Organization
-------------------------------------------------------------------------------------------------
### Invite Member
```
{"message":"Cannot complete request, target-organization or target-user was not found."}
```
-------------------------------------------------------------------------------------------------
### Kick-out Member
```
{"message":"Cannot complete request, target-organization or target-user was not found."}
```
-------------------------------------------------------------------------------------------------
### Leave Organization

-------------------------------------------------------------------------------------------------
### Delete Organization ApiKey
-------------------------------------------------------------------------------------------------
# Errors:
```
{"message":"InvalidAuthenticationToken"}
```
-------------------------------------------------------------------------------------------------