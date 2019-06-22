## Endpoints

- [/api/authorize](#apiauthorize)
- [/api/token](#apitoken)
- [/api/token_info](#apitoken_info)
- [/api/user](#apiuser)
- [/api/client](#apiclient)
- [/api/client/uri](#apiclienturi)
- [/api/permission](#apipermission)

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
``` js
{
    status: 201,
    data: {
        authorization_code: [string]
    }
}
```

#### Error

Status codes:

- 400: missing arguments
- 403: Invalid login, password, client_uri or redirect_uri
- 500: Server error

``` js
{
    status: [status code]
}
```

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
``` js
{
    status: 201,
    data: {
        access_token: [string],
        refresh_token: [string],
        expires: [unix timestamp]
    }
}
```

DELETE:
``` js
{
    status: 200
}
```

#### Error
Status codes:

- 401: Invalid authorization_code, refresh_token or access_token
- 400: Invalid grant_type or missing arguments
- 500: Server error
``` js
{
    status: [status code]
}
```

## /api/token_info

### Description
Get information about the access_token and the user. Used by the ressource server

### Methods
- POST

### Authorization
Basic Auth: client_id, client_secret

### Arguments
- access_token

### Response

#### Success
Active token:
``` js
{
    status: 200,
    data: {
        active: true,
        user_id: [string],
        username: [string],
        email: [string],
        permissions: [array]
    }
}
```

Inactive token:
``` js
{
    status: 200,
    data: {
        active: false
    }
}
```

#### Error
Status codes:

- 400: missing arguments
- 401: Invalid client_id or client_secret
- 500: Server error
``` js
{
    status: [status code]
}
```

## /api/user

### Description
Create, modify and delete users

### Methods
- POST (Create user)
- PUT (Modify username, email or password)
- DELETE (Delete user)

### Authorization
- access_token of the Dashboard

### Arguments
- email: (POST, PUT)
- username (POST, PUT)
- user_id (PUT, DELETE)
- password (POST, PUT, DELETE)

### Response

#### Success
POST:
``` js
{
    status: 201,
    data: {
        user_id: [string]
    }
}
```

DELETE:
``` js
{
    status: 200
}
```

#### Error
Status codes:

- 409: email already exists
- 400: Invalid email or missing arguments
- 500: Server error
``` js
{
    status: [status code]
}
```

## /api/client

### Description
Create, modify and delete clients

### Methods
- POST (Create client)
- PUT (Modify client) (**Not implemented**)
- DELETE (Delete client)

### Authorization
Basic auth: user_id, password (Maybe change to dashboard access_token in the future)

### Arguments
- name (POST, PUT)
- redirect_uri (POST)
- client_id (PUT, DELETE)

### Response

#### Success
POST:
``` js
{
    status: 201,
    data: {
        client_id: [string],
        client_secret: [string]
    }
}
```

DELETE:
``` js
{
    status: 200
}
```

#### Error
Status codes:

- 400: missing arguments
- 403: Invalid authorization
- 409: Client with the same name already exists
- 500: Server error
``` js
{
    status: [status code]
}
```

## /api/client/uri

### Description
Add and remove possible redirect uris of a client. You have to be the Dashboard admin or the admin of the client you want to add/remove the uri.

### Methods
- POST: Add redirect_uri
- DELETE: remove redirect_uri

### Authorization
access_token of the Dashboard

### Arguments
- client_id: id of the client where the redirect uri should be added/deleted
- redirect_uri

### Response
Status codes:

- 201: redirect_uri added
- 200: redirect_uri removed
- 400: missing arguments
- 403: invalid access_token or insufficient permissions
- 500: Server error
``` js
{
    status: [status code]
}
```

## /api/permission

### Description
Manage client-specific permissions of users. The Dashboard admin can manage all permissions, the client's admins can only manage permissions on their clients.

### Methods
- GET: get all permissions of a user (only the user itself or admin)
- POST: add permission (admin only)
- DELETE: remove permission (only the user itself or admin)

### Authorization
access token of the Dashboard client

### Arguments
- user_id: defaults to requester's user_id on GET and DELETE (GET optional, POST, DELETE optional)
- client_id (GET optional, POST, DELETE)
- permission (POST, DELETE)

### Response

#### Success
Status codes:

- 200 (GET, DELETE)
- 201 (POST)
``` js
{
    status: [status code]
}
```

#### Error
Status codes:

- 400: missing arguments
- 403: invalid access_token or insufficient permissions
- 500: Server error
``` js
{
    status: [status code]
}
```