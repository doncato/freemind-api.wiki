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
**As of version 1.0.0 this feature is not available**

Alternatively you can also authenticate with a known session id. However here you need the
**user id** instead of the username:

- `user` with the user *id* as it's value
- `session` with the session id as it's value

Example
```sh
curl -X POST -H "user: <ID>" -H "session: <SESSION_ID>" http://127.0.0.1:8008/xml/fetch
```