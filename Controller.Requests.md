## Requests
Requests endpoints regard the WWSU track request system.

### /requests/get
Get an array of requested tracks.
 - This endpoint supports sockets, uses the "requests" event, and returns data in the structure defined in the websockets section. However, it is important to note that a delete is not sent out until the request begins playing; it is not sent out when a request is queued in automation. This is by design.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200
        [
            {
                "createdAt": "2018-11-17T22:24:28.000Z",
                "updatedAt": "2018-11-17T22:24:28.000Z",
                "ID": 531,
                "songID": 34030, // ID of the song that was requested (see songs/get)
                "username": "test", // The name of the person who made the request
                "userIP": "130.108.140.59", // The IP address of the person who made the request
                "message": "", // A message left by the person making the request
                "requested": "2018-11-17T22:24:28.000Z", // ISO timestamp of when the request was placed
                "played": 0, // 0 = not played yet, 1 = played
                "trackname": "Skrillex - Bangarang" // Artist - Title of the track requested
            },
            ...
        ]

### /requests/place
Place a track request in the system.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID number of the song to queue) |
| name | string (optional; name of the person making the request) |
| message | string (optional; a message to be left regarding the request) |
| device | string (optional; if the request is being placed from the mobile app, this is the OneSignal player ID of the requester; they will receive a push notification when the request plays.) |
#### Response 200
        {
            "requested": true, // True if the track request was accepted, false if it was rejected (such as it is already in the queue, or it fails rotation rules)
            "HTML": `<div class="alert alert-success" role="alert">
                                            Request placed! In automation, requests are queued every :20, :40, and :00 past the hour. If a show is live, it is up to the host's discretion of when/if to play requests.
                                            </div>` // a bootstrap-compatible HTML message to display to the requester.
        }

### /requests/queue
Immediately queue or play a request. **Requires Authorization**.
 - If in automation, will queue it to the top.
 - If live / sports / remote / sportsremote, will queue and immediately begin playing it.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set, and the DJ is not on the air**.
#### Request
| key | criteria |
|--|--|
| ID | number (required; the ID of the request (NOT the song ID!) to queue now) |
#### Response 200 boolean
true if the track was queued, false if the track was not queued. A track may fail to queue if it is already in the queue, or it fails track rotation rules.