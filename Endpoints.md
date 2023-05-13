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

## XML Filter Name & Value
The `/xml/filter/{name}/{value}` endpoint returns only entries and directories (aka. elements) which contain a sub-node with the supplied name and value. You can provide an asterisk (`*`) as a wildcard in the value to match only names.

This function should (and most likely will) also match sub-sub-nodes etc. (e.g.: a search for the name 'pick' and an entry with the structure 'entry->note->meta->pick' will match the entry (same goes for directories))

## XML Priority Helper
There are the following helpers for priorities:

**(Note that the 'highest' priority (e.g. the most important task) has the lowest priority value)**

- `/xml/priority/{priority}`
- `/xml/priority/highest`

All of these filter elements by their `priority` sub-node (these endpoints use the same function as the filter endpoint, so both have similar behavior). Obviously these endpoints only return elements which have a 'priority' sub-node set with a valid value in it.

The `highest` endpoint will first find the lowest value of all priority sub-nodes and will then only return nodes whose priority matches
the found value

The `{priority}` endpoint will accept a custom numerical value. It will then filter only for events which numerical priority is lower or equal
than the provided one.

## XML Due helpers
There are the following helpers for due dates:
`/xml/due/over`
`/xml/due/today`
`/xml/due/tomorrow`
`/xml/due/in/{start}/{end}`

All of these filter elements by their `due` sub-node (these endpoints use the same function as the filter endpoint, so both have similar behavior). Obviously these endpoints only return elements which have a 'due' sub-node set with a valid value in it.

The 'over' endpoint returns all elements which due date was in the past (before the current day at midnight).

The 'today' endpoint returns all elements which due is on the current day and the 'tomorrow' endpoint only returns elements which due date is on tomorrow.

With the last endpoint you can specify your own range as two UNIX timestamps, any elements which due date falls in between the supplied start and end is returned. The UNIX timestamp is worked with as a u32. If `0` is supplied as the end value it is replaced with the maximum value. Meaning if you'd wish to catch all elements with any due date you could do so with `/xml/due/in/0/0` 