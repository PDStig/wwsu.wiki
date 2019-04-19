## Eas
Eas endpoints regard the internal WWSU emergency alert system. 
- **These endpoints do not have anything to do with the SAGE Digital ENDEC**; this is internal only and should not be relied on for FCC-compliant EAS functionality.

### /eas/get
Get an array of currently active alerts. 
 - This endpoint supports sockets, uses the "eas" event, and returns data in the structure defined in the websockets section.
#### Response 200
        [
            {
                "createdAt": "2018-05-07T02:00:12.350Z",
                "updatedAt": "2018-05-07T02:00:12.367Z",
                "ID": 12,
                "source": "WWSU", // The ID of the source the alert originates from; typically WWSU or NWS.
                "reference": "1525658412343", // A unique ID assigned by the source for this alert.
                "alert": "Test", // The alert event
                "information": "This is a test of the WWSU Emergency Alert System.", // Information and action instructions regarding the alert.
                "severity": "Extreme", // Can be one of the following in order from most to least severe: Extreme, Severe, Moderate, Minor.
                "color": "#FFFFFF", // Hexadecimal color representing the alert
                "counties": "Clark, Greene, Montgomery", // Comma separated list of counties affected by the alert. Only counties that fall within WWSU's configured EAS coverage will be checked/returned.
                "starts": "2018-05-07T02:00:12.343Z", // ISO string when the alert begins
                "expires": "2018-05-07T02:03:12.343Z" // ISO string when the alert expires
            },
            ...
        ]

### /eas/send
Issue a new alert through the internal emergency alert system, originating from source WWSU.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Request
| key | criteria |
|--|--|
| counties | string (required; comma separated list of counties affected by the alert) |
| alert | string (required; the alert event / title) |
| severity | string (required; Must be in: ['Extreme', 'Severe', 'Moderate', 'Minor'] |
| starts | string (optional; a moment.js compatible start date/time of the alert. Defaults to now.) |
| expires | string (optional; a moment.js compatible date/time which the alert expires. Defaults to 15 minutes from now.) |
| color | string (required; a hexadecimal color representing the alert. Mainly used on the display signs.) |
| information | string (required; additional information, and instructions, for the public.) |
#### Response 200 OK

### /eas/test
Send out a test through the internal emergency alert system.
 - **Requires auth/director authorization**.
 - **Request must originate from a websocket**.
#### Response 200 OK