### Kick-out Member from my Organization

**Request**:
```
POST /account/organization/members/invite
```
```javascript
{
    "organizationId":"ORG-103521132189849432817",
    "userId":"103501112189849432817",
    "token":{
        "origin":"google",
	"token":<google_id_token>
    }
}
```

**Response**: ```Status: 200 OK```
```
{"message":"Cannot complete request, target-organization or target-user was not found."}
```
-------------------------------------------------------------------------------------------------------------------------