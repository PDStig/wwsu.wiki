## Silence
Silence endpoints should be hit by the silence detection application in order to trigger certain operations for audio silence.

### /silence/active
This endpoint should be hit when silence was detected.
 - It should be hit once every minute until silence is resolved.
 - Will trigger silence alarms, and skip the current track in automation, if one is playing.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 OK

### /silence/inactive
This endpoint should be hit when previously detected silence has been resolved.
 - **Requires auth/host authorization**.
 - **Request must originate from a websocket**.
#### Response 200 OK
