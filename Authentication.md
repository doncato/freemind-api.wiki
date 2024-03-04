With each request that is submitted to the API server authentication is required.

Authentication can be performed in different ways, but it is always done through HTTP Header
submitted with the POST requests. A useful tool for testing is `cURL`.

There are 3 combinations for authentication:

## API Token
You can authenticate with an API Token which can be generated through the Webinterface (if available) or different options (if available).
This token is then supplied alongside with the username:

- `user` with the username as it's value
- `token` containing the api token

Example:
```sh
curl -X POST -H "user: <USER>" -H "token: <TOKEN>" http://127.0.0.1:8008/xml/fetch
```

## User Password
You can also simply authenticate with your password. In which case it is done as follows:

- `user` with the username as it's value
- `password` with the user-password as it's value

Example
```sh
curl -X POST -H "user: <USER>" -H "password: <PASSWORD>" http://127.0.0.1:8008/xml/fetch
```

## Session
- This feature is **not** available between v1.0.0 and v2.1.0
- This feature **is** available since v2.1.1 (and up until v0.3.0)

Alternatively you can also authenticate with a known session id.

- `user` with the username as it's value
- `session` with the session id as it's value

(In previous versions, up until v0.3.0, the *user id* had to be used instead of the username,
in the version v2.1.1 and later the username is used just like with all authentication schemes above)

Example
```sh
curl -X POST -H "user: <USER>" -H "session: <SESSION_ID>" http://127.0.0.1:8008/xml/fetch
```