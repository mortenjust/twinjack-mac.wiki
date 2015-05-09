### Yoyoyo
```swift
if kasse == hat {
    mikrofon=true
}
```


### Post request example
	Test URL: http://twinjack.com/mortenjust
	 
	POST request to https://twinjack.com/new-song
		key: 7173-cjFFSmO7rYTkQ4PobXtKuPilgzH6p6zJ6LfCaGYv1UYMA // Get it from Twitter dynamically
		secret: ncv5pxYAXmmd5hRIwPjNqugJ8BBDWD45SxxsY6VbR5adm // Get it from Twitter
		artist: Ena
		album: Deep seas
		trackName: Deep seas

### Socket.IO example
	// Socket IO example
	https://github.com/nuclearace/Socket.IO-Client-Swift
	let socket = SocketIOClient(socketURL: "https://twinjack.com")
	socket.on("connect") {data, ack in
	    socket.emit("join", {"room": "mortenjust"})
	} 
	socket.on('listener count', function(data) {
	}