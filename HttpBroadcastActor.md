# HttpBroadcastActor
The `HttpBroadcastActor` (HTTP server) is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that passes through HTTP JSON requests.

## Creating a HttpBroadcastActor
The creation JSON of the HttpBroadcastActor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "httpbroadcast"`. This is the only field in the creating JSON for this actor.
There is no `params` field.

#### Example
```json
{ "type": "httpbroadcast" }
```

## Trigger
The `HttpBroadcastActor` has no trigger implemented.

## Emit
The `HttpBroadcastActor` emits what is supplied (passthrough).

## State
The `HttpBroadcastActor` does not keep a state

## Collect
The `HttpServerActor` does not collect state from other actors.

## Timer
The `HttpBroadcastActor` does not implement a timer action.