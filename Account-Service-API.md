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


### searchUser
### createOrganization
### getUserOrganizationsMembership
### getOrganization
### deleteOrganization
### updateOrganization
### getOrganizationMembers
### inviteMember
### kickoutMember
### leaveOrganization
### addOrganizationApiKey
### deleteOrganizationApiKey
