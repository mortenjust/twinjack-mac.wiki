### Track started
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
```swift
var djRef = Firebase(url:"https://streamjockey.firebaseio.com/channels/\(dj.name)")
let data = ["isLive":false, "nowPlaying":""]
djRef.updateChildValues(data)
```

### Start audience observers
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
```swift
        var djRef = Firebase(url:"https://streamjockey.firebaseio.com/channels/\(dj.name)/nowPlaying/likes")
        djRef.observeEventType(FEventType.ChildAdded, withBlock: { (snapshot) -> Void in
            self.delegate?.liveAudienceMemberDidLike()
        })
```


### Update DJ profile with Twitter data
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