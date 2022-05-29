![NOMS Logo](https://user-images.githubusercontent.com/62612165/170873670-b389870a-1d55-468c-a5f8-f73fd7df4416.png)
# The Server

The Server is the most vital part of the NOMS spec. It contains the backend for the clients to connect to.

### Connecting

To do anything, the client must first connect to the server. The connection process goes as follows:

 - A WebSocket (ws:// or wss://) connection is opened from the client to the server.
 - The server responds with the `OK` status message if no errors occurred, otherwise, it replies with the text `ERR`.
 - If the connection was successful (an `OK` message was received), the client will send to the server a username, and optionally, a password, in the form of `<USERNAME>:<PASSWORD>`. Usernames and passwords cannot contain the `:` character.
 - If the username exists, check the password against a stored password for that username (if passwords are enabled). Otherwise, register a new user with that username and their supplied password.
 - If the user failed to be authenticated, send back the string `BADAUTH`. If the user registered for an account, send the string `REGISTERED`. If the user had the correct credentials, send the string `OKCREDS`. Otherwise, send the string `OKUSERNAME` to let the user join if no password is required.
 - If the user registered or logged in, send back a token in this form: `TOKEN:<token>`. This token will be attached to all future messages from the client to the server. It is now the client's job to store the token.

### Disconnecting

To disconnect from a server, the client should be able to just close the WebSocket connection.