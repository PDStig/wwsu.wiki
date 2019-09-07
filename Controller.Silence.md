## Silence
Silence endpoints should be hit by the silence detection application in order to trigger certain operations for audio silence.

### /silence/active
This endpoint should be hit when silence was detected.
 - It should be hit once every minute until silence is resolved.
 - Will trigger silence alarms, and skip the current track in automation, if one is playing.
 - If in automation and this is hit more than once within 3 minutes, system will change to a different RadioDJ.
 - If live/remote/sports/sports_remote and this is hit a second time within 2 or less minutes of the first time, system will automatically trigger /state/automation with transition = true (ends the current broadcast and goes to automation_break).
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 OK

### /silence/inactive
This endpoint should be hit when previously detected silence has been resolved.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 OK
