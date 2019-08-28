## Call
Call endpoints regard the P2P WebRTC calling functionality in DJ Controls for remote broadcasts.

### call/bad
Transmit bad-call socket event indicating the currently connected call is of bad quality. The DJ Controls sending audio should disconnect and reconnect the audio call when this socket event is received. The bitRate will be provided as data and should be used if provided to set the new bitRate of the call.
 - **Requires auth/host authorization**
 - **Request must originate from a websocket**
#### Request
| key | criteria |
|--|--|
| bitRate | number (optional; if provided, the socket transmission will include a request to use the provided bitRate when reconnecting, in kbps.) |
#### Response 200 OK

### call/give-up
If remote audio continues to be poor quality, call this to trigger very-bad-call socket event. DJ Controls sending audio should disconnect the call and send the system to break when a very-bad-call socket event is received.
 - **Requires auth/host authorization**
 - **Request must originate from a websocket**
#### Response 200 OK