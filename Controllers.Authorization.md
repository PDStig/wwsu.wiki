## Authorization
A lot of API endpoints require a valid authorization in the form of a header token. The endpoints which require authorization will be noted in their respective section.
 - The key is "authorization", and the value is "Bearer (token)". 

### Endpoints
Use one of the following endpoints to get an authorization token. Each endpoint section requiring authorization will tell you which endpoint you must use.
 - auth/host This will be used for endpoints requiring low-level authentication. Must provide Hosts.host as "username" in request. The provided host must be authorized by the system. No password required.
 - auth/dj will be used for endpoints regarding DJ-specific functionality. Must provide Djs.name as "username", and Djs.login as "password", in request.
 - auth/director will be used for endpoints needing authentication of any director. Must provide Directors.name as "username", and Directors.login as "password", in request.
 - auth/admin-director will be used for endpoints needing authentication of a director with admin=true. Must provide Directors.name as "username", and Directors.login as "password", in request.
 - auth/director-uab will be used for endpoints needing authentication of any USB director. Must provide Uabdirectors.name as "username", and Uabdirectors.login as "password", in request.
 - auth/admin-director-uab will be used for endpoints needing authentication of a USB director with admin=true. Must provide Uabdirectors.name as "username", and Uabdirectors.login as "password", in request.

### Response 200
        {
            "token": "gobbledygook", // The authorization token granted for use
            "expires": 600000 // Number of milliseconds the token is valid for
        }

### Response 401
        {
            "errToken": "Reason why we could not authenticate"
        }