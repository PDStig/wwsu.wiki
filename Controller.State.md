## State
State endpoints are used to request to change states in WWSU's system (for example, going live or going to automation).

### /state/automation
Request to go into automation mode. **Requires authorization**
 - If coming from a sports broadcast, this will also play the closer, if there is one. 
 - Requests do not get a response until the entire process of going to automation is completed on the backend. This could take several seconds.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Request
| key | criteria |
|--|--|
| transition | boolean (optional; if true, system will go into break instead of automation... used for quick transitioning between shows. NOTE: system will only wait 5 minutes in break. If a show does not begin in 5 minutes, system will go into full automation. Defaults to false.) |
#### Response 200
        {
            "showTime": 0, // Number of minutes that the show was on the air
            "subtotalXP": 0, // Total amount of XP the DJ earned for this show. NOTE: This property may not exist for non-live shows.
            "showXP": 0, // Amount of XP earned for showTime. NOTE: This property may not exist for non-live shows.
            "listenerMinutes": 0, // Number of online listener minutes during the show.
            "listenerXP": 0, // Amount of XP earned for online listener minutes. NOTE: This property may not exist for non-live shows.
            "messagesWeb": 0, // Number of messages the DJ sent to web/mobile users during the show.
            "messagesXP": 0, // Amount of XP earned for sending messages to web/mobile users. NOTE: This property may not exist for non-live shows.
            "topAdds": 0, // Number of Top Adds played during the show.
            "topAddsXP": 0, // Amount of XP earned for playing top adds. NOTE: This property may not exist for non-live shows.
            "IDsXP": 0, // Amount of XP earned for playing on-time top of the hour ID breaks. NOTE: This property may not exist for non-live shows.
                {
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

### /state/break
Go into break mode (play PSAs, or music if halftime is true, until state/return is called).
 - Requests do not get a response until the entire process of starting a break is complete.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Request
| key | criteria |
|--|--|
| halftime | boolean (optional; if true, will switch to a halftime / extended break. If false, will switch to a standard break. Defaults to false. This is ignored if we are not in a sports broadcast.) |
| problem | boolean (optional; pass true if this break was triggered because of a technical issue with a remote broadcast. If passed, a track from sails.config.custom.categories.technicalIssues will play. In addition, if in a remote broadcast, socket event "silent-call" will be passed.) |
#### Response 200 OK

### /state/change-radio-dj
Tell the system to switch to a different RadioDJ instance in the array of configured RadioDJ instances.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Response 200 OK

### /state/live
Request to go live via a show produced in-studio.
 - Requests do not get a response until the entire process of preparing for live is completed on the backend. This could take several seconds.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set**.
#### Request
| key | criteria |
|--|--|
| topic | string (optional; a short blurb describing this live broadcast.) |
| showname | string (required; the name of this live broadcast. It must follow this format: "DJ name/handle - show name". Validation will fail if it does not.) |
| webchat | boolean (optional; True allows the public to send messages to the DJ; false disallows this. Defaults to true.) |
#### Response 200 OK

### /state/remote
Request to begin a show produced via remote audio calling in DJ Controls.
 - Requests do not get a response until the entire process of preparing for a remote broadcast is completed on the backend. This could take several seconds.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not scheduled to begin a remote broadcast at the time of the request (or more than 10 minutes prior to start time)**.
#### Request
| key | criteria |
|--|--|
| topic | string (optional; a short blurb describing this broadcast.) |
| showname | string (required; the name of this broadcast. It must follow this format: "Show host - show name". Validation will fail if it does not.) |
| webchat | boolean (optional; True allows the public to send messages to the host's DJ Controls; false disallows this. Defaults to true.) |
#### Response 200 OK

### /state/return
Return from a break, back into the broadcast.
 - Requests do not get a response until the entire process of returning is completed on the backend.
 - **Requires auth/host authorization**
 - **Request must originate from a websocket.**
 - **Request might get blocked if the host making this request has lockToDJ set and that DJ is not on the air**.
#### Response 200 OK

### /state/sports-remote
Request to begin a sports broadcast produced via audio calling from DJ Controls.
 - Requests do not get a response until the entire process of preparing for a sports broadcast is completed on the backend. This could take several seconds.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the time of the request is more than 10 minutes away from a scheduled sports broadcast.**.
#### Request
| key | criteria |
|--|--|
| topic | string (optional; a short blurb describing this broadcast.) |
| sport | string (required; the sport being broadcast. This must be configured in the Node application.) |
| webchat | boolean (optional; True allows the public to send messages to the host's DJ Controls; false disallows this. Defaults to true.) |
#### Response 200 OK

### /state/sports
Request to begin a sports broadcast produced in the WWSU studio.
 - Requests do not get a response until the entire process of preparing for a sports broadcast is completed on the backend. This could take several seconds.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| topic | string (optional; a short blurb describing this broadcast.) |
| sport | string (required; the sport being broadcast. This must be configured in the Node application.) |
| webchat | boolean (optional; True allows the public to send messages to the host's DJ Controls; false disallows this. Defaults to true.) |
#### Response 200 OK