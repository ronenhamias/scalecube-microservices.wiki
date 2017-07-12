### Get Organization
**Usecase**:

As an organization member i want to view the information about the Organization. i am required to provide the Organization id.

---
**Request**:
```
POST /account/organization/get 
```
```javascript
{
    "organizationId":org.id,
    "token":{
        "origin":"google",
        "token":<google_id_token>
    }
}
```

**Response**: ```Status: 200 OK```
```javascript
{ 
  "apiKeys":[{
    "name":"my-write-read",
    "claims":{"permissions-level":"write"},
    "key":"eyJhbGciOiJIUzI1NiJ9.eywMzY4NTQ3NzV9.NlDb3dudaP9NxiTdS_QuXWDbF3F0NhJIp8Cw5b1c3Ck"
  },{ 
    "name":"my-read-only",
    "claims":{"permissions-level":"read"},
    "key":"eyJhbGciOiJIUzI1NiJ9.eyJqdGkiOiJPUkctN0UxDc3NX0.rxXhLCpGS9UmPpZM5QErJ5q8HGOMA"}
  ],
  "id":"ORG-7E13A8165F288617B093",
  "name":"test-org",
  "email":"test@email.com",
  "ownerId":"107014542035303888606"
}
```
-------------------------------------------------------------------------------------------------