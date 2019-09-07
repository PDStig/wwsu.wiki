## Songs
Songs endpoints regard the available songs/tracks in the automation system.

### /songs/get-genres
Get an array of genres.
 - **Request must originate from a websocket**.
#### Response 200
        [
            {
                "ID": 33,
                "name": "Hip-Hop / R&B"
            },
            ...
        ]

### /songs/get-liked
Retrieve an array of tracks that this host/IP has liked recently and cannot yet like again at this time.
 - **Request must originate from a websocket**.
#### Response 200
        [
            18293,
            45093,
            ...
        ]

### /songs/get
Get an array of tracks from the automation system.
 - If ID is not specified, this will only return songs that fall in the configured music categories.
 - For performance reasons, song.category, song.request, and song.spins will only be included if ID was specified in the request parameters.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| ID | number (If only getting a specific song, provide the song's ID number. If provided, the return song array will also contain category, request, and spins. If not provided, will return an array of requestable songs without category, request, nor spins.) |
| ignoreNonMusic | boolean (optional; If true, tracks that cannot be requested (not in categories.music) will not be returned (ignored if an ID was provided). Defaults to false.) |
| ignoreDisabled | boolean (optional; If true, no disabled songs will be returned (ignored if an ID was provided). Defaults to false.) |
| ignoreSpins | boolean (optional; If true, spin data will not be returned (spin data is never returned if ID is not specified). This will increase response time significantly. Defaults to false.) |
| search | string (If provided, return only songs that contain the provided string in the artist or the title.) |
| category | string (optional; Optionally filter by configured Node music category. Specified category must exist in sails.config.custom.categories) |
| subcategory | number (optional; if provided, filter by the provided subcategory ID) |
| genre | number (optional; if provided, filter by the provided  genre ID) |
| limit | number (Maximum number of songs to return. Defaults to 25.) |
| skip | number (If provided, will skip that many songs from the beginning.) |
#### Response 200
        [
            {
                "createdAt": "2018-05-15T22:31:34.381Z",
                "updatedAt": "2018-05-15T22:31:34.381Z",
                "ID": 1,
                "path": "M:\music\temp\temp.mp3", // The local filepath to the song.
                "enabled": 1, // 1 = enabled, 0 = disabled, -1 = invalid track, or track not found in the given path.
                "date_added": "2018-05-15T22:31:34.381Z", // The date in which the track was added to RadioDJ
                "date_modified": "2018-05-15T22:31:34.381Z", // The date in which the track was modified in RadioDJ
                "date_played": "2018-05-15T22:31:34.381Z", // The date in which this track was last played
                "artist_played": "2018-05-15T22:31:34.381Z", // The date in which a track by the same artist was last played
                "album_played": "2018-05-15T22:31:34.381Z", // The date in which a track from the same album last played
                "title_added": "2018-05-15T22:31:34.381Z", // The date in which a song with the same title last played
                "count_played": 1, // UNRELIABLE RadioDJ count of the number of times the track was played; please use the "spins" object for more reliable count
                "play_limit": 0, // If greater than 0, this track will expire once it has played this number of times
                "limit_action": 1, // Internal RadioDJ directive indicating what happens to this track once it expires
                "start_date": "2018-05-15T22:31:34.381Z", // Date in which track becomes active
                "date_added": "2018-05-15T22:31:34.381Z", // Date in which track becomes expired. ISO of 2002-01-01 00:00:01 is no expiration
                "startEvent": -1, // RadioDJ directive
                "endEvent": -1, // RadioDJ directive
                "song_type": 0, // RadioDJ directive indicating the type of track. 0 is a music track.
                "id_subcat": 33, // ID of the track's subcategory
                "id_genre": 2, // ID of the track's genre
                "weight": 50.0, // Float indicating how heavy this track is for priority rotation rules
                "duration": 320.12349, // The track's current duration is this number of seconds
                "original_duration": 0.00000, // If greater than 0, this indicates the track's duration when it was first added to RadioDJ.
                "cue_times": "&sta=0.1059410430839&xta=485.516553287982&end=494.661632653061&fin=0&fou=9.14507936507937", // RadioDJ cue markers
                "precise_cue": 0, // If 1, applications are encouraged to use exact cue times.
                "fade_type": 0, // RadioDJ directive
                "start_type": 0, // RadioDJ directive
                "end_type": 0, // RadioDJ directive
                "mix_type": 0, // RadioDJ directive
                "mood": "", // A string describing the mood of this track
                "gender": "", // A string describing the genders involved in the track's vocals
                "lang": "", // A string describing the languages involved in the track's lyrics
                "rating": 0, // A 5-star rating for this track given by WWSU
                "loudness": 1.00, // A factor by which the track's volume is to be played
                "overlay": 0, // If 1, this is a track to be played on top of other tracks, such as voice tracking.
                "artist": "George Carlin", // Artist of the track
                "original_artist": "George Carlin", // When an artist is changed, this is the artist that was originally set when imported into RadioDJ.
                "title": "Seven dirty words of television", // Title of the track
                "album": "", // The track comes from this specified album
                "composer": "", // The name of the person who composed this track
                "label": "", // The record label
                "year": "2001", // Year of the track
                "track_no": 0, // Usually used to indicate the track number from a CD, record, etc.
                "disc_no": 0, // Usually used to indicate the disc from a multi-disc series
                "publisher": "", // Name of the entity responsible for publishing the track
                "copyright": "", // Track copyright information
                "isrc": "", // ISRC number
                "bpm": 120.0, // A float indicating the detected BPM of the track
                "comments": "", // Various comments about this track as added by WWSU
                "sweepers": "", // RadioDJ directive indicating which sweepers belong to this track
                "image": "", // Name of the image file (from RadioDJ's album cover photo)
                "buy_link": "", // URL to purchase this track
                "url1": "", // Misc URL
                "url2": "", // Misc URL
                "tdate_played": "2018-05-15T22:31:34.381Z" // internal
                "tartist_played": "2018-05-15T22:31:34.381Z" // Internal,
                "original_metadata": 0, // If 1, clients should use original metadata, not current metadata.
                "category": "Podcasts >> Best of George Carlin", // String containing the name of the category and subcategory of the track. This is only provided if ID was specified during the request.
                "request": {"requestable": false, "message": "You cannot request a non-music track.", "listDiv": "info", "type": "nonMusic"}, // Request object. If requestable is true, the track can be requested. listDiv is the color class to use for color coding this track on a list. Type is a short phrase describing the reason for not being able to request the track. This is only provided if ID was specified during the request.
                "spins": {7: 1, 30: 4, "YTD": 12, 365: 28} // Spin counts. Keys... 7 = last 7 days, 30 = last 30 days, YTD = Since January 1, 365: last year. This is only provided if ID was specified during the request and ignoreSpins is not true.
            },
            ...
        ]

### /songs/like
Mark a track as liked. Depending on configuration, this might also bump the track's priority in rotation.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| trackID | number (required; the ID of the track to like) |
#### Response 200 OK
#### Response 500 various errors if a track cannot be liked at this time

### /songs/queue-liner
Queue and play a Sports Liner. Will error if we are not in a sports broadcast.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Response 200
#### Response 500

### /songs/queue-psa
Add a PSA into the RadioDJ queue.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Request
| key | criteria |
|--|--|
| duration | number (optional; if provided, the PSA queued will be this long in seconds, +/- 5 seconds. Defaults to 30.) |
#### Response 200

### /songs/queue-top-add
Queue a Top Add into RadioDJ. If in a show, will play the Add immediately.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
 - **Request might get blocked if the host making this request has lockToDJ set and the DJ is not on the air**.
#### Response 200