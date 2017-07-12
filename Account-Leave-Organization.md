### Leave Organization
**Usecase**:

As an organization member i want to leave the Organization. i am required to provide the Organization id.

---

**Request**:
```
POST /account/organization/members/leave"
```
```javascript 
{
    "organizationId":"ORG-124621798258",
    "token":{
        "origin":"google",
        "token":<google_id_token>
    }
}
```

**Response**: ```Status: 200 OK```
```
{}
```
-------------------------------------------------------------------------------------------------