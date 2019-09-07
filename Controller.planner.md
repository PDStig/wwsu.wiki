## Planner
Planner endpoints regard the show schedule generator, which helps WWSU directors quickly create weekly show schedules every semester.

### /planner/add-calendar
Add all of the shows and prerecords that currently exist on the Google sails.models.calendar in the next 7 days into the schedule generator, and include their scheduled time as the final time.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 (see planner/get response 200)

### /planner/add
Add a show into the schedule / planner system.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| dj | string (required; the name of the DJ.) |
| show | string (required; the name of the show.) |
| priority | number (required; the priority of this show; the higher the priority, the earlier it will be scheduled and thus the more likely a more preferred show time will be given, relative to shows with lower priorities. Accepted range is between 0 and 1000.) |
| proposal | JSON Array (required; an array of proposed show times for this show. The most preferred show times should come earlier in the array. The array must include objects in this format: {start: number (show start time, represented as minutes from 12AM Sunday), end: number (show end time, represented as minutes from 12AM Sunday)}. An empty array can be submitted to indicate no preferred show times.) |
| actual | JSON Object (optional; if you want to immediately set a scheduled show time for this show, provide it here. Object must be in the format {start: number (show start time, represented as minutes from 12AM Sunday), end: number (show end time, represented as minutes from 12AM Sunday)}. Warning! The system does not check for conflicts with other scheduled events when manually specifying "actual" scheduled times; for conflict checking, use "proposal" and then generate a schedule.) |
#### Response 200 OK

### /planner/clear-all
Changes the "actual" property of all shows to an empty object. This means no shows are scheduled and are subject to re-scheduling through the generator.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 OK

### /planner/edit
Edit a show in the planner system.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the planner record to edit.) |
| dj | string (optional; the new name of the DJ.) |
| show | string (optional; the new name of the show.) |
| priority | number (optional; the new priority of this show; the higher the priority, the earlier it will be scheduled and thus the more likely a more preferred show time will be given, relative to shows with lower priorities. Accepted range is between 0 and 1000.) |
| proposal | JSON Array (optional; an array of new proposed show times for this show (replaces the previous array saved for the show). The most preferred show times should come earlier in the array. The array must include objects in this format: {start: number (show start time, represented as minutes from 12AM Sunday), end: number (show end time, represented as minutes from 12AM Sunday)}. An empty array can be submitted to indicate no preferred show times.) |
| actual | JSON Object (optional; if you want to immediately set a scheduled show time for this show, provide it here. Object must be in the format {start: number (show start time, represented as minutes from 12AM Sunday), end: number (show end time, represented as minutes from 12AM Sunday)}. Warning! The system does not check for conflicts with other scheduled events when manually specifying "actual" scheduled times; for conflict checking, use "proposal" and then generate a schedule.) |
#### Response 200 OK

### /planner/get
Get all of the shows in the planner system.
 - This endpoint supports sockets, uses the "planner" event, and returns data in the structure defined in the websockets section.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 (array of all the items currently in the planner)
    [
        {
            "createdAt": "2018-05-03T23:18:41.089Z",
            "updatedAt": "2018-05-03T23:18:41.089Z",
            "ID": 1,
            "dj": "DJ Savage Sammie", // Name of the DJ for this show record
            "show": "The CrayRaiderTalk", // Name of the show
            "priority": 6, // Higher priority shows get first picks for show time in the generator, relative to other lower priority shows.
            "proposal": [ // Array of preferred / proposed show times by the DJ. Array could be empty. It is considered that items first in the array are more preferred show times than items later in the array.
                {
                    "start": 7800, // Proposed start time, represented as number of minutes from 12AM Sunday
                    "end": 7920 // Proposed end time, represented as number of minutes from 12AM Sunday
                },
                ...
            ],
            "actual": { // If a final show time was set for this show, it will be specified in this object. Otherwise, this object will have no properties.
                "start": 7800, // Start time, represented as minutes from 12AM Sunday
                "end": 7920, // End time, represented as minutes from 12AM Sunday
            }
        },
        ...
    ]

### /planner/remove-all
Irreversibly removes all entries in the planner system.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 OK

### /planner/remove
Removes a single entry in the planner system.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the planner record to edit.) |
#### Response 200 OK

### /planner/schedule
Generates a schedule for all planner entries with an empty "actual" object by using their "proposal" objects and detecting conflicts between events with "actual" already set.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 (note: The request intentionally delays 3 seconds before a response is given)
    {
        "schedule": [], // Array of all the entries in the planner system with their new "actual" values. See planner/get for format. NOTE: This array also includes entries that could not be scheduled. Use the "failed" property below if you only want entries that could not be scheduled.
        "failed": [] // Array of all the entries in the planner system that could not be scheduled. The reason they could not be scheduled exists as a string in the additional "badReason" property for each record. See planner/get for format.
    }