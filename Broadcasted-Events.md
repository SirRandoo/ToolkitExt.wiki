Broadcasted Events are data messages that are meant for the private pusher socket.

# Viewer Voted

Sends a array of attributes for the vote

**Condition** : When a viewer submits a valid vote

**Broadcasted As** : viewer-voted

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

**Broadcasted As** : pollsettings-update

**Data**:
```json
{
  "provider_id": "123456789",
  "duration": 5,
  "interval": 10
}
```
