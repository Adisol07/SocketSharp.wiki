## TCPServer
For version: 1.0.1
### Variables:
* IsListening -> Says if the server is still listening for incoming data from clients
* Clients -> List of all connected clients
### Functions:
* Start() -> Starts server and starts listening
* Stop() -> Stops server and stops listening
* async Send(client, data) -> Sends data to specified client
### Events:
* OnClientConnected -> Activates when client connects. Provides: Client
* OnClientDisconnected -> Activates when client disconnects. Provides: Client
* OnDataReceived -> Activates when data has been received from some client. Provides: Client and Data