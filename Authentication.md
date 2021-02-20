Authenticating with the Hanas API uses a [JWT](jwt.io) token in the [Authorization header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization), using the Bearer authentication method.

To make an authenticated request, starting from not having an account or being logged in:
1. Send a `POST` request to `/user` with a username and password.
```json
{
    "username": "username",
    "password": "v3ry$ecurep4ssw0rd"
}
```
This will respond with the new user.

2. Send a `POST` request to `/user/:username/session` with the same username and password. The shape of the JSON is identical. This will return a response that looks similar to this:
```json
{
    "accessToken": "eyJhb... (JWT cut for brevity) ...YKcXLgxbciZg",
    "refresh": {
        "id": "Sh4kj32",
        "refreshToken": "eyJhb... (JWT cut for brevity) ...C25Aq9g"
    },
    "user": {  ...  }
}
```
3. Use the access token to make authenticated requests by setting the `Authorization` HTTP header to `Bearer $(accessToken)`, replacing `$(accessToken)` with the access token. By default, an access token is valid for five minutes, but cannot be revoked.

4. To get a fresh access token, instead of making a new session, you can use the refresh token and ID. Send a `POST` request to `/user/:username/session` with them like this:
```json
{
    "id": "Sh4kj32",
    "refreshToken": "eyJhb... (JWT cut for brevity) ...C25Aq9g"
}
```
This will return a response like this:
```json
{
    "accessToken": "eyJhb... (JWT cut for brevity) ...5ODQyNCw"
}
```
A refresh token lasts for thirty days by default. However, you can revoke the refresh token by deleting the session. This is analogous to logging out.

5. To log out, or delete the session, make an authenticated `DELETE` request to `/user/:username/session/:id`, where :id is the "id" value from the refresh object. This will invalidate the refresh token.