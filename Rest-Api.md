## Authentication
Every request requires that the sessionid cookie is present, alternatively that the sessionid is included in the ```Authorization``` header.  
The sessionid is received with a cookie after successfully singing into a google account.

## Routes

### Redirects to the google sign-in page
```GET /auth/google```

### Registers an account
```
POST /api/v1/register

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

### Returns all chat rooms
```
GET /api/v1/chats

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

### Returns information about a specific chat room from name
```
GET /api/v1/chats/din-mamma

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

### Creates a new chat room
```
POST /api/v1/chats

Content-Type: application/json
Body: { name: String }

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

### Creates a new message
```
POST /api/v1/chats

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