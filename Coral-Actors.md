# Coral Actors

## Coral actor types
The following Coral Actors for stream transformations are defined:

name         | class
:----------- | :----
`cassandra`  | [CassandraActor](https://github.com/coral-streaming/coral/wiki/CassandraActor)
`fsm`        | FsmActor
`group`      | [GroupByActor](https://github.com/coral-streaming/coral/wiki/GroupByActor)
`httpclient` | [HttpClientActor](https://github.com/coral-streaming/coral/wiki/HttpClientActor)
`httpserver` | [HttpServerActor](https://github.com/coral-streaming/coral/wiki/HttpServerActor)
`lookup`     | [LookupActor](https://github.com/coral-streaming/coral/wiki/LookupActor)
`stats`      | [StatsActor](https://github.com/coral-streaming/coral/wiki/StatsActor)
`threshold`  | [ThresholdActor](https://github.com/coral-streaming/coral/wiki/ThresholdActor)
`zscore`     | [ZscoreActor](https://github.com/coral-streaming/coral/wiki/ZscoreActor)

## Creating a Coral actor
The JSON to create a Coral Actor contains the following fields:

field     | type     |          | description
:-------- | :------- | :------- | :------------
`type`    | string   | required | the name of the actor
`params`  | json     | required | _depends on the actor_
`timeout` | json     | optional | _timeout JSON_
`group`   | json     | optional | _group by JSON_

The _timeout JSON_ is defined as follows:

field | type |      | description
:---- | :--- | :--- | :---------
`mode`     | string | required | "continue" for continuing timer events; "exit" for act-once timer behavior
`duration` | string | required | the duration of the timer in seconds

The _group by JSON_ is defined with a single field:

field | type   |          | description
:---- | :----- | :------- | :---------
`by`  | string | required | the value is the name of a field in the stream JSON

### Example
Create the statistics actor with a timer action every 60 seconds.
Group the statistics by the value of the trigger-field `tag`.
```json
{ "type":"stats",
  "timeout": {
    "duration": 60,
    "mode": "continue"
  },
  "params": {
    "field": "amount"
  },
  "group": {
    "by": "tag"
  }
}
```

## Trigger
#### Example
```json
{ "input":
  { "trigger":
    { "in":
      { "type": "actor",
        "source": 1
      }
    }
  }
}
```