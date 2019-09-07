## Logs
Logs endpoints regard the internal logging system.

### /logs/add
Add a log into the system.
 - **NOTE:** if provided logtype is "manual", and trackArtist and trackTitle were provided, now playing metadata will be updated with that info. If logtype is "manual", and trackArtist or trackTitle is not provided, now playing metadata will be cleared.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Request
| key | criteria |
|--|--|
| date | string (optional; a moment.js parsable string containing the date this log took place. Defaults to now.) |
| logtype | string (required; type of log. It is recommended to use "operation" for Node logs, "automation" for automation logs, and "manual" for manually logged entries.) |
| loglevel | string (required; level of severity. Must be one of: ["danger", "urgent", "warning", "info", "success", "primary", "secondary"]) |
| logsubtype | string (optional; a subcategory of the log. Clients are advised to use "DJ/show host - show name" when logging things pertaining to a show.) |
| event | string (required; details about the event that happened prompting the log. Do not include track info; include that in the track parameters.) |
| trackArtist | string (optional; specify track artist if a track was played to be used for spin counts.) |
| trackTitle | string (optional; specify track title if a track was played to be used for spin counts.) |
| trackAlbum | string (optional; specify track album if a track was played.) |
| trackLabel | string (optional; specify track label if a track was played.) |
#### Response 200 OK

### /logs/get
Get a list of logs for a specific subtype and a specific date. Returns logs for the 24-hour period of the provided date.
 - This endpoint supports sockets, uses the "logs" event, and returns data in the structure defined in the websockets section.
 - Websockets will ignore filtering rules and will instead return any/all new logs.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| subtype | string (optional; the name of the log subtype to get. If '' or null, will return all logs for date. If "ISSUES", will return all logs of warning, urgent, or danger level for date, as well as info logs dealing with accountability, such as cancelled director office hours. Defaults to ''.) |
| attendanceID | number (optional; if provided, will only return log entries for the provided attendance ID (see logs/get-attendance)) |
| date | string (optional; a moment.js parsable date that falls within the day to get logs. Defaults to now.) |
| start | string (optional; a moment.js parsable start time for the earliest log to return. Overrides date if specified.) |
| end | string (optional; a moment.js parsable end time for the latest log to return. If not specified, defaults to 1 day after date, or 1 day after start.) |
#### Response 200
        [
            {
                "createdAt": "2018-05-03T23:18:41.089Z",
                "updatedAt": "2018-05-03T23:18:41.089Z",
                "ID": 1,
                "attendanceID": null, // If this log coordinates with an attendance event, this is the attendanceID (see logs/get-attendance). Otherwise, will be null. 
                "logtype": "operation", // A category for this log
                "loglevel": "info", // Level of importance: ["danger", "urgent", "warning", "info", "success", "primary", "secondary"]
                "logsubtype": "automation", // A subcategory, such as the name of a radio show
                "event": "Automation played a track.", // The log event and data
                "trackArtist": "Alan Jackson", // If played a track, this is the track artist. Null if this is not a track entry.
                "trackTitle": "Chattahoochee (Extended Mix)", // If played a track, this is the track title. Null if this is not a track entry.
                "trackAlbum": null, // If played a track and we know the album, this is the album name. Otherwise, null.
                "trackLabel": null, // If played a track and we know the record label, this is the label. Otherwise, null.
            },
            ...
        ]