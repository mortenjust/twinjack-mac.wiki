## 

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