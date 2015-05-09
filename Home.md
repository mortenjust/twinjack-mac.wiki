
### Socket.IO example
	// Socket IO example
	https://github.com/nuclearace/Socket.IO-Client-Swift
	let socket = SocketIOClient(socketURL: "https://twinjack.com")
	socket.on("connect") {data, ack in
	    socket.emit("join", {"room": "mortenjust"})
	} 
	socket.on('listener count', function(data) {
	}