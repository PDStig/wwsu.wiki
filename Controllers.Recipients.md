## Recipients
These endpoints regard the recipients and clients that may send or receive messages.

### /recipients/add-computers
DJ Controls clients should use this endpoint to register themselves as online.
 - Clients should call this endpoint after every re-connection as well, since recipients are erased when the server restarts.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200
        {
            "label": "Nickname" // The nickname of the client as we have it in records at this time.
        }

### /recipients/add-display
WWSU Display Signs should use this endpoint to register themselves as online.
 - Clients should call this endpoint after every re-connection since recipients are erased when the server restarts.
 - This will also subscribe the socket to the "messages" event to receive messages to be displayed on the display sign, as well as the "display-refresh" event which the display sign should restart itself when called.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| host | string (required; the host name of the display sign) |
#### Response 200
        {
            "label": "Nickname" // The nickname of the client as we have it in records at this time.
        }

### /recipients/add-web
Public clients should use this endpoint prior to using any messages endpoints to register themselves as online.
 - Clients should call this endpoint after every re-connection as well, since recipients are erased when the server restarts.
 - **Request must originate from a websocket**.
#### Response 200
        {
            "label": "Nickname" // The nickname of the client as we have it in records at this time.
        }

### /recipients/edit-web
Public clients wishing to change their nickname should call this endpoint.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| label | string (required; the nickname to use for this client) |
#### Response 200 OK

### /recipients/get
Retrieve an array of recipients that can receive and send messages.
 - This endpoint supports sockets, returns data in the structure defined in the websockets section, and uses the "recipients" event.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200
    [
        {
            "createdAt": "2018-05-15T22:31:34.381Z",
            "updatedAt": "2018-05-15T22:31:34.381Z",
            "ID": 1,
            "host": "emergency", // An alphnumeric ID of the recipient
            "device": "9101465e-48f4-11e9-8646-d663bd873d93", // If this recipient is a mobile device using the WWSU app, device will contain their OneSignal player UUID. Otherwise, this will be null.
            "group": "system", // Each recipient can be grouped together by the group
            "label": "Technical Issues", // A human friendly label for the recipient
            "status": 1, // 1 = not used, 2 = yellow (online), used by the computers and display groups, 3 = unused, 4 = unused, 5 = green (online), used by public clients, 0 = gray (offline / none)
            "time": "2018-05-15T22:31:34.381Z" // ISO string of the last time the recipient had a change in status.
        },
        ...
    ]

### /recipients/register-peer
Registers a PeerJS ID with a recipient for use in DJ Controls audio calling.
 - Clients should call this endpoint whenever a PeerJS connection is established or disconnected.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| peer | string (required; the ID of the PeerJS connection for this recipient. Use null if the peer was disconnected.) |
#### Response 200 OK