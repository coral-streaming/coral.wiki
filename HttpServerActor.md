# HttpServerActor
The `HttpServerActor` (HTTP server) is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that passes through HTTP JSON requests.

## Creating a HttpServerActor
The creation JSON of the HttpServerActor actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "httpserver"`. This is the only field in the creating JSON for this actor.
There is no `params` field.

#### Example
```json
{ "type": "httpserver" }
```

## Trigger
The `HttpServerActor` has no trigger implemented.

## Emit
The `HttpServerActor` emits what is supplied (passthrough).

## State
The `HttpServerActor` does not keep a state

## Collect
The `HttpServerActor` does not collect state from other actors.

## Timer
The `HttpServerActor` does not implement a timer action.