## Discipline
The discipline endpoints regard moderation for public clients (website and app users).

### /discipline/add
Discipline someone who is using the API.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Request
|key|criteria|
|--|--|
| active | Boolean (optional; whether or not the discipline should apply when issued. Defaults to true.) |
| IP | string (required; the IP address or unique host ID of the device to apply discipline to.) |
| action | string (required; the type of discipline to issue. Must be dayban (24-hour ban), permaban (banned until the record is removed or marked inactive), or showban (will be marked inactive when the current/next show ends).) |
| message | string (optional; the reason for issuing the discipline.) |
#### Response 200 OK

### /discipline/edit
Edit a discipline entry.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
|key|criteria|
|--|--|
| ID | number (required; the ID of the discipline entry to edit.) |
| active | Boolean (optional; if provided, will change the active status of the discipline to what is specified.) |
| IP | string (optional; if provided, will change the IP address / unique host ID of the discipline record to what is provided.) |
| action | string (optional; if provided, will change the type of ban to this. Must be dayban, permaban, or showban.) |
| message | string (optional; change the reason for the ban to this.) |
#### Response 200 OK

### /discipline/get
Get discipline entries that are in the system.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - This endpoint supports sockets, uses the "discipline" event, and returns data in the structure defined in the websockets section.
#### Response 200
        [
            {
                "createdAt": "2018-05-29T18:13:01.763Z", // Date/time the discipline was created. dayban utilizes this.
                "updatedAt": "2018-05-29T18:13:01.763Z", // Date/time the record was last updated
                "ID": 1, // The ID of the discipline record
                "active": false, // Boolean indicating if this discipline is currently being applied
                "IP": "nfjf93n", // Either the IP address or the unique host ID of the offending device being disciplined
                "action": "dayban", // Either dayban (ban until 25 hours after createdAt), permaban (ban until record is removed or inactive), or showban (ban until the current broadcast ends, to which the discipline will then be marked inactive)
                "message": "Telling George Carlin to go f*** himself" // Reason for the discipline
            }
            ...
        ]

### /discipline/remove
Completely remove a discipline record from the system.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
|key|criteria|
|--|--|
| ID | number (required; the ID of the discipline entry to remove.) |
#### Response 200 OK
#### Response 500