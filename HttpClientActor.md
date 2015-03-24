# HttpClientActor
The `HttpClientActor` (HTTP client) is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that can post information to a specified URL.

## Creating a HttpClientActor
The creation JSON of the HttpClientActor actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "httpclient"`. This is the only field in the creating JSON for this actor.
The `params` field has the following value:

field  | type | required | description
:----- | :---- | :--- | :------------
`url` | string | yes | the name of the URL to post to


#### Example
```json
{
  "type": "httpclient",
  "params": { "url": "http://example.com/api/events/" }
}
```

## Trigger
The `HttpClientActor` is triggered by a JSON with the field `outlier` (to be generalized).
If the outlier field is `true` it will post the received JSON to the specified URL.

## Emit
The `HttpClientActor` emits nothing.

## State
The `HttpClientActor` does not keep a state

## Collect
The `HttpClientActor` does not collect state from other actors.

## Timer
The `HttpClientActor` does not implement a timer action.