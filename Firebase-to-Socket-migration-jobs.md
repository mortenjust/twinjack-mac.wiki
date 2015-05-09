## Start like observer
### Firebase version
```swift
        var djRef = Firebase(url:"https://streamjockey.firebaseio.com/channels/\(dj.name)/nowPlaying/likes")
        djRef.observeEventType(FEventType.ChildAdded, withBlock: { (snapshot) -> Void in
            self.delegate?.liveAudienceMemberDidLike()
        })
```


## Update DJ profile with Twitter data

### Firebase version:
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