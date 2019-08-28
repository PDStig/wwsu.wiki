## Directors
The Directors endpoints manage the directors in the WWSU system.

### /directors/add
Add a new director into the WWSU system.
 - **Requires auth/admin-director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| name | string (required; the name of the director) |
| login | string (required; the password used for this director) |
| admin | boolean (optional; whether or not this director is an administrator. Defaults to false.) |
| assistant | boolean (optional; whether or not this director is an assistant director (false is a main director). Defaults to false.) |
| position | string (required; The name of the position this director works for (eg. "General manager"). |
#### Response 200 OK

### /directors/edit
Edits the details of an existing director.
 - A request to edit a director will be rejected if provided admin parameter is false, and there are one or less admin directors in the system. This is to prevent accidental lockout.
 - **Requires auth/admin-director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the director to edit) |
| name | string (optional; if provided, the name of the director will be changed to this.) |
| login | string (optional; if provided, the login/password of the director will be changed to this.) |
| admin | boolean (optional; if provided, the admin status of the director will be changed to this.) |
| assistant | boolean (optional; if provided, the assistant status of the director will be changed to this.) |
| position | string (optional; if provided, the position of the director will be changed to this.) |
#### Response 200 OK

### /directors/get-hours
Get an array of office hours for WWSU directors for the next 28 days.
 - This endpoint supports sockets, uses the "directorhours" event, and returns data in the structure defined in the websockets section.
#### Response 200
        [
            {
                "createdAt": "2018-05-15T22:31:34.381Z",
                "updatedAt": "2018-05-15T22:31:34.381Z",
                "ID": 1,
                "unique": "578vfod7icjde4ikdbmtii9ren_20180516T080000Z", // Unique event ID as provided by Google Calendar
                "active": 1, // 2 = Active but updated hours, 1 = active hours, 0 = passed hours, -1 = canceled hours.
                "director": "Benjamin Rozzell V", // The name of the director that this office hour entry applies to
                "start": "2018-05-16T04:00:00-04:00", // ISO string of the event start time
                "end": "2018-05-16T08:00:00-04:00", // ISO string of the event end time
            },
            ...
        ]

### /directors/get
Get an array of directors in the system.
 - This endpoint supports sockets, uses the "directors" event, and returns data in the structure defined in the websockets section.
#### Request
| key | criteria |
|--|--|
| name | string (optional; return only the director with this name.) |
#### Response 200
        [
            {
                "createdAt": "2018-05-15T22:31:34.381Z",
                "updatedAt": "2018-05-15T22:31:34.381Z",
                "ID": 1,
                "name": "George Carlin", // Full name of the director
                "admin": true, // True if this is a super director / admin
                "assistant": false, // True if this is a non-paid assistant director / intern
                "avatar": "U00912188.jpg", // Path to the avatar for this director, relative to assets/images/avatars/
                "position": "Seven Dirty Words Manager", // The director's position with WWSU
                "present": false, // True if the director is currently clocked in to WWSU
                "since": "2018-05-15T22:31:34.381Z" // ISO stamp indicating when the director last clocked in or clocked out
            },
            ...
        ]
#### Response 404

### /directors/remove-hours
Remove an event for the director hours calendar; should only be used to remove cancellations.
 - **Requires auth/director authorization**
 - **Request must originate from a websocket**
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the hour record to remove.) |
#### Response 200 OK

### /directors/remove
Removes a director from the system.
 - **Requires auth/admin-director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the director to remove.) |
#### Response 200 OK