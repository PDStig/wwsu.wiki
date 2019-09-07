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
            "name": "George Carlin", // Name of the DJ
            "semester":{  // Analytics for the last semester for this DJ. NOTE: This object may not exist for non-live shows.
                "showtime":571, // Total minutes on the air
                "listeners":2958, // Number of online listener minutes during their airtime
                "ratio":5.1803852889667255, // Ratio of listener minutes to showtime
                "xp":1812, // XP / experience earned
                "remoteCredits":4, // Remote Credits earned
                "shows":10, // Number of live shows aired
                "prerecords":0, // Number of prerecorded shows aired
                "remotes":0, // Number of remote broadcasts aired
                "offStart":0, // Number of times the DJ started a broadcast 10+ minutes early or late
                "offStartArray": [], // Array of ISO timestamps of show start times that were 10+ minutes early or late and were not excused.
                "offEnd":0, // Number of times the DJ ended a broadcast 10+ minutes early or late
                "offEndArray": [], // Array of ISO timestamps of show end times that were 10+ minutes early or late and were not excused.
                "absences":3, // Number of unexcused show absences
                "absencesArray": [], // Array of ISO timestamps of scheduled show start times of shows that did not air and were not cancelled / excused.
                "cancellations":2, // Number of show cancellations that were not excused from reputation.
                "cancellationsArray": [], // Array of ISO timestamps of show start times of shows that were cancelled and not excused from reputation.
                "missedIDs":0, // Number of times DJ failed to take a top of the hour ID break
                "missedIDsArray": [], // Array of ISO timestamps of show start times which had a missed top of the hour ID break and were not excused. Show times may appear more than once in the array if multiple IDs for the same show were missed.
                "reputationScore":47, // Raw reputation score
                "reputationPercent":"90.4" // Reputation %; the higher the %, the more reliable the DJ is with complying with FCC and station regulations. This is what you should use generally when determining a DJ's reputation with WWSU.
             },
             "overall":{  // Lifetime analytics for this DJ. NOTE: This object may not exist for non-live shows.
                "showtime":1353, // Total minutes on the air
                "listeners":6064, // Number of online listener minutes during their airtime
                "ratio":4.481892091648189, // Ratio of listener minutes to showtime
                "xp":3981, // XP / experience earned
                "remoteCredits":8, // Remote Credits earned
                "shows":19, // Number of live shows aired
                "prerecords":0, // Number of prerecorded shows aired
                "remotes":0, // Number of remote broadcasts aired
                "offStart":1, // Number of times the DJ started 10+ minutes early or late
                "offEnd":0, // Number of times the DJ ended a broadcast 10+ minutes early or late
                "absences":7, // Number of unexcused show absences
                "cancellations":2, // Number of show cancellations
                "missedIDs":0, // Number of times DJ failed to take a top of the hour ID break
                "reputationScore":87, // Raw reputation score
                "reputationPercent":"89.7" // Reputation %; the higher the %, the more reliable the DJ is with complying with FCC and station regulations.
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