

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