### Register User 
**HTTP-1.1 Request**:
POST /account/users/register 
<br>**Content-Type** : application/json</br>

```javascript
{
  origin:"google", 
  token:"<google_token_id>"
}
```

**HTTP-1.1 Response**:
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


### Search User

### Create Organization

### Get User Organizations Membership

### Get Organization

### Delete Organization

### Update Organization

### Get Organization Members

### Invite Member

### Kick-out Member

### Leave Organization

### Add Organization ApiKey

### Delete Organization ApiKey
