# I asked: Wrap this code in a class

Here's the code refactored into a class-based structure. This encapsulates the socket logic and provides a cleaner way to manage connections and send messages.

## Refactored Code:

``` javascript
const express = require('express');
const net = require('net');

class SocketClient {
    constructor(host, port, maxRetries = 3, retryDelay = 1000) {
        this.host = host;
        this.port = port;
        this.maxRetries = maxRetries;
        this.retryDelay = retryDelay;
        this.socket = null;
    }

    // Connect to the socket server
    connectSocket() {
        return new Promise((resolve, reject) => {
            this.socket = new net.Socket();

            this.socket.connect(this.port, this.host, () => {
                console.log('Connected to the socket server');
                resolve();
            });

            this.socket.on('data', (data) => {
                console.log(`Received: ${data}`);
            });

            this.socket.on('error', (err) => {
                console.error(`Socket error: ${err.message}`);
                this.socket.destroy();
            });

            this.socket.on('close', () => {
                console.log('Socket connection closed');
                this.socket = null;
            });

            this.socket.on('timeout', () => {
                console.error('Socket timeout');
                this.socket.destroy();
            });

            this.socket.on('end', () => {
                console.log('Socket ended');
                this.socket = null;
            });
        });
    }

    // Ensure the socket is connected, with retry logic
    async ensureSocketAndSend(message, retries = 0) {
        if (!this.socket || this.socket.destroyed) {
            console.log('Socket is not connected. Attempting to reconnect...');
            try {
                await this.connectSocket();
            } catch (error) {
                if (retries < this.maxRetries) {
                    console.log(`Retrying to connect... (${retries + 1}/${this.maxRetries})`);
                    await new Promise((resolve) => setTimeout(resolve, this.retryDelay));
                    return this.ensureSocketAndSend(message, retries + 1);
                } else {
                    throw new Error('Failed to reconnect to socket after retries');
                }
            }
        }

        return new Promise((resolve, reject) => {
            this.socket.write(message, (err) => {
                if (err) {
                    reject(new Error(`Error writing to socket: ${err.message}`));
                } else {
                    console.log(`Message sent: ${message}`);
                    resolve();
                }
            });
        });
    }
}

// Initialize the socket client and Express app
const app = express();
const PORT = 3000;
const HOST = '127.0.0.1'; // Replace with your server's address
const SOCKET_PORT = 4000; // Replace with the server's port
const socketClient = new SocketClient(HOST, SOCKET_PORT);

// Middleware to parse JSON requests
app.use(express.json());

// Endpoint to send messages
app.post('/send', async (req, res) => {
    const { message } = req.body;

    if (!message) {
        return res.status(400).send('Message is required');
    }

    try {
        await socketClient.ensureSocketAndSend(message);
        res.send('Message sent successfully');
    } catch (error) {
        console.error(error.message);
        res.status(500).send(error.message);
    }
});

// Start the Express server
app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```
## Key Changes:

1. **Encapsulation in SocketClient Class**:
        Manages the socket connection, reconnection, and sending messages.
        Provides clean, reusable methods like connectSocket and ensureSocketAndSend.

2. **Express Integration**:
        The SocketClient instance is used within the route handler to send messages.
        Keeps the Express server code decoupled from socket logic.

3. **Configurable Parameters**:
        maxRetries and retryDelay are configurable via the SocketClient constructor.

## **Usage**:

1. Start the app with node app.js.
2. Send a POST request to http://localhost:3000/send with a JSON body like:
```
{
    "message": "Hello, Socket Server!"
}
```
3. The SocketClient class will handle connection retries and message sending.

## Example Output:
1. On successful connection:
Connected to the socket server
Message sent: Hello, Socket Server!
2. On retry due to socket disconnection:
```
Socket is not connected. Attempting to reconnect...
Retrying to connect... (1/3)
Connected to the socket server
Message sent: Hello, Socket Server!
```


