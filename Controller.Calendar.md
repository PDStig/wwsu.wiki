## Calendar
Calendar endpoints regard the Google Calendar events of WWSU Radio (such as show and genre schedules / programming).

### /calendar/get
Get an array of events for the next 28 days, in no particular order (client will need to do their own sorting).
 - This endpoint supports sockets, uses the "calendar" event, and returns data in the structure defined in the websockets section.
#### Response 200
        [
            {
                "createdAt": "2018-05-15T22:31:34.381Z",
                "updatedAt": "2018-05-15T22:31:34.381Z",
                "ID": 1,
                "unique": "578vfod7icjde4ikdbmtii9ren_20180516T080000Z", // Unique event ID as provided by Google Calendar
                "active": 1, // -1 means the event was cancelled, 0 means the event expired, 1 means the event is scheduled / active.
                "title": "Genre: New Rock", // Title of the event
                "description": "", // Description of the event, if provided (HTML is stripped from the Google Calendar API field)
                "color": "#5484ed", // Hexadecimal color representing this event
                "allDay": false, // True if this is an all day event
                "start": "2018-05-16T04:00:00-04:00", // ISO string of the event start time
                "end": "2018-05-16T08:00:00-04:00", // ISO string of the event end time
                "verify": "Valid", // Verification status: Manual (event is not recognized by the system as a trigger), Valid (properly formatted event recognized by the system), Check (Event is valid but may require attention), Invalid (event will not work)
                "verifyMessage": "", // Additional information regarding the verification status
                "verifyTitleHTML": "<span style=\"background: rgba(0, 0, 255, 0.2);\">Genre</span>: <span style=\"background: rgba(0, 255, 0, 0.2);\">New Rock</span>", // HTML formatted title for the calendar/verify page.
            },
            ...
        ]

### /calendar/remove
Remove an event for the calendar; should only be used to remove cancellations. If you remove a record that still exists on Google Calendar, the system might add it back.
 - **Requires auth/director authorization**
 - **Requests must originate from a websocket**
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the record to remove.) |
#### Response 200 OK