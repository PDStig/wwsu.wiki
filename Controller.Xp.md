## XP
XP endpoints deal with the XP and remote credits earned by DJs.

### /xp/add
Add XP, notes, or remote credits to a DJ.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| djs | array (required; an array of DJ IDs earning the XP/remote) |
| type | string (required; the type. Use "remote" for remote credits, "xp" for XP, or "note" for notes.) |
| subtype | string (required; a monikor for what the XP, note, or remote credits were added for.) |
| description | string (optional; A description explaining what this XP or remote credits were earned for. For notes, this would be the note itself.) |
| amount | number (required; number of XP or remote credits earned. Ignored for notes (specify 0).) |
| date | string (optional; moment.js parsable string of when this XP or remote credits were earned. Defaults to now.) |
#### Response 200 OK

### /xp/edit
Edit an XP / Note / remote credit entry.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the record to edit) |
| dj | number (optional; the DJ Id that this record belongs to) |
| type | string (optional; the type. Use "remote" for remote credits, "note" for a note, or "xp" for XP. If provided, the original value will be overwritten with this.) |
| subtype | string (optional; a monikor for what the XP, note, or remote credits were earned for. If provided, the original value will be overwritten with this.) |
| description | string (optional; A description explaining what this XP or remote credits were earned for. For notes, this is the actual note. If provided, the original value will be overwritten with this.) |
| amount | number (optional; number of XP or remote credits earned. Ignored for notes. If provided, the original value will be overwritten with this.) |
| date | string (optional; moment.js parsable string of when this XP or remote credits were earned. If provided, the original value will be overwritten with this.) |
#### Response 200 OK

### /xp/get
Get the XP / remote credits earned by a DJ, or the notes associated with a DJ.
 - This endpoint supports sockets, uses the "xp" event, and returns data in the structure defined in the websockets section. A socket is only subscribed to if dj is not provided.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| dj | number (optional; the ID of the DJ to get XP / notes / remotes for. If not provided, the endpoint will simply return "OK" but will subscribe to the xp event if the request was a socket.) |
#### Response 200
        {
            "startOfSemester": "2018-05-29T18:13:01.763Z", // ISO date string of the configured start of current semester. Clients are advised not to count remote credits where createdAt is before this date.
            data: [
                {
                    "createdAt": "2018-05-29T18:13:01.763Z", // ISO date string of when the XP was earned
                    "updatedAt": "2018-05-29T18:13:01.763Z",
                    "ID": 7,
                    "dj": 5, // ID of the DJ that this record applied to
                    "type": "remote", // Either "xp" for XP, "note" for notes, or "remote" for remote credits. Could also be "add-dj" which is a blank entry to register a new DJ in the system.
                    "subtype": "remote-sports", // A monikor to further categorize the reason for the earned XP, note, or remotes.
                    "description": null, // A description provided for this record. Could be null.
                    "amount": 1 // Number of XP or remote credits earned in this record. Could be negative and could be a float.
                },
                ...
            ]
        }
#### Response 200 OK

### /xp/remove
Removes an XP record (removes XP / remote credits / notes).
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the XP/remote/note record to remove.) |
#### Response 200 OK