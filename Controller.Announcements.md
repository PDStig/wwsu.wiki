## Announcements
Announcements endpoints regard the internal announcements system at WWSU. The announcements system allows WWSU to display announcements in various areas, such as DJ Controls, display signs, website, and the timesheet computer.

### /announcements/add-problem
Report a problem to WWSU, which adds a djcontrols announcement.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| information | string (required; information pertaining to the issue) |
#### Response 200 OK

### /announcements/add
Adds an announcement into the system.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| type | string (required; the type of announcement, which often dictates what should display the announcement) |
| level | string (required; Severity level. Must be in: ["danger", "warning", "info", "trivial"]) |
| title | string (required; the short and concise title/header for this announcement) |
| announcement | string (required; The announcement text. HTML is allowed, but subject to server-side filtering.) |
| displayTime | number (optional; the number of seconds this announcement should display for on applicable devices, such as display signs and the web. Must be between 5 and 60. Defaults to 15.) |
| starts | string (optional; the ISO moment.js compatible time that the announcement starts. Defaults to now.) |
| expires | string (optional; the ISO moment.js compatible time that the announcement expires. Defaults to the year 3000.) |
#### Response 200 OK

### /announcements/edit
Edits an existing announcement.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the announcement to edit) |
| type | string (optional, but edits original value if provided; the type of announcement, which often dictates what should display the announcement) |
| level | string (optional, but edits original value when provided; Severity level. Must be in: ["danger", "warning", "info", "trivial"]) |
| title | string (optional, but edits the original title for the announcement) |
| announcement | string (optional, but edits original value if provided; The announcement text) |
| displayTime | number (optional, but edits original value if provided; the number of seconds this announcement should display for on applicable devices, such as display signs and the web. Must be between 5 and 60 if specified.) |
| starts | string (optional, but edits original value if provided; the ISO moment.js compatible time that the announcement starts.) |
| expires | string (optional, but edits original value if provided; the ISO moment.js compatible time that the announcement expires.) |
#### Response 200 OK

### /announcements/get
Get an array of announcements for the provided type.
 - This endpoint supports sockets, uses the "announcements" event, and returns data in the structure defined in the websockets section. Only data pertaining to the provided type is returned in sockets.
 - **NOTE**: Clients are expected to do their own processing of starts and expires time; system returns all applicable announcements regardless whether or not they have expired or become active yet.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| type | string (required; return announcements of the provided type, both in the request and in the subscribed websocket) |
| ID | number (optional; the ID of the announcement to return) |
#### Response 200
        [
            {
                "createdAt": "2018-05-15T22:31:34.381Z",
                "updatedAt": "2018-05-15T22:31:34.381Z",
                "ID": 1,
                "type": "display-public", // This announcement is applicable to the provided type. Examples: display-public, display-internal, djcontrols, website.
                "level": "info", // Severity level. Will be one of: ["danger", "warning", "info", "trivial"].
                "title": "Men's Basketball", // The title/header of the announcement
                "announcement": "Do not forget to do your air checks. They are due August 3.", // The announcement text or HTML
                "displayTime": 15, // The number of seconds this announcement should display on applicable devices
                "starts": "2018-05-15T22:31:34.381Z", // ISO string of when the announcement begins.
                "expires": "2018-08-3T22:31:34.381Z" // ISO string of when the announcement expires.
            },
            ...
        ]

### /announcements/remove
Removes an announcement.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the announcement to remove.) |
#### Response 200