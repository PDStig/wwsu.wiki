## Attendance
Attendance endpoints regard records that keep track of scheduled events and when those events actually aired, if they aired. They also define groupings for log entries.

### /attendance/get
Retrieve an array of show/program attendance logs for a specified date or specified DJ.
 - This endpoint supports sockets, uses the "attendance" event, and returns data in the structure defined in the websockets section. A socket is only subscribed to if dj and event parameters are not provided.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| date | string (optional; a moment.js parsable date that falls within the day to get log attendance records. Defaults to now.) |
| dj | number (optional; retrieve attendance records for the specified DJ ID. If provided, date is ignored.) |
| event | string (optional; return attendance records where this string is contained within the record's event field. If provided, date is ignored. If DJ is provided, will further filter by the DJ.) |
#### Response 200
        [
            {
                "createdAt": "2018-11-08T05:00:03.000Z",
                "updatedAt": "2018-11-11T00:21:38.000Z",
                "ID": 747, // attendanceID
                "unique": "", // If the event coordinates with a Google Calendar event, the GC event ID will be provided here
                "dj": null, // If a DJ/Host is applicable, the DJ or Host ID will be provided here. Otherwise, this will be null.
                "event": "Genre: Default", // The name of the event, along with its operation prefix
                "happened":1, // 1 = This event happened, 0 = This event was scheduled but did not happen, -1 = This event was canceled.
                "happenedReason":null, // If the event was canceled, this will be a string indicating the reason why it was canceled. Otherwise, null.
                "ignore": 0, // 0 = This record should count towards DJ reputation, 1 = This record should count towards DJ reputation except for overall % score, 2 = This record should not count towards any DJ reputation statistics.
                "showTime": 240, // Amount of onAir time this event had, in minutes. Can be null if it's still on or never aired.
                "listenerMinutes": 241, // Number of online listener minutes during this event. Can be null if it's still on or never aired.
                "missedIDs":0, // Number of Top of the Hour ID breaks that were missed during this show
                "scheduledStart": null, // ISO String of when this event was scheduled to start. Can be null if it was not scheduled.
                "scheduledEnd": null, // ISO String of when this event was scheduled to end. Can be null if it was not scheduled.
                "actualStart": "2018-11-08T05:00:03.000Z", // ISO String of when this event actually started. Can be null if it did not start.
                "actualEnd": "2018-11-08T09:00:04.000Z" // ISO String of when this event actually ended. Can be null if it did not start or if it did not yet end.
            },
            ...
        ]