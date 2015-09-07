### Auth
**Important step: After authenticating, DJ can change song, pause song and resume song.**

Socket event: socket.emit('auth', { key: 'twitter-key', secret: 'twitter-secret' })
```javascript
socket.on('connect', function() {
   socket.emit('auth', { key: '', secret: '' });
   socket.emit('join', { room: '' });
});
```

### Track started
Socket event: socket.emit('new song', { artist: '', album: '', trackName: '' })
```swift
var djRef = Firebase(url:"https://streamjockey.firebaseio.com/channels/\(dj.name)")

let data = ["isLive" : true, "nowPlaying" : ["artist":track.artist!,
    "trackName":track.name!,
    "album":track.album!,
    "duration":track.duration!,
    "popularity":track.popularity!,
    "position":track.position!,
    "uri":track.uri!,
    "timePressedPlay":NSDate.timeIntervalSinceReferenceDate()]]

djRef.updateChildValues(data)
```

### Track paused
Socket event: socket.emit('pause song')
```swift
var djRef = Firebase(url:"https://streamjockey.firebaseio.com/channels/\(dj.name)")
let data = ["isLive":false, "nowPlaying":""]
djRef.updateChildValues(data)
```

### Track started with inline auth
```javascript
socket.emit('auth and new song', { key: 'twitter-key', secret: 'twitter-secret', artist: '', album: '', trackName: '' })
```

### Track paused with inline auth
```javascript
socket.emit('pause song', { key: 'twitter-key', secret: 'twitter-secret' })
```

### Track resume
Socket event: socket.emit('resume song')

### Start audience observers
Socket events:
```javascript
// Re-counting
socket.on('listener count')

// People coming
socket.on('listener joined')

// People leaving
socket.on('listener left')

// Play applause
socket.on('play applause')
```

```swift
// People coming
var djRef = Firebase(url:"https://streamjockey.firebaseio.com/channels/\(dj.name)/listeners/")
djRef.observeEventType(FEventType.ChildAdded, withBlock: { (snapshot) -> Void in
    self.delegate?.liveAudienceMemberDidArrive()
})
// People going
djRef.observeEventType(FEventType.ChildRemoved, withBlock: { (snapshot) -> Void in
    self.delegate?.liveAudienceMemberDidLeave()
})
```

### Start like observer
Socket event:
```javascript
socket.on('like')
socket.on('new like with count') // Useful in Mac OSX app.
```

```swift
var djRef = Firebase(url:"https://streamjockey.firebaseio.com/channels/\(dj.name)/nowPlaying/likes")
djRef.observeEventType(FEventType.ChildAdded, withBlock: { (snapshot) -> Void in
    self.delegate?.liveAudienceMemberDidLike()
})
```

### Live chat, one-way
Socket event:
```javascript
// Always send the whole message, but can be as-you-write.
socket.emit('live chat', {'message':'besked'});
socket.emit('live chat', {'message':'be'}); -> socket.emit('live chat', {'message':'bes'});
```

### Debug info and errors
```javascript
socket.on('reconnect auth now') // Fired when auth session has timed out or auth not established.
socket.on('wrong data') // Fired when passed wrong params to auth events.
socket.on('logged in') // Fired when auth is established.
```

### Update DJ profile with Twitter data
Socket event: **No need, it happens automatically when authenticating.**
```swift
var djRef = Firebase(url:"https://streamjockey.firebaseio.com/djs/\(dj.name)/")
let data:NSDictionary = [
    "uid":dj.name,
    "profile":[
        "profileImageUrl":profileImageUrl,
        "location":location,
        "followers":followers,
        "name":name,
        "utcOffset":utcOffset,
        "timeZone":timeZone]]
djRef.setValue(data)
```