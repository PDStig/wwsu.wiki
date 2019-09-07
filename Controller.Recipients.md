## Recipients
These endpoints regard the recipients and clients that may send or receive messages.

### /recipients/add-computers
DJ Controls clients should use this endpoint to register themselves as online.
 - Clients should call this endpoint after every re-connection as well, since recipients are erased when the server restarts.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200
        {
            "host": "computer-InoNa3N", // The host name as-is used in messages and recipients. This may differ from the host used for auth/host because we do not want to expose the real host used in auth/host for obvious security reasons.
            "label": "Nickname", // The nickname of the client as we have it in records at this time.
            "alreadyConnected": false // If true, another device is already connected via websockets from the same host. Additional connections are still allowed, but it is discouraged for more than one DJ Controls to be connected due to conflicts with SkywayJS.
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
            "host": "display-public", // The host name as-is used in messages and recipients.
            "label": "Display Public", // The nickname of the client as we have it in records at this time.
            "alreadyConnected": false // If true, another device is already connected via websockets from the same host. For display signs, you do not need to do anything regarding this property.
        }

### /recipients/add-web
Public clients should use this endpoint prior to using any messages endpoints to register themselves as online.
 - Clients should call this endpoint after every re-connection as well, since recipients are erased when the server restarts.
 - **Request must originate from a websocket**.
#### Response 200
        {
            "host": "website-3NUbziN", // The host name as-is used in messages and recipients.
            "label": "Web (Thomas)", // The nickname of the client as we have it in records at this time. The server will remember nicknames of web hosts for up to 4 hours since last connection.
            "alreadyConnected": false // If true, another device is already connected via websockets from the same host.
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
            "hostID": null, // If this recipient also exists in the Hosts model (such as a DJ Controls), this is the ID of the host this recipient reflects.
            "host": "website-Z1WIC3b", // An alphnumeric ID of the recipient
            "device": "9101465e-48f4-11e9-8646-d663bd873d93", // If this recipient is a mobile device using the WWSU app, or if the device is a web browser and authorized OneSignal notifications, device will contain their OneSignal player UUID. Otherwise, this will be null.
            "group": "website", // Each recipient can be grouped together by the group
            "label": "Web (The Elegant Ship)", // A human friendly label for the recipient
            "status": 0, // 1 = not used, 2 = yellow (online), used by the computers and display groups, 3 = unused, 4 = unused, 5 = green (online), used by public clients, 0 = gray (offline / none)
            "peer": null, // If this recipient called recipients/register-peer with a peer ID, this is their peer ID. This is used for SkywayJS / remote audio calling.
            "makeCalls": false, // If true, this recipient is allowed to start remote broadcasts.
            "answerCalls": false, // If true, this recipient is allowed to accept audio calls to broadcast over the air for remote broadcasts.
            "time": "2018-05-15T22:31:34.381Z" // ISO string of the last time the recipient had a change in status.
        },
        ...
    ]

### /recipients/register-peer
Registers a SkywayJS ID with a recipient for use in DJ Controls audio calling.
 - Clients should call this endpoint whenever a SkywayJS connection is established or disconnected.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| peer | string (required; the ID of the SkywayJS connection for this recipient. Use null if the peer was disconnected.) |
#### Response 200 OK