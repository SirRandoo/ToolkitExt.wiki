Broadcasted Events are data messages that are meant for the private pusher socket. Events initiated by gameclient are only broadcasted to dashboard.

# Broadcaster Live Update

Sends the current status of a broadcaster

**Condition** : When a broadcaster goes live or offline

**Broadcasted As** : `App\Events\BroadcasterLiveUpdate`

**Broadcasted To** : `dashboard`

**Data**:
```json
{
  "provider_id": "123456789",
  "is_live": "bool"
}
```


# Viewer Voted

Sends a array of attributes for the vote

**Condition** : When a viewer submits a valid vote

**Broadcasted As** : `App\Events\ViewerVoted`

**Broadcasted To** : `gameclient`, `dashboard`

**Data**:
```json
{
  "provider_id": "123456789",
  "poll_id": "151",
  "value": "c154a046-64c4-4756-9774-b97affbe5663"
}
```

# Poll Settings Update

Sends a array of attributes off poll settings

**Condition** : When a broadcasters poll settings are updated

**Broadcasted As** : `App\Events\PollSettingsUpdate`

**Broadcasted To** : `gameclient`, `dashboard`

**Data**:
```json
{
  "provider_id": "123456789",
  "duration": 5,
  "interval": 10
}
```

# Queued Poll Created

Sends a array of attributes off a queued poll

**Condition** : When a broadcasters polls a queue

**Broadcasted As** : `App\Events\QueuedPollCreated`

**Broadcasted To** : `gameclient`, `dashboard`

**Data**:
```json
{
  "id": 5,
  "title": null,
  "options": [
    {
      "def_name": "testEvent5",
      "mod_id": "hodlsawesomemod",
      "label": "Angry Turtles"
    },
    {
      "def_name": "testEvent6",
      "mod_id": "hodlsawesomemod",
      "label": "Massive Drop Raid"
    }
  ],
  "length": 2,
  "delay": null,
  "validated": 0
}
```

# Queued Poll Delete

Sends an id and provider_id of the deleted queued poll

**Condition** : When a broadcasters deletes a poll from queue

**Broadcasted As** : `App\Events\QueuedPollDeleted`

**Broadcasted To** : `gameclient`, `dashboard`

**Data**:
```json
{
  "id": 1,
  "providerId": "123456789"
}
```

# Queued Poll Validated

Sends id, validation info, and created by id

**Condition** : When a game client validates a queued poll

**Broadcasted As** : `App\Events\QueuedPollValidated`

**Broadcasted To** : `dashboard`

**Data**:
```json
{
  "id": 1,
  "validated": "0|1",
  "validation_error": "nullable|string",
  "created_by_id": 1
}
```

# Poll Created

Sends attributes of active poll

**Condition** : When a game client activates a poll

**Broadcasted As** : `App\Events\PollCreated`

**Broadcasted To** : `dashboard`

**Data**:
```json
{
  "id": 5,
  "title": null,
  "options": [
    {
      "def_name": "testEvent5",
      "mod_id": "hodlsawesomemod",
      "label": "Angry Turtles"
    },
    {
      "def_name": "testEvent6",
      "mod_id": "hodlsawesomemod",
      "label": "Massive Drop Raid"
    }
  ],
  "length": 2,
  "delay": null,
  "validated": 0
}
```

# Poll Delete

Sends id of deleted poll

**Condition** : When a game client deletes a poll

**Broadcasted As** : `App\Events\PollDeleted`

**Broadcasted To** : `dashboard`

**Data**:
```json
{
  "id": 1,
  "providerId": "123456789"
}
```