## Listeners
These endpoints deal with online listener counts with WWSU.

### /listeners/get
Retrieve an array of online listener counts between specified time periods.
 - **DEPRECATED:** This endpoint will be moved to analytics/listeners in version 6.0.0.
 - **NOTE:** The server may return one record that falls before provided start time; this is so listener graphs and listener minute calculators can get an accurate baseline / representation.
 - **NOTE:** The server does not log listeners in a consistent interval; it only logs when a change in the online listener count was detected.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| start | string (required; moment.js parsable string of the earliest listeners record to return.) |
| end | string (required; moment.js parsable string of the latest listeners record to return.) |
#### Response 200
        [
            {
                "createdAt": "2018-11-08T03:34:33.000Z", // When the listener record was logged. Use this for pinning the listener count to a time stamp.
                "updatedAt": "2018-11-08T03:34:33.000Z",
                "ID": 10809,
                "dj": null, // If this listener record was logged during a show, this will include the DJ ID.
                "listeners": 1 // Number of connected online listeners at this logged time
            },
            ...
        ]