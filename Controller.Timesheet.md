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
| time_in | string (required; a moment.js valid timestamp indicating when the director clocked in) |
| time_out | string (a moment.js valid timestamp indicating when the director clocked out. Use null if the director has not clocked out yet. Defaults to null.) |
| approved | boolean (required; true if this timesheet entry has been approved, false if it is flagged.) |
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
                "approved": true // True if this timesheet does not require admin approval. Will also be true (but time_in and time_out will be null) for canceled hours.
            },
            ...
        ]
**Clients should consider the following about each timesheet based off of the following criteria:**
 - If time_in is not null but time_out is null, the director is still clocked in.
 - If scheduled_in, scheduled_out, time_in, and time_out are not null, and approved is true... this was an approved timesheet that fell within scheduled office hours.
 - If scheduled_in, scheduled_out, time_in, and time_out are not null, and approved is false... this was a timesheet that fell within scheduled hours, but needs approved.
 - If scheduled_in and scheduled_out are not null, but time_in and time_out are null, and approved is true... this is NOT a timesheet record but rather the director canceled their office hours.
 - If scheduled_in and scheduled_out are not null, but time_in and time_out are null, and approved is false... this is NOT a timesheet record but rather the director failed to do office hours as scheduled.
 - If scheduled_in and scheduled_out are null, but time_in is not null, then the director clocked in for unscheduled hours.

### /timesheet/view
Access the timesheet web interface.
#### Request
#### Response 200 (text/html)