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
