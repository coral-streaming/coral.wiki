# HttpClientActor
The `HttpClientActor` (HTTP client) is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that can post information to a specified URL.

## Creating a HttpClientActor
The creation JSON of the HttpClientActor actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"**type**": "httpclient"`. This is the only field in the creating JSON for this actor.

#### Example
```json
{
  "type": "httpclient"
}
```

## Trigger
The `HttpClientActor` is triggered by a JSON with the fields '**url**', '**method**' and '**payload**'.
It will perform a HTTP method on the given url with the given payload message.
Currently the client supports the following HTTP methods:

POST
GET
PUT
DELETE

#### Example
```json
{
  "url": "http://www.google.com",
  "method": "GET",
  "payload": ""
}
```
## Emit
The `HttpClientActor` emits a json with the '**status**', '**header**' and '**body**' of the respons of the http method that was triggered.

## State
The `HttpClientActor` does not keep a state

## Collect
The `HttpClientActor` does not collect state from other actors.

## Timer
The `HttpClientActor` does not implement a timer action.