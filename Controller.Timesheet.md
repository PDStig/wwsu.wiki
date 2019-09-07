## Timesheet
Timesheet endpoints regard the internal timesheet and clock in/out system for WWSU directors.

### /timesheet/add
Add a timesheet entry into the system.
 - If the director is present, the add entry will be a clock-out entry. If the director is not present, the add entry will be a clock-in entry. 
 - Do not use this endpoint for editing; use the edit endpoint for editing entries.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| timestamp | string (required; a timestamp indicating the time this director clocked in/out. Must be valid by moment.js.) |
#### Response 200 OK
#### Response 404

### /timesheet/edit
Edit a specific timesheet entry.
 - **Requires auth/admin-director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the timesheet entry to be edited) |
| timeIn | string (required; a moment.js valid timestamp indicating when the director clocked in) |
| timeOut | string (a moment.js valid timestamp indicating when the director clocked out. Use null if the director has not clocked out yet. Defaults to null.) |
| approved | number (required; -1 = absent hours, 0 = not approved timesheet, 1 = approved timesheet / scheduled hours, 2 = cancelled hours) |
#### Response 200 OK
#### Response 403
#### Response 404

### /timesheet/get
Return an array of timesheet entries for the week.
 - This endpoint supports sockets, uses the "timesheet" event, and returns data in the structure defined in the websockets section. Socket is only subscribed to if parameter date is not provided in the request.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| date | string (optional; a moment.js parsable date that falls within the week to get timesheet entries. Will return entries from 12am that past sunday, to 12am the next sunday. Defaults to now.) |
#### Response 200
        [
            {
                "createdAt": "2018-05-29T18:13:01.763Z",
                "updatedAt": "2018-05-29T18:13:01.763Z",
                "ID": 7,
                "unique", "gergh4y4rth536", // If this timesheet record correlates with a Google Calendar scheduled office hours event, this will contain the google calendar event ID.
                "name": "George Carlin", // The name of the director which this record applies
                "scheduled_in": "2018-05-29T18:00:00Z", // An ISO string containing when the director was scheduled to clock in, or null if this was an unscheduled record.
                "scheduled_out": "2018-05-29T20:00:00Z", // An ISO string containing when the director was scheduled to clock out, or null if this was an unscheduled record.
                "time_in": "2018-05-29T18:13:01.763Z", // An ISO string containing when the director clocked in, or null if the director did not clock in.
                "time_out": null, // An ISO string containing when the director clocked out, or null if the director did not clock out yet.
                "approved": 1 // -1 = absent hours, 0 = not approved timesheet, 1 = approved timesheet / scheduled hours, 2 = cancelled hours
            },
            ...
        ]

### /timesheet/view
Access the timesheet web interface.
#### Request
#### Response 200 (text/html)