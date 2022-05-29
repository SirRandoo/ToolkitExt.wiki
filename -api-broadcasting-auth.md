# Retrieve Broadcast token

Show a single Account if current User has access permissions to it.

**URL** : `/api/broadcasting/auth`

**URL Parameters** : `None`

**Method** : `POST`

**Auth required** : YES | Broadcast Auth Key

**Data**:
```
{
    socket_id: socketId
    channel_name: "private-private." + channelId
}
```

## Success Response

**Condition** : If the token can be decoded and verified

**Code** : `200 OK`

**Content example**

```json
{
    "auth":"290b2ad39f7d58165:8c54592ace5d84055a561fc353f9fb74f95cb8749a5b"
}
```

## Error Responses

**Condition** : If the token is not able to be decoded or verified

**Code** : `200 OK`

**Content** : `Redirect to login page`
