### Create a WebSocket Client and Connect to the Pusher Server

Follow the example on this [gist](https://gist.github.com/hodldeeznuts/dd08feb445c009763919841c59c97a52)

It is just a prototype and I wouldn't say that is what its final implementation should look like.
At this point in your connect you will receive a socket_id. You will need this for the next step.

### Retrieve Pusher authentication token

Before we can subscribe to a channel we need to get the auth token in order to join a private channel.

We can do that by making a GET request to https://tkx-toolkit.jumpingcrab.com/api/broadcasting/auth.

The broadcaster key that we retrieve from the toolkitv1 extension configuration consists of two segments.
`182|RaND0MNumBerSAndLETterS` `.` `channelid`

The first segment is the token and the second segment is the channel id separated by a single period.

Headers
```
Authorization: Bearer + Token
```
Body
```
socket_id: socket_id
channel_name: private-private.channelid
```

If completed correctly you should get a single auth property as a json response. This auth key is what is used to authenticate your pusher connection.

### Subscribing to a private channel
Through the websocket we need to send a pusher event. A pusher event is really just the structure of the json. To subscribe to a private channel we would send the following as plain text.
```
{"event":"pusher:subscribe","data":{"auth":"authKey","channel":"channel_name"}}
```
Inputting the auth key and the channel name string from the previous step.

We should expect an event labeled `pusher_internal:subscription_succeeded` response.

### Testing your connection
You should be logging your messages from the socket in some way. We can send a fake event using the pusher websites debug console.
![image](https://user-images.githubusercontent.com/48038528/170849506-5ca4dc36-b095-4f12-87b1-d356836d9cd3.png)

