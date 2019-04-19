## Websockets
Several of the controller API endpoints, as noted in their respective section of this documentation, can be called using a socket request. When the request is a socket, the client will be subscribed to receive changes. Unless otherwise specified in this readme, websocket messages are sent as an event containing the same name as the top level endpoint, in all lowercase (For example, anything under Messages will be sent as a socket event named "messages"). The data sent to the event follows the following format:
### Insert
    {
        "insert": {
            // Attributes of the created record, including the ID, will be contained here.
        }
    }
### Update
    {
        "update": {
            // Attributes of the updated record will be contained here. Clients are advised to use update.ID as the "where" when updating records.
        }
    }
### Remove
    {
        "remove": 1 // The ID number of the record to be removed
    }
### Websocket authentication
All socket requests not originating from server.wwsu1069.org must provide a "host" parameter in the connection query. The value must be an authorized host (see Hosts).