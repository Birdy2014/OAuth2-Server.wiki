## Endpoints

- [/api/authorize](#apiauthorize)
- [/api/token](#apitoken)
- [/api/token_info](#apitoken_info)
- [/api/user](#apiuser)
- [/api/client](#apiclient)
- [/api/client/uri](#apiclienturi)
- [/api/permission](#apipermission)
- [/api/verification](#apiverification)

## /api/authorize

### Description
Request an authentication code

### Methods
- POST

### Arguments
- client_id
- login: username, email or user_id
- password
- redirect_uri: only redirect uris that start with the uri specified in the database will work

### Response

#### Success
``` json
{
    "status": 201,
    "data": {
        "authorization_code": "OmonJeCL20malQMf3DsQxBbg2HolKD"
    }
}
```

#### Error

Status codes:

- 400: Invalid arguments
- 400: Email not verified
- 403: Invalid user credentials
- 500: Internal Server Error

## /api/token

### Description
Generate and revoke access and refresh tokens and refresh access tokens

### Methods
- POST
- DELETE

### Arguments
- grant_type: "authorization_code" to generate access and refresh tokens; "refresh_token" to refresh access token (POST)
- authorization_code: if grant_type is authorization_code (POST)
- refresh_token: if grant_type is "refresh_token" (POST) or to revoke the refresh token (DELETE)
- access_token: to revoke the access token (DELETE)
- client_id

### Response

#### Success
POST:
``` json
{
    "status": 201,
    "data": {
        "access_token": "W360IVJ34ZuqyAmytTfP0XAv0UaggCx872p126wg",
        "refresh_token": "pwfkk3R8JVZnT5PcBkwIBcrMTgMj4kkf5lpwKmvm",
        "expires": 1569848283
    }
}
```

DELETE:
``` json
{
    "status": 200
}
```

#### Error
Status codes:

- 400: Invalid arguments
- 403: Invalid authorization_code
- 403: Invalid refresh_token
- 403: Invalid access_token
- 500: Internal Server Error

## /api/token_info

### Description
Get information about the access_token and the user. Used by the resource server

### Methods
- POST

### Authorization
Basic Auth: client_id, client_secret

### Arguments
- access_token

### Response

#### Success
Active token:
``` json
{
    "status": 200,
    "data": {
        "active": true,
        "user_id": "9e372bf4-a7b0-4f4d-9643-8286df5c6666",
        "username": "Example",
        "email": "user@example.com",
        "verified": true,
        "admin": false,
        "permissions": []
    }
}
```

Inactive token:
``` json
{
    "status": 200,
    "data": {
        "active": false
    }
}
```

#### Error
Status codes:

- 400: Invalid arguments
- 403: Invalid client credentials
- 500: Internal Server Error

## /api/user

### Description
Create, modify and delete users

### Methods
- GET (Get all users, admin only)
- POST (Create user)
- PUT (Modify username, email or password)
- DELETE (Delete user)

### Authorization
- access_token of the Dashboard

### Arguments
- email (POST, PUT)
- username (POST, PUT)
- user_id (PUT, DELETE)
- password (POST, PUT, DELETE)

### Response

#### Success
POST:
``` json
{
    "status": 201,
    "data": {
        "user_id": "c84f1d1a-bda5-4b5e-afae-04053b48b125"
    }
}
```

DELETE:
``` json
{
    "status": 200
}
```

#### Error
Status codes:

- 400: Invalid arguments
- 403: Invalid access_token
- 403: Insufficient permissions
- 409: User already exists
- 500: Internal Server error

## /api/client

### Description
Create, modify and delete clients

### Methods
- GET: Get all clients (admin only)
- POST: Create client
- PUT: Modify client (**Not implemented**)
- DELETE

### Authorization
- access_token of the Dashboard

### Arguments
- name (POST, PUT)
- redirect_uri (POST)
- client_id (PUT, DELETE)

### Response

#### Success
POST:
``` json
{
    "status": 201,
    "data": {
        "client_id": "002bc44f-7e68-4796-963c-8104302bd07c",
        "client_secret": "m6mGtTQwZizq"
    }
}
```

DELETE:
``` json
{
    "status": 200
}
```

#### Error
Status codes:

- 400: Invalid arguments
- 403: Invalid access_token
- 403: Insufficient permissions
- 409: Client already exists
- 500: Internal Server Error

## /api/client/uri

### Description
Add and remove possible redirect uris of a client. You have to be the Dashboard admin or the admin of the client you want to add/remove the uri.

### Methods
- POST
- DELETE

### Authorization
- access_token of the Dashboard

### Arguments
- client_id: id of the client where the redirect uri should be added/deleted
- redirect_uri

### Response
Status codes:

- 201: redirect_uri added
- 200: redirect_uri removed
- 400: Invalid arguments
- 403: Invalid access_token
- 403: Insufficient permissions
- 500: Internal Server Error

## /api/permission

### Description
Manage client-specific permissions of users. The Dashboard admin can manage all permissions, the client's admins can only manage permissions on their clients.

### Methods
- GET: get all permissions of a user (only the user itself or admin)
- POST (admin only)
- DELETE (only the user itself or admin)

### Authorization
- access token of the Dashboard client

### Arguments
- user_id: defaults to requester's user_id on GET and DELETE (GET optional, POST, DELETE optional)
- client_id (GET optional, POST, DELETE)
- permission (POST, DELETE)

### Response

#### Success
GET, DELETE:

``` json
{
    "status": 200
}
```

POST:

``` json
{
    "status": 201
}
```

#### Error
Status codes:

- 400: Invalid arguments
- 403: Invalid access_token
- 403: Insufficient permissions
- 500: Internal Server Error

## /api/verification

### Description

### Methods
- POST
- PUT (password reset)

### Arguments
- verification_code: POST
- login: PUT

### Response

#### Success
POST:

``` json
{
    "status": 200,
    "data": {
        "email": "user@example.com"
    }
}
```

PUT:

``` json
{
    "status": 200
}
```

#### Error
Status codes:

- 400: Invalid arguments
- 500: Internal Server Error