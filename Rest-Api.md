## Authentication
Every protected request requires that the sessionid cookie is present, alternatively that the sessionid is included in the ```Authorization``` header.  
The sessionid is received with a cookie after successfully singing into a google account.

If you are using JavaScript it's required to set ```withCredentials``` on the ```XMLHttpRequest``` object to ```true```, or else the sessionid cookie won't be sent as it is from a different domain. This is technically not required if both the client and server is running on the same domain, but it is required in production.

## Routes

### Redirects to the google sign-in page
```
GET /auth/google?redirectUrl=https://somesite.com/foo
```

You are redirected to the url specified in the search params after successfully signing in.
The sessionid is set as a cookie in the response.

### Registers an account (protected)
```
POST /api/v1/users/register

?Authorization: <sessionid>

Content-Type: application/json
Body: { username: String, image: Url }

{
    "success": true,
    "data": {
        "username": "BigBear",
        "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
        "_id": "5f32c53f50dad7144cae28c8",
        "createdAt": "2020-08-11T16:20:15.605Z"
    }
}
```

### Gets information about the current session (protected)

```
GET api/v1/session

?Authorization: <sessionid>

{
    "success": true,
    "data": {
        "_id": "5f33d6a479115f0c500de6bd",
        "sessionId": "ahgsdasdghjerghasd",
        "googleId": "10000023485471737373733",
        "createdAt": "2020-08-12T11:46:44.212Z",
        "expireAt": "2020-08-12T11:46:44.212Z",
        "__ttl": "2020-09-11T11:46:44.213Z",
        "__v": 0
    }
}
```

### Returns all chat rooms (protected)
```
GET /api/v1/chats

?Authorization: <sessionid>

{
    "success": true,
    "data": [
        {
            "messages": [
                {
                    "_id": "5f32e6c0510a6e20881b91e3",
                    "text": "...",
                    "chat": "5f32c6968836f30464c8d7c9",
                    "createdBy": {
                        "username": "BigBear",
                        "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
                        "_id": "5f32c53f50dad7144cae28c8",
                        "createdAt": "2020-08-11T16:20:15.605Z"
                    },
                    "createdAt": "2020-08-11T18:43:12.239Z",
                    "__v": 0
                }
            ],
            "connectedUsers": [],
            "_id": "5f32c6968836f30464c8d7c9",
            "name": "din-mamma",
            "createdBy": {
                "username": "BigBear",
                "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
                "_id": "5f32c53f50dad7144cae28c8",
                "createdAt": "2020-08-11T16:20:15.605Z"
            },
            "createdAt": "2020-08-11T16:25:58.626Z",
            "__v": 48
         }
     }
]
```

### Returns information about a specific chat room from name (protected)
```
GET /api/v1/chats/din-mamma

?Authorization: <sessionid>

{
    "success": true,
    "data": {
        "messages": [
            {
                "_id": "5f32e6c0510a6e20881b91e3",
                "text": "abc",
                "chat": "5f32c6968836f30464c8d7c9",
                "createdBy": {
                    "username": "BigBear",
                    "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
                    "_id": "5f32c53f50dad7144cae28c8",
                    "createdAt": "2020-08-11T16:20:15.605Z"
                },
                "createdAt": "2020-08-11T18:43:12.239Z",
                "__v": 0
            }
        ],
        "connectedUsers": [],
        "_id": "5f32c6968836f30464c8d7c9",
        "name": "din-mamma",
        "createdBy": {
            "username": "BigBear",
            "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
            "_id": "5f32c53f50dad7144cae28c8",
            "createdAt": "2020-08-11T16:20:15.605Z"
        },
        "createdAt": "2020-08-11T16:25:58.626Z",
        "__v": 48
    }
}
```

### Creates a new chat room (protected)
```
POST /api/v1/chats

?Authorization: <sessionid>

Content-Type: application/json
Body: { name: String }

{
    "success": true,
    "data": {
        "messages": [],
        "connectedUsers": [],
        "_id": "5f32c6968836f30464c8d7c9",
        "name": "din-mamma",
        "createdBy": {
            "username": "BigBear",
            "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
            "_id": "5f32c53f50dad7144cae28c8",
            "createdAt": "2020-08-11T16:20:15.605Z"
        },
        "createdAt": "2020-08-11T16:25:58.626Z",
        "__v": 48
    }
}
```

### Creates a new message (protected)
```
POST /api/v1/chats

?Authorization: <sessionid>

Content-Type: application/json
Body: { chatName: String, text: String }

{
    "success": true,
    "data": {
        "_id": "5f32f134a9b141079495122d",
        "text": "test123",
        "chat": {
            "messages": [
                "5f32f134a9b141079495122d"
            ],
            "connectedUsers": [],
            "_id": "5f32c6c28836f30464c8d7cb",
            "name": "din-mamma",
            "createdBy": "5f32c53f50dad7144cae28c8",
            "createdAt": "2020-08-11T16:26:42.215Z",
            "__v": 1
        },
        "createdBy": {
            "username": "BigBear",
            "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
            "_id": "5f32c53f50dad7144cae28c8",
            "createdAt": "2020-08-11T16:20:15.605Z"
        },
        "createdAt": "2020-08-11T19:27:48.262Z",
        "__v": 0
    }
}
```