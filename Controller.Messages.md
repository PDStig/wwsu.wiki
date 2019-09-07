## Messages
Messages endpoints regard the internal WWSU messaging and chat system.

### /messages/get-web
Retrieve a list of messages sent within the last hour applicable to web and mobile users.
 - **NOTE:** new clients should call recipients/add-web in order to show up as online to other clients and to receive any stored nicknames for this client as response.label.
 - This endpoint supports sockets. When called by a socket, the client will be subscribed to multiple events:
 - - The "messages" event receives new/updated/deleted messages using the structure defined in the websockets section.
 - - The "discipline" event receives data when discipline has been issued to the client. The data received is `{"discipline": "A message regarding the discipline issued"}`. When discipline is issued, several endpoints will respond with a 403 until the discipline expires.
 - **Request must originate from a websocket**.
#### Response 200
        [
            {
                "createdAt": "2018-05-03T23:18:41.089Z",
                "updatedAt": "2018-05-03T23:18:41.089Z",
                "ID": 1,
                "status": "active", // "active" for valid messages, "deleted" for messages that were deleted.
                "from": "me", // Host of the sender of this message. Messages from other web/mobile clients will begin with "website-"
                "from_friendly": "Me", // Friendly label for the sender.
                "to": "website", // Host of the recipient. "website" = all web/mobile clients, "website-(hostid)" = specific web/mobile client, "DJ" = Public message to the DJ viewable by all public clients, "DJ-private" = Private message to the DJ
                "to_friendly": "You too", // Friendly label of the recipient.
                "message": "hi" // The message. Could contain HTML.
            },
            ...
        ]

### /messages/get
Retrieve an array of messages sent within the last hour. Used by internal WWSU applications.
 - This endpoint supports sockets, uses the "messages" event, and returns data in the structure defined in the websockets section.
 - **NOTE:** new clients should call recipients/add-* in order to show up as online / accepting messages to other clients.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200
        [
            {
                "createdAt": "2018-05-03T23:18:41.089Z",
                "updatedAt": "2018-05-03T23:18:41.089Z",
                "ID": 1,
                "status": "active", // Only active-status messages are returned
                "from": "Me", // Host who sent the message
                "from_friendly": "Me", // Human friendly name of the host who sent the message
                "to": "You", // Host which is directed at by the message.
                "to_friendly": "You too", // Human friendly name of the host which is directed at by the message
                "message": "hi" // The message
            },
            ...
        ]

### /messages/remove
"Removes" a message (the message is actually marked as status "deleted" but is not actually removed from the database).
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the message to be removed.) |
#### Response 200 OK

### /messages/send-web
Sends a message. This is used by public web and mobile clients.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| message | string (required; the message to send) |
| private | boolean (required; true if this message is only for the DJ and not for other public clients) |
| nickname | string (optional; A human friendly name for the client) |
#### Response 200 OK

### /messages/send
Sends a message. This is used by internal WWSU clients.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if "to" is "website" or website-*, the host making this request has lockToDJ set, and the  DJ is not on the air**.
#### Request
| key | criteria |
|--|--|
| to | string (required; host ID of the client which is targeted by the message) |
| to_friendly | string (required; The human friendly label of the client which is targeted by the message) |
| message | string (required; the message to send) |
#### Response 200 OK