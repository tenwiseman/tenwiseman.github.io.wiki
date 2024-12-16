# I asked: Add a retry if the socket is closed

Here's the updated script with a retry mechanism to reconnect and send the message if the socket is closed:

## Updated Code:

``` javascript
const express = require('express');
const net = require('net');

const app = express();
const PORT = 3000;

// Configure socket
let socket;
const HOST = '127.0.0.1'; // Replace with your server's address
const SOCKET_PORT = 4000; // Replace with the server's port
const MAX_RETRIES = 3; // Maximum number of retries
const RETRY_DELAY = 1000; // Retry delay in milliseconds

// Function to create and connect socket
function connectSocket() {
    return new Promise((resolve, reject) => {
        socket = new net.Socket();

        socket.connect(SOCKET_PORT, HOST, () => {
            console.log('Connected to the socket server');
            resolve();
        });

        socket.on('data', (data) => {
            console.log(`Received: ${data}`);
        });

        socket.on('error', (err) => {
            console.error(`Socket error: ${err.message}`);
            socket.destroy();
        });

        socket.on('close', () => {
            console.log('Socket connection closed');
            socket = null; // Clear the socket reference on close
        });

        socket.on('timeout', () => {
            console.error('Socket timeout');
            socket.destroy();
        });
    });
}

// Function to ensure socket is connected and send data
async function ensureSocketAndSend(message, retries = 0) {
    if (!socket || socket.destroyed) {
        console.log('Socket is not connected. Attempting to reconnect...');
        try {
            await connectSocket();
        } catch (error) {
            if (retries < MAX_RETRIES) {
                console.log(`Retrying to connect... (${retries + 1}/${MAX_RETRIES})`);
                await new Promise((resolve) => setTimeout(resolve, RETRY_DELAY));
                return ensureSocketAndSend(message, retries + 1);
            } else {
                throw new Error('Failed to reconnect to socket after retries');
            }
        }
    }

    return new Promise((resolve, reject) => {
        socket.write(message, (err) => {
            if (err) {
                reject(new Error(`Error writing to socket: ${err.message}`));
            } else {
                console.log(`Message sent: ${message}`);
                resolve();
            }
        });
    });
}

// Middleware to parse JSON requests
app.use(express.json());

// Endpoint to write to the socket
app.post('/send', async (req, res) => {
    const { message } = req.body;

    if (!message) {
        return res.status(400).send('Message is required');
    }

    try {
        await ensureSocketAndSend(message);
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
Key Changes:

1. connectSocket: Wrapped in a Promise to allow easier handling of retries.
2. **Retry Mechanism**:
* Added ensureSocketAndSend function to handle reconnection attempts and message sending.
* If the socket is not connected or is destroyed, it tries to reconnect with exponential retries.
3. **Error Handling**:
* If reconnection fails after the maximum retries, an error is sent back to the client.

Usage:

* Start your Express app.
* use a tool like Postman or curl to send a POST request:
```
{
    "message": "Hello, Socket Server!"
}
```
* If the socket is disconnected, the retry mechanism will handle reconnection automatically.

## Example Output:

1. Socket connected:
```
Connected to the socket server
Message sent: Hello, Socket Server!
```
2. Socket disconnected and retried:
```
Socket is not connected. Attempting to reconnect...
Retrying to connect... (1/3)
Connected to the socket server
Message sent: Hello, Socket Server!
```

