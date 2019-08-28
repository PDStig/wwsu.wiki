## Darksky
These endpoints regard the Darksky weather system in Node.

### darksky/get
Get the current darksky weather information for the configured location in the system, and subscribe to sockets. The response returns an array with only 1 item. This may change in a future version.
 - This endpoint supports sockets, uses the "darksky" socket event, and returns data in the structure defined in the websockets section.
#### Response 200
    [
        {
            "createdAt":"2019-07-08T20:16:42.000Z",
            "updatedAt":"2019-08-28T16:15:11.000Z",
            "ID":1,
            "currently":{}, // The currently object is formatted according to the Darksky API
            "minutely":{}, // The minutely object is structured according to the Darksky API
            "hourly":{}, // The hourly object is structured according to the Darksky API
            "daily":{} // The daily object is structured according to the Darksky API
        }
    ]