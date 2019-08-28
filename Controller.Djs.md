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
Retrieve a list of DJs in the system, or get detailed information about a single DJ.
 - This endpoint supports sockets, uses the "djs" event, and returns data in the structure defined in the websockets section. The socket will not be subscribed to if a dj parameter is defined.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| dj | number (optional; the ID of the DJ to get information) |
#### Response 200 (if dj was not provided)
        [
            {
                "createdAt": "2018-05-29T18:13:01.763Z",
                "updatedAt": "2018-05-29T18:13:01.763Z",
                "ID": 7,
                "name": "George Carlin", // The name of the DJ
            },
            ...
        ]
#### Response 200 (if dj was provided)
    {
        "startOfSemester":"2019-08-19T00:00:00.000-04:00", // Timestamp of the configured start of semester.
        "XP": [ // All XP records for the specified DJ
            {
                "createdAt":"2018-08-26T22:05:40.000Z",
                "updatedAt":"2018-11-30T02:21:38.000Z",
                "ID":25,
                "dj":3,
                "type":"xp", // Either "xp" for XP, "note" for notes, or "remote" for remote credits. Could also be "add-dj" which is a blank entry to register a new DJ in the system.
                "subtype":"id", // A monikor to further categorize the reason for the earned XP, note, or remotes.
                "description":null, // A description provided for this record. Could be null.
                "amount":15 // Number of XP or remote credits earned in this record. Could be negative and could be a float.
            }
            ...
        ],
        "attendance": [ // Array of attendance records that apply to the specified dj
            {
                "createdAt":"2018-10-06T22:00:29.000Z",
                "updatedAt":"2018-12-05T19:59:05.000Z",
                "ID":115,
                "unique":"24b1b7h3sknr044glr7r3qq5v2_20181006T220000Z", // If the event coordinates with a Google Calendar event, the GC event ID will be provided here
                "dj":3,
                "event":"Show: Ike B. Da Bad Boy - The Ike B. Show", // The name of the event, along with its operation prefix
                "happened":1, // 1 = This event happened, 0 = This event was scheduled but did not happen, -1 = This event was canceled.
                "happenedReason":null, // If the event was canceled, this will be a string indicating the reason why it was canceled. Otherwise, null.
                "ignore":0, // 0 = This record should count towards DJ reputation, 1 = This record should count towards DJ reputation except for overall % score, 2 = This record should not count towards any DJ reputation statistics.
                "showTime":242, // Amount of onAir time this event had, in minutes. Can be null if it's still on or never aired.
                "listenerMinutes":504, // Number of online listener minutes during this event. Can be null if it's still on or never aired.
                "missedIDs":0, // Number of Top of the Hour ID breaks that were missed during this show
                "scheduledStart":"2018-10-06T22:00:00.000Z", // ISO String of when this event was scheduled to start. Can be null if it was not scheduled.
                "scheduledEnd":"2018-10-07T02:00:00.000Z", // ISO String of when this event was scheduled to end. Can be null if it was not scheduled.
                "actualStart":"2018-10-06T22:00:29.000Z", // ISO String of when this event actually started. Can be null if it did not start.
                "actualEnd":"2018-10-07T02:03:22.000Z" // ISO String of when this event actually ended. Can be null if it did not start or if it did not yet end.
            }
            ...
        ],
        "stats":{ // Stats about the provided DJ
            "name":"Ike B. Da Bad Boy",
            "semester":{  // Stats for the semester based on configured start of semester
                "showtime":227, // Total minutes on the air
                "listeners":234, // Total online listener minutes
                "ratio":1.0308370044052864, // listeners : showtime ratio
                "xp":182, // XP earned
                "remoteCredits":0, // Remote credits earned
                "shows":0, // Number of live shows
                "prerecords":1, // Number of prerecords
                "remotes":0, // Number of remote broadcasts
                "offStart":0, // Number of times the DJ signed on the air 10+ minutes early or late
                "offEnd":0, // Number of times the DJ signed off the air 10+ minutes early or late
                "absences":0, // Number of unexcused show absences
                "cancellations":0, // Number of show cancellations
                "missedIDs":0, // Number of top of the hour ID breaks missed
                "reputationScore":2, // Relative reputation score
                "reputationPercent":"100.0" // Final % reputation score
            },
            "overall":{  
                "showtime":16619, // Total minutes on the air
                "listeners":31258, // Total online listener minutes
                "ratio":1.8808592574763825, // listeners : showtime ratio
                "xp":26186, // Total XP earned
                "remoteCredits":2, // Total remote credits earned
                "shows":51, // Total live shows
                "prerecords":2, // Total prerecords
                "remotes":0, // Total remote broadcasts
                "offStart":5, // Total number of times the DJ signed on the air 10+ minutes early or late
                "offEnd":2, // Total number of times the DJ signed off the air 10+ minutes early or late
                "absences":5, // Total number of unexcused absences
                "cancellations":14, // Total number of cancellations
                "missedIDs":9, // Total number of missed top of the hour ID breaks
                "reputationScore":215, // Relative reputation score
                "reputationPercent":"83.0" // Reputation % score
            }
        }
    }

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