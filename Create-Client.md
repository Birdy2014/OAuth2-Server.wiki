## Register a new client

Use the "client" command or the dashboard as admin to obtain a client id and client secret

### Add redirect uris

Use the "uri" command or the dashboard

## Client side

### 1. Get an authorization code

Redirect to /authorize

Arguments:
- client_id
- redirect_uri: the uri where the user gets redirect back to. Must be registered in the server.
- state: random string that gets sent back to the client (optional)

The user is redirected to the redirect_uri with the following arguments:
- authorization_code
- state (only if specified before)

### 2. Get a refresh token and access token

See [/api/token](https://github.com/Birdy2014/OAuth2-Server/wiki/REST-API#apitoken)

Save the refresh token permanently until the user logs out

### 3. Make a request to your resource server

Authorization header includes access_token

Respond 403 if the access token is invalid

### 4. Get a new access token if the old one isn't valid anymore

See [/api/token](https://github.com/Birdy2014/OAuth2-Server/wiki/REST-API#apitoken)

## Server side

### Validate the access_token

See [/api/token_info](https://github.com/Birdy2014/OAuth2-Server/wiki/REST-API#apitoken_info)