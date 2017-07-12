### Token Login
### Usecase:
Token login is used as the first call to the account service after user has acquired OAuth token with the authentication service for example google token_id. it can also be used for Getting information about the currently OAuth authenticated user.
to become a known account user must call this API.

```
NOTE: Token is required for every request in the system to identify the requester.
```

-------------------------------------------------------------------------------------------------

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