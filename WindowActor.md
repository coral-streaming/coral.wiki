# WindowActor
The `WindowActor` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that enables windowing of events based on count or time. The actor receives individual events but, depending on the settings, waits until a certain time or a certain number of events have been received and then emits a list of the received items.

## Creating a WindowActor
The creation JSON of the WindowActor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `type: window"`.
The `params` value is a JSON with a single field:

field  | type |    | description
:----- | :---- | :--- | :------------
`method` | String | required | The method of windowing to use, either "count" or "time"
`number` | Int | required | The number of seconds (in the case of method == "time") or number of events (in the case of method == "count")
`sliding` | Int | not required | The number of events a window should slide. For instance, when 

#### Creation example
```json
{
  "type": "cassandra",
  "seeds": ["10.0.0.1", "10.0.0.2"],
  "keyspace": "keyspacename"
}
```
This will create a CassandraActor connecting to any of the nodes 10.0.0.1 or 10.0.0.2 to keyspace "keyspacename".

## Trigger
The `CassandraActor` only executes CQL statements on request through the shunt procedure (a single trigger-emit redirected to a requesting actor).

## Emit
The `CassandraActor` emits a JSON object which format depends on the type of query and the result of the query.
When the query is 

## State
The `CassandraActor` returns its state as follows:

field |type| description
:--- | :--- | :---
`connected` | boolean | Whether there is still an active connection to the Cassandra database at the time of collecting the state.
`keyspace` | String | The name of the keyspace the actor is currently connected to.
`schema` | Array | A JSON representation of the schema of the keyspace currently connected to.

An example of a schema is as follows:
```json
{
  "connected": true,
  "keyspace": "keyspacename",
  "schema": [{
     "table1": [
       { "column1": "text" },
       { "column2": "int" },
       { "column3": "float" }], 
     { "table2": [
       { "col1": "float" },
       { "col2": "int" }]
  }]
}
```
