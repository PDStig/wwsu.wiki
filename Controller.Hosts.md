## Hosts
Hosts endpoints regard the clients authorized to use and connect to the WWSU server.

### /hosts/edit
Edit a host and their options.
 - A request to edit a host will be blocked if the provided admin or authorized parameter is false, and there are 1 or less authorized admin hosts. This is to prevent accidental lockout from the system.
 - A request to edit a host will be blocked if silenceDetection parameter is true, and a different host already has this true. This is to prevent silence detection conflicts.
 - A request to edit a host will be blocked if recordAudio parameter is true, and a different host already has this true. This is to prevent audio recording conflicts.
 - Modifying the "host" (host name) is not implemented; this should never change as it is based off of the client / device and not something configured.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; ID of the host record to edit.) |
| friendlyname | string (optional; if provided, the friendly name of this host will be modified to what is provided.) |
| authorized | boolean (optional; if provided, whether or not the host is authorized (receives a token for restricted endpoints) will be changed to this. If false, and 1 or less authorized admin hosts exist, the edit request will be denied to prevent accidental lockout.) |
| admin | boolean (optional; if provided, whether or not the host is an admin (should have access to admin settings in DJ Controls) will be changed to this. If false, and 1 or less authorized admin hosts exist, the edit request will be denied to prevent accidental lockout.) |
| lockToDJ | number (optional; if provided, the host will be locked to the provided DJ ID. To be locked means this host can only start remote broadcasts, and only when the specified DJ is scheduled to do a remote. In addition, several other functions, such as sending messages to web visitors, will be rejected unless the specified DJ is on the air. Specifying null means the host will not be locked to any DJ and can start any kind of broadcast at any time. Specifying something like -1 prevents the host from ever doing these functions.) |
| makeCalls | boolean (optional; if provided, whether or not the host should be allowed to make audio calls to other hosts (DJ Controls only) will be changed to this.) |
| answerCalls | boolean (optional; if provided, whether or not this host should accept and answer incoming audio calls (DJ Controls only) will be changed to this.) |
| silenceDetection | boolean (optional; if provided, whether or not this host should be in charge of silence detection will be changed to this. If trying to change to true, and another host already has this true, the request will be denied to prevent silence detection conflicts.) |
| recordAudio | boolean (optional; if provided, whether or not this host should be in charge of recording OnAir programming will be changed to this. If trying to change to true, and another host already has this true, the request will be denied to prevent audio recording conflicts.) |
| requests | boolean (optional; if provided, whether or not this host should be notified of new track requests, even if this host did not start the current broadcast, will be changed to this.) |
| emergencies | boolean (optional; if provided, whether or not this host should be notified of system problems will be changed to this.) |
| accountability | boolean (optional; if provided, whether or not this host should be notified of DJ/director matters will be changed to this.) |
| webmessages | boolean (optional; if provided, whether or not this host should be notified of messages sent from the web / mobile app, even if this host did not start the current broadcast, will be changed to this.) |
#### Response 200 OK
#### Response 409 Conflict (This is thrown when the request was blocked to prevent accidental lockout)

### /hosts/get
Retrieve information about a host. 
 - This endpoint supports sockets, uses the "hosts" event, and returns data in the structure defined in the websockets section. A request will only be subscribed if the provided host is an authorized admin.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| host | string (required; name of the host to retrieve or create.) |
#### Response 200
        {
            "createdAt": "2018-05-03T23:18:41.089Z",
            "updatedAt": "2018-05-03T23:18:41.089Z",
            "ID": 1,
            "host": "abunchofstuff", // Host fingerprint of the host computer
            "friendlyname": "OnAir Computer", // Friendly name to use for labels
            "authorized": false, // If false, this host is not authorized to use any of the endpoints in the API requiring authorization
            "admin": true, // If true, this client is an administrator and should have access to options in DJ Controls
            "lockToDJ": null, // If a number is provided, this host can only start remote broadcasts and only when the specified DJ ID is scheduled to do a remote broadcast. If null, this host is not locked to any DJ.
            "makeCalls": true, // If true, this client should be allowed to make audio calls to other clients (Client manages audio calls themselves, not the server)
            "answerCalls": true, // If true, this client should accept and answer incoming audio calls (Client manages audio calls themselves, not the server)
            "silenceDetection": true, // If true, this client should be in charge of detecting and reporting silence (Client manages silence detection itself, not the server)
            "recordAudio": true, // If true, this client should be in charge of recording OnAir programming (Client manages audio recording itself, not the server)
            "requests": true, // If true, this client should notify of track requests even when this host was not used to go live (Client manages the actual notifications, not the server)
            "emergencies": false, // If true, this client should notify of reported technical issues (Client manages the actual notifications, not the server)
            "accountability": false, // If true, this client should notify of DJ/director matters, such as absences, changed hours, cancellations, and failed top-of-hour ID breaks. (Client manages the actual notifications, not the server)
            "webmessages": true, // If true, this client should notify of messages sent by public clients, even when this host was not used to go live (Client manages the actual notifications, not the server)
            "otherHosts": [], // If this host is an authorized admin, an array of all the hosts in the database will be provided for administration purposes. Otherwise, this property will not exist.
        }
#### Response 404 Not Found

### /hosts/remove
Removes a host from the database.
 - A request to remove a host will be blocked if the host to remove is the only authorized admin host in the system. This is to prevent accidental lockout from the system.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the host to remove.) |
#### Response 200 OK
#### Response 409 Conflict (This is thrown when the request was blocked to prevent accidental lockout)