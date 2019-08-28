## Analytics
Analytics endpoints deal with getting analytics about WWSU, such as show statistics and other useful information.

### /analytics/listeners
Get an array of listener counts between a specified time period. Records are only recorded when there is a change in the number of online listeners connected, or when a show signs on or off the air.
 - **Requires auth/host authorization**
#### Request
| key | criteria |
|--|--|
| start | string (required; moment() parsable string of the earliest point in time to get listener counts (system may return one record before this time as a baseline). Recommended ISO string.) |
| end | string (required; moment() parsable string of the latest point in time to get listener counts. Recommended ISO string.) |
#### Response 200
    [  
       {  
          "createdAt":"2019-08-27T14:01:33.000Z", // The timestamp of this listener log
          "updatedAt":"2019-08-27T14:01:33.000Z",
          "ID":33383,
          "dj":null, // If this listener count corresponds to a DJ's show, the DJ ID will be here, otherwise null.
          "listeners":1 // Number of listeners connected at createdAt
       },
    ...
    ]

### /analytics/showtime
Receive comprehensive analytics about a specific DJ or all DJs in the system.
 - **Requires auth/host authorization**
#### Request
| key | criteria |
|--|--|
| dj | number (optional; if provided, return a single DJ in an object. If not provided, return all DJs in an array.) |
#### Response 200 (dj parameter provided)
    {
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
            "offEnd":0, // Number of times the DJ ended a broadcast 10+ minutes early or late
            "absences":3, // Number of unexcused show absences
            "cancellations":2, // Number of show cancellations
            "missedIDs":0, // Number of times DJ failed to take a top of the hour ID break
            "reputationScore":47, // Raw reputation score
            "reputationPercent":"90.4" // Reputation %; the higher the %, the more reliable the DJ is with complying with FCC and station regulations.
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
#### Response 200 (no dj parameter provided)
    [
    {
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
            "offEnd":0, // Number of times the DJ ended a broadcast 10+ minutes early or late
            "absences":3, // Number of unexcused show absences
            "cancellations":2, // Number of show cancellations
            "missedIDs":0, // Number of times DJ failed to take a top of the hour ID break
            "reputationScore":47, // Raw reputation score
            "reputationPercent":"90.4" // Reputation %; the higher the %, the more reliable the DJ is with complying with FCC and station regulations.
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
    },
    ...
    ]

### /analytics/weekly-dj
Receive analytical statistics about WWSU from the last 7 days.
 - This endpoint supports sockets, and uses the "analytics-weekly-dj" event. The data passed in this event is in the same structure as the response format.
 - **Request must originate from a websocket**.
#### Response 200
        {
            "topShows": [], // Array of strings containing the DJ Name - Show name of the shows with the most online listeners. The shows in the earlier array positions have more listeners than the shows in the later array positions.
            "topGenre": "Hip-Hop / R&B", // String containing the name of the genre which had the most listeners
            "topPlaylist": "None", // String containing the name of the playlist which had the most listeners
            "onAir": 3418, // Number of minutes that WWSU had live shows, prerecords, remotes, and sports broadcasts in the last 7 days
            "onAirListeners": 8127, // Number of online listener minutes in the last 7 days
            "tracksLiked": 13, // Number of tracks that were liked from the website in the last 7 days
            "tracksRequested": 12, // Number of tracks requested from the website in the last 7 days
            "webMessagesExchanged": 93 // Number of messages exchanged between visitors and the DJ in the last 7 days
        }