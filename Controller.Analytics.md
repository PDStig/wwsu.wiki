## Analytics
Analytics endpoints deal with getting analytics about WWSU, such as show statistics and other useful information.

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