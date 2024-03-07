## TCPClient
For version: 1.0.1
### Variables:
* IsListening -> Says if the client is still listening for incoming data from server
### Functions:
* async Connect(ipaddress, port) -> Connects to server on 'ipaddress:port'
* Disconnect() -> Disconnects from currently connected server
* async Send(data) -> Sends byte[] data to currently connected server
### Events:
* OnDataReceived -> Activates when data has been received