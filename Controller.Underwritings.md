## Underwritings
These endpoints regard the underwriting scheduling system.

### /underwritings/add
Add a new underwriting into the system.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| name | string (required; A name for this underwriting, used in menus and in the status system when explaining that an underwriting is way behind schedule. Try to avoid using duplicate names.) |
| trackID | number (required; the ID of the Song that this underwriting entry relates.) |
| mode | JSON Object (required; information about the type and schedule of underwriting. See "Mode object format".) |
#### Response 200 OK

### /underwritings/edit
Add a new underwriting into the system.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the underwriting entry to edit.) |
| name | string (optional; A new name for this underwriting, used in menus and in the status system when explaining that an underwriting is way behind schedule. Try to avoid using duplicate names.) |
| trackID | number (optional; the new ID of the Song in RadioDJ that this underwriting entry relates.) |
| mode | JSON Object (optional; new information about the type and schedule of underwriting. See "Mode object format".) |
#### Response 200 OK

### /underwritings/get
Get an array of underwritings in the system.
 - This endpoint supports sockets, uses the "underwritings" event, and returns data in the structure defined in the websockets section.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200
    [
        {
            "createdAt":"2019-06-25T19:21:00.000Z",
            "updatedAt":"2019-08-22T06:28:40.000Z",
            "ID":17,
            "name":"Air Force Concert", // Name of the underwriting
            "trackID":81093, // ID of the Song in RadioDJ
            "mode":{ // Information about how to schedule this underwriting. See "Mode object format".
            }
        },
        ...
    ]

### Mode Object Format
    {
        "mode":0, // 1 = queue more frequently when more listeners are connected online; 0 = do not.
        "schedule":{ // later.js formatted dates/times the underwriting should be allowed to air
            "schedules":[ 
            ]
        },
        "scheduleForced":{ // later.js formatted dates/times the underwriting should air once per hour
            "schedules":[ 
            ]
        },
        "show":[ // array of strings containing a list of "DJ Handle = Show Name" or "Sports Name", which this underwriting will only air if one of them are on the air. If the array is empty, underwriting will air regardless of what is on the air.
        ]
    }