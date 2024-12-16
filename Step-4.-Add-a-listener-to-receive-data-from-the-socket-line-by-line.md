# I asked: Add a listener to receive data from the socket line by line

To receive data from the socket line by line, you can use a package like readline to process incoming data efficiently. Here's the updated class-based script with a listener that handles data line by line:

## Updated Code:
``` javascript
const express = require('express');
const net = require('net');
const readline = require('readline');

class SocketClient {
    constructor(host, port, maxRetries = 3, retryDelay = 1000) {
        this.host = host;
        this.port = port;
        this.maxRetries = maxRetries;
        this.retryDelay = retryDelay;
        this.socket = null;
        this.lineReader = null;
        this.onLineCallback = null; // Callback for line-by-line data
    }

    // Connect to the socket server
    connectSocket() {
        return new Promise((resolve, reject) => {
            this.socket = new net.Socket();

            this.socket.connect(this.port, this.host, () => {
                console.log('Connected to the socket server');
                this.setupLineReader(); // Initialize line reader when connected
                resolve();
            });

            this.socket.on('error', (err) => {
                console.error(`Socket error: ${err.message}`);
                this.socket.destroy();
            });

            this.socket.on('close', () => {
                console.log('Socket connection closed');
                this.socket = null;
                this.lineReader = null; // Clear the line reader
            });

            this.socket.on('timeout', () => {
                console.error('Socket timeout');
                this.socket.destroy();
            });
        });
    }

    // Set up the line-by-line reader
    setupLineReader() {
        if (this.socket) {
            this.lineReader = readline.createInterface({
                input: this.socket,
            });

            this.lineReader.on('line', (line) => {
                console.log(`Received line: ${line}`);
                if (this.onLineCallback) {
                    this.onLineCallback(line); // Invoke callback for each line
                }
            });
        }
    }

    // Ensure the socket is connected and send data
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

    // Set callback to handle received lines
    setLineCallback(callback) {
        this.onLineCallback = callback;
    }
}

// Initialize the socket client and Express app
const app = express();
const PORT = 3000;
const HOST = '127.0.0.1'; // Replace with your server's address
const SOCKET_PORT = 4000; // Replace with the server's port
const socketClient = new SocketClient(HOST, SOCKET_PORT);

// Set up a listener for incoming lines from the socket
socketClient.setLineCallback((line) => {
    console.log(`Processed line: ${line}`);
    // Add any additional processing logic here
});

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
Key Changes:

1. Line-by-Line Reader Setup:
* Added the readline package to process incoming socket data line by line.
* Configured readline.createInterface to read from the socket's input stream.
2. Callback for Line Processing:
* Added a setLineCallback method in the SocketClient class to allow external handlers to process lines.
3. Processing Received Data:
* Each line is logged and passed to the callback function if one is set.

## Usage:

1. Start the Express app and the socket server.
1. The socket server should send messages with newline delimiters (\n) to ensure proper line-by-line processing.
1. Use the /send endpoint to send data to the socket.
1. When the socket server sends data, it will be processed line by line and logged or handled by the provided callback.

## Example Output:

1. Sending data:
```
Connected to the socket server
Message sent: Hello, Socket Server!
```
2. Receiving data line by line:
```
Received line: Welcome to the server
Processed line: Welcome to the server
Received line: Here's another line
Processed line: Here's another line
```
