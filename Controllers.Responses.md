## Responses
All API endpoints explained will respond with something. In addition to the responses documented in the respective sections, endpoints may also respond with any of the following:

- 200 OK
- 400 An error object, containing code (string), problems (array of strings), and message (string).
- 401 `{"err": "A string describing why you were not authorized to perform the action"}`
- 403 `{"discipline": "Your interactions with WWSU have been placed under review. Please email engineer@wwsu1069.org for further assistance. Please include the following reference number(s) in your email: (reference numbers here separated by comma)"}` 
- 404 Not Found
- 500 Internal Server Error