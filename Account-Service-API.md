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

```
{"users":[{"id":"107014542035303888606","email":"ronen.hamias@gmail.com","emailVerified":true,"name":"Ronen Nachmias","pictureUrl":"https://lh3.googleusercontent.com/-D6tHvFNG8L4/AAAAAAAAAAI/AAAAAAAAAAA/AI6yGXxYLUeL8umG3Cjj6DQ_N2hebDgXWA/s96-c/photo.jpg","locale":"en","familyName":"Nachmias","givenName":"Ronen","claims":null}]}
```

### Create Organization
```
{"apiKeys":[],"id":"ORG-F5F2368AD9DC827E6287","name":"test-org","email":"test@email.com","ownerId":"test@email.com"}
```
### Add Organization ApiKey
```
{"apiKeys":[{"name":"my-read-only","claims":{"permissions-level":"read"},"key":"eyJhbGciOiJIUzI1NiJ9.eyJqdGkiOiJPUkctRjVGMjM2OEFEOURDODI3RTYyODciLCJpYXQiOjE0OTk2MzAzMjYsInN1YiI6Ik9SRy1GNUYyMzY4QUQ5REM4MjdFNjI4NyIsImlzcyI6ImFjY291bnQtc2VydmljZSIsInBlcm1pc3Npb25zLWxldmVsIjoicmVhZCIsImV4cCI6OTIyMzM3MjAzNjg1NDc3NX0._WpfxjRWkqHEUocTK0L3ohfcoLKzGG7yh9deAPUAL1w"}],"id":"ORG-F5F2368AD9DC827E6287","name":"test-org","email":"test@email.com","ownerId":"107014542035303888606"}
```

### Get User Organizations Membership
```
{"organizations":[{"apiKeys":[{"name":"my-write-read","claims":{"permissions-level":"write"},"key":"eyJhbGciOiJIUzI1NiJ9.eyJqdGkiOiJPUkctRjVGMjM2OEFEOURDODI3RTYyODciLCJpYXQiOjE0OTk2MzAzMjYsInN1YiI6Ik9SRy1GNUYyMzY4QUQ5REM4MjdFNjI4NyIsImlzcyI6ImFjY291bnQtc2VydmljZSIsInBlcm1pc3Npb25zLWxldmVsIjoid3JpdGUiLCJleHAiOjkyMjMzNzIwMzY4NTQ3NzV9.wy64cSCrTCM0AIBPrIubipH3MfvoyOtczjkivWHAHdE"},{"name":"my-read-only","claims":{"permissions-level":"read"},"key":"eyJhbGciOiJIUzI1NiJ9.eyJqdGkiOiJPUkctRjVGMjM2OEFEOURDODI3RTYyODciLCJpYXQiOjE0OTk2MzAzMjYsInN1YiI6Ik9SRy1GNUYyMzY4QUQ5REM4MjdFNjI4NyIsImlzcyI6ImFjY291bnQtc2VydmljZSIsInBlcm1pc3Npb25zLWxldmVsIjoicmVhZCIsImV4cCI6OTIyMzM3MjAzNjg1NDc3NX0._WpfxjRWkqHEUocTK0L3ohfcoLKzGG7yh9deAPUAL1w"}],"id":"ORG-F5F2368AD9DC827E6287","name":"test-org","email":"test@email.com","ownerId":"107014542035303888606"}]}

```
### Get Organization

### Delete Organization

### Update Organization

### Get Organization Members
```
{"members":[{"user":{"id":"107014542035303888606","email":"ronen.hamias@gmail.com","emailVerified":true,"name":"Ronen Nachmias","pictureUrl":"https://lh3.googleusercontent.com/-D6tHvFNG8L4/AAAAAAAAAAI/AAAAAAAAAAA/AI6yGXxYLUeL8umG3Cjj6DQ_N2hebDgXWA/s96-c/photo.jpg","locale":"en","familyName":"Nachmias","givenName":"Ronen","claims":null},"role":"owner"}]}
```
### Invite Member

### Kick-out Member

### Leave Organization


### Delete Organization ApiKey
