## DJs
The DJs endpoint regards the DJs in the WWSU Radio system.

### /djs/add
Add a new DJ to the system.
 - **NOTE:** DJs who air a show who are not already in the system will be added automatically. However, they will not have a login.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| name | string (required; the name of the DJ to add) |
| login | string (optional; the login/password this DJ will use for DJ related settings. If null / not provided, the DJ will not be able to manage their own DJ settings.) |
#### Response 200 OK

### /djs/edit
Edits a DJ in the system.
 - **NOTE:** If you provide the name of a DJ that already exists as the name parameter, this DJ and their logs/XP/remotes will be merged into the other DJ.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the DJ ID to edit) |
| name | string (optional; the new name for this DJ) |
| login | string (optional; the new login/password for this DJ) |
#### Response 200 OK

### /djs/get
Get an array of DJs that are in the system.
 - This endpoint supports sockets, uses the "djs" event, and returns data in the structure defined in the websockets section.
 - **Request must originate from a websocket**.
#### Response 200
        [
            {
                "createdAt": "2018-05-29T18:13:01.763Z",
                "updatedAt": "2018-05-29T18:13:01.763Z",
                "ID": 7,
                "name": "George Carlin", // The name of the DJ
            },
            ...
        ]

### /djs/remove
Removes a DJ from the system.
 - **NOTE:** Removing a DJ will delete all of their XP/remote/notes and disassociate them from all show logs. However, show logs will still remain in the system.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the DJ to remove) |
#### Response 200 OK