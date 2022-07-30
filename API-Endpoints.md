# Retrieve Broadcast token

Return an auth key for a private channel if the token provided verifies channel ownership.

**URL** : `/api/broadcasting/auth`

**URL Parameters** : `None`

**Method** : `POST`

**Auth required** : YES | Broadcaster Key

**Data**:
```json
{
    "socket_id": "socketId"
    "channel_name": "private-gamelcient.+channelId" 
}
```

## Success Response

**Condition** : If the token can be decoded and verified

**Code** : `200 OK`

**Content example**

```json
{
    "auth":"290b2ad39f7d58165:8c54592ace5d84055a561fc353f9fb74f95cb8749a5b",
    "channel_data": "{\"user_id\":\"54\",\"user_info\":{\"name\":\"broadcaster\"}}"
}
```

## Error Responses

**Condition** : If the token is not able to be decoded or verified

**Code** : `200 OK`

**Content** : `Redirect to login page`


# Create Poll

Create a new poll if one doesn't already exist

**URL** : `/api/broadcasting/polls/create`

**URL Parameters** : `None`

**Method** : `POST`

**Auth required** : YES | Broadcaster Key

**Data**:
```json
{
    "title": "Lorem Ipsum",
    "length": 2, // minutes (integer)
    "options": [
        {
            "value": "option-1",
            "label": "Option 1",
            "tooltip": "lorem ipsum"
        },
        {
            "value": "option-2",
            "label": "Option 2",
            "tooltip": "lorem ipsum"
        }
    ]
}
```

## Success Response

**Condition** : If a poll doesn't exist for the current channel and the poll data can be validated

**Code** : `200 OK`

**Content example**

```json
{
    "provider_id": "123456789",
    "title": "Lorem Ipsum",
    "options": [
        {
            "value": "option-1",
            "label": "Option 1"
        },
        {
            "value": "option-2",
            "label": "Option 2"
        }
    ],
    "length": 2,
    "end_time": 1654313206,
    "updated_at": "2022-06-04T03:24:46.000000Z",
    "created_at": "2022-06-04T03:24:46.000000Z",
    "id": 139
}
```

## Error Responses

**Condition** : If the data of the poll can not be validated

**Code** : `200 OK`

**Content**
```json
{
    "error": "There were some issues validating poll data",
    "data": [
        "The options.0.label field is required when options.0.value is present."
    ]
}
```

**Condition** : If a poll for the provider_id already has an active poll

**Code** : `200 OK`

**Content**
```json
{
    "error": "cannot create multiple polls",
    "data": {
        "info about current poll...."
    }
}
```

# Delete Poll

Create a new poll if one doesn't already exist

**URL** : `/api/broadcasting/polls/delete`

**URL Parameters** : `None`

**Method** : `DELETE`

**Auth required** : YES | Broadcaster Key

## Success Response

**Condition** : If a poll exists then delete it

**Code** : `200 OK`

**Content**
```json
{
    "votes": [
        {
            "provider_id": "123456789",
            "value": "option-1"
        }
    ]
}
```

## Error Responses

**Condition** : If a poll does not exist for the current channel

**Code** : `205 OK`

# Poll Settings

Get an instance of PollSettings for the providerId

**URL** : `/api/settings/polls/{providerId}`

**URL Parameters** : `None`

**Method** : `GET`

**Auth required** : NO

## Success Response

**Condition** : If poll settings exist for provided providerId

**Code** : `200 OK`

**Content**
```json
{
    "provider_id": "123456789",
    "duration": "integer (minutes)",
    "interval": "integer (minutes)",
    "automated_polls": "boolean"
}
```

# Initialize IncidentDefs

Sync the servers list of incidentDefs to match the mod packs incidentDefs

**URL** : `/api/initialize/incident-defs/update`

**URL Parameters** : `None`

**Method** : `POST`

**Auth required** : YES | Broadcaster Key

**Data**:
```json
[
    {
        "def_name": "testEvent",
        "mod_id": "hodlsawesomemod",
        "label": "Test Event",
        "description": "This is an awesome event that will occur in a colony of pawns. (optional)"
    },
]
```

## Success Response

**Condition** : If the validation succeeds

**Code** : `200 OK`

**Content example**

```json
{
    "success":"Incident Defs updated"
}
```

## Error Responses

**Condition** : Tried to post more than 250 incidentDefs at a time or the new incidentDefs would allow the user to have more than 500 records.

**Code** : `200 OK`

**Content** : 
```json
{
    "error":"Too many incident definitions"
}
```

# Validate Queued Poll

Return a validation response to a queued poll request

**URL** : `/api/broadcasting/polls/queue/update/{id}`

**URL Parameters** : `None`

**Method** : `POST`

**Auth required** : YES | Broadcaster Key

**Data**:
```json
[
    {
        "validated": false,
        "validation_error": "Event is not possible",
    },
]
```

**Validation Rules**:
* validated: "required|boolean"
* validation_error: "nullable|string|max:255"

## Success Response

**Condition** : If the validation succeeds

**Code** : `200 OK`

**Content example**

```json
{
    "success":"Poll validated successfully"
}
```

## Error Responses

**Condition** : The validation request cannot be validated

**Code** : `400 BAD REQUEST`

**Content** : 
```json
{
    "error": "There was an error validating the poll",
    "message": "validated must be of type boolean"
}
```

# Delete Queued Poll

Return a validation response to a queued poll request

**URL** : `/api/broadcasting/polls/queue/delete/{id}`

**URL Parameters** : `None`

**Method** : `DELETE`

**Auth required** : YES | Broadcaster Key


## Success Response

**Condition** : If the validation succeeds

**Code** : `200 OK`

**Content example**

```json
{
    "success":"Poll deleted successfully"
}
```

## Error Responses

**Condition** : The requested resource could not be found

**Code** : `404 NOT FOUND`

# Get Queued Polls

Return all queued polls

**URL** : `/api/broadcasting/polls/queue/index/{providerId}`

**URL Parameters** : `page`

**Method** : `GET`

**Auth required** : YES | Broadcaster Key


## Success Response

**Condition** : If QueuedPolls exist

**Code** : `200 OK`

**Content example**

```json
{
    "current_page": 1,
    "data": [
        {
            "id": 2,
            "title": "What event should happen next?",
            "options": [
                {
                    "def_name": "animalsWanderIn",
                    "mod_id": "core",
                    "label": "Animals Wander In"
                },
                {
                    "def_name": "manInBlack",
                    "mod_id": "core",
                    "label": "Man In Black"
                }
            ],
            "length": 2,
            "delay": null,
            "validated": 0,
            "validation_error": null,
            "created_by_id": 1,
            "provider_id": "124055459",
            "created_at": "2022-07-04T04:24:18.000000Z",
            "updated_at": "2022-07-04T04:24:18.000000Z"
        },
    ],
    "next_page_url": "http://toolkit-ext.com/api/broadcasting/polls/queue/index/124055459?page=2",
    "path": "http://toolkit-ext.com/api/broadcasting/polls/queue/index/124055459",
    "per_page": 10,
    "prev_page_url": null,
    "to": 6,
    "total": 6
}
```

