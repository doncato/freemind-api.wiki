Clients that want to work with the Freemind API Server will do so by sending requests to
various endpoints. The available endpoints and their proper use is described on this page.

All endpoints support only the POST request. For authentication two headers should be
provided within the request:
- The `token` with the api access token as it's value
- The `user` with the username as it's value

A useful tool for testing is `cURL` one could perform an example request with it like this:
```
curl -X POST -H "user: <USER>" -H "token: <TOKEN>" http://127.0.0.1:8008/xml/fetch
```
How to work with tokens and users will be described on a different page

## XML Fetch
The `/xml/fetch` endpoint is a simple on. It expects no body and returns a full XML document on the authenticated user
in the response body. If there was no XML document available to the server it returns a minimal version.

## XML Update
The `/xml/update` endpoint accepts a full XML document and saves it. It is used to push changes to the server. The document
is provided via the request body. The Server performs a sort of validation before it is accepted, if the validation fails no changes will be performed. The validation performed is the same that is done when using the `/xml/validate` endpoint.

## XML Validate
The `/xml/validate` endpoint works similar to the update endpoint (in the sense that it accepts a full XML Document via the body). It then validates the requested body. Please Note that the validation is little guarantee for anything. But it checks that
exactly one *registry* is present and that each *entry* / *directory* has an unique id. This endpoint is supposed to be a kind of dry-test for the update endpoint, as it will never perform any actual changes to the stored data.

## XML Get By ID
The `/xml/get_by_id/{id}` endpoint accepts an id inserted at the end and will return a partial XML Document containing only the entry or directory which matches the given id