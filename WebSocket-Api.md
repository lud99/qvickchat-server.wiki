## Basics
Every message is sent in this style 
```
{
    type: "new-message",
    authorization: <sessionid>,
    data: { ... }
}
```
And received like this (messages sent without the client invoking them understandably has no ```originalMessage``` property)
```
{
    "type": "new-message",
    "success": true,
    "originalMessage": {
        "type": "new-message",
        "data": {
            "chatName": "din-mamma",
            "text": "abc123"
        }
    },
    "data": { ... }
}
```

## Authentication
Similar to the Rest Api, you need to send the sessionid authentication. Firstly, it is required that you are logged in and have received a sessionid cookie ([See the Rest Api for how to aquire it](https://github.com/lud99/qvickchat-server/wiki/Rest-Api)). 
It is required that the authentication is present in every protected request.

Websockets doesn't support sending a cookie with the initial connection request and the cookie is inaccessible with JavaScript in production, so a problem arises. 

The solution to this is to send a ```GET```request to ```/api/v1/session``` with ```withCredentials``` set to ```true```. The response contains information about the current session, such as the sessionid, which can be used to authenticate the WebSocket messages.

~~It is not required to send the authentication for every request, but rather only the initial ones, such as the ```join-chat``` message. That is because it is stored on the server in the client object corresponding to the connection.~~

## Messages

### Joins a chat room (protected)
```
Send
{
    type: "join-chat",
    authorization: <sessionid>,
    data: { name: String }
}

Received
{
    "type": "join-chat",
    "success": true,
    "originalMessage": { ... },
    "data": {
        "chat": {
        "messages": [ ... ],
        "connectedUsers": [
            {
                "username": "BigBear",
                "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
                "_id": "5f32c53f50dad7144cae28c8",
                "createdAt": "2020-08-11T16:20:15.605Z"
            }
        ],
        "_id": "5f32c6968836f30464c8d7c9",
        "name": "din-mamma",
        "createdBy": {
            "username": "BigBear",
            "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
            "_id": "5f32c53f50dad7144cae28c8",
            "createdAt": "2020-08-11T16:20:15.605Z"
        },
        "createdAt": "2020-08-11T16:25:58.626Z",
        "__v": 51
    }
    }
}
```

## Session Broadcast
A session brodcast is sent out to all the connected clients whenever someone joins, leaves or other important changes.
The ```me``` property is data about the client receiving the message

```
Received
{
    "type": "session-broadcast",
    "data": {
        "name": "din-mamma",
        "me": {
            "username": "BigBear",
            "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
            "_id": "5f32c53f50dad7144cae28c8",
            "createdAt": "2020-08-11T16:20:15.605Z"
        },
        "users": [
            {
                "username": "BigBear",
                "image": "https://upload.wikimedia.org/wikipedia/commons/7/71/2010-kodiak-bear-1.jpg",
                "_id": "5f32c53f50dad7144cae28c8",
                "createdAt": "2020-08-11T16:20:15.605Z"
            }
        ]
    }
}
```

## New chat (protected)
```
Send
{
    type: "new-chat",
    authorization: <sessionid>,
    data: { name: String }
}

Received
{
    "type": "new-chat",
    "success": true,
    "originalMessage": { ... },
    "data": { <same as Rest Api> }
}
```

## New message(protected)
```
Send
{
    type: "new-message",
    authorization: <sessionid>,
    data: { chatName: String, text: String }
}

Received
{
    "type": "new-message",
    "success": true,
    "originalMessage": { ... },
    "data": { <same as Rest Api> }
}
```
