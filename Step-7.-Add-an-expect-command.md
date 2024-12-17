# I asked: Add an expect command

Adding an **expect command** functionality allows your application to send a command to the Denon AVR-3808 and wait for a specific response. This can be helpful when interacting with AVRs, as some commands may require confirmation of a specific state before proceeding.

Here’s how you can add an **expect command** feature:

## Modifications to the Class

1. Add an expectResponse Method
* Send a command and wait for a matching response.
* Use a Promise to manage asynchronous response handling.
2. Enhance the Line Callback
* Add logic to resolve the expectResponse promise when the expected response arrives.

Here’s the updated SocketClient class with the expectResponse method:
``` javascript
class SocketClient {
    constructor(host, port, maxRetries = 3, retryDelay = 1000) {
        this.host = host;
        this.port = port;
        this.maxRetries = maxRetries;
        this.retryDelay = retryDelay;
        this.socket = null;
        this.lineReader = null;
        this.onLineCallback = null;
        this.receivedLines = [];
        this.expectations = []; // Track expected responses
    }

    connectSocket() {
        return new Promise((resolve, reject) => {
            this.socket = new net.Socket();

            this.socket.connect(this.port, this.host, () => {
                console.log('Connected to the socket server');
                this.setupLineReader();
                resolve();
            });

            this.socket.on('error', (err) => {
                console.error(`Socket error: ${err.message}`);
                this.socket.destroy();
            });

            this.socket.on('close', () => {
                console.log('Socket connection closed');
                this.socket = null;
                this.lineReader = null;
            });

            this.socket.on('timeout', () => {
                console.error('Socket timeout');
                this.socket.destroy();
            });
        });
    }

    setupLineReader() {
        if (this.socket) {
            this.lineReader = readline.createInterface({
                input: this.socket,
            });

            this.lineReader.on('line', (line) => {
                console.log(`Received line: ${line}`);
                this.receivedLines.push(line);

                // Check for any pending expectations
                if (this.expectations.length > 0) {
                    const expectation = this.expectations[0];
                    if (expectation.regex.test(line)) {
                        expectation.resolve(line);
                        this.expectations.shift();
                    }
                }

                if (this.onLineCallback) {
                    this.onLineCallback(line);
                }
            });
        }
    }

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

    async expectResponse(command, regex, timeout = 5000) {
        await this.ensureSocketAndSend(command);

        return new Promise((resolve, reject) => {
            const timer = setTimeout(() => {
                reject(new Error(`Expected response not received within ${timeout}ms`));
            }, timeout);

            this.expectations.push({
                regex,
                resolve: (response) => {
                    clearTimeout(timer);
                    resolve(response);
                },
                reject,
            });
        });
    }

    getLastLines(count = 10) {
        return this.receivedLines.slice(-count);
    }

    setLineCallback(callback) {
        this.onLineCallback = callback;
    }

    isConnected() {
        return this.socket && !this.socket.destroyed;
    }
}
```
## Example Usage

Here's how to use the new expectResponse method in a REST API endpoint:
``` javascript
app.post('/expect', async (req, res) => {
    const { command, expected, timeout } = req.body;

    if (!command || !expected) {
        return res.status(400).send('Command and expected response pattern are required');
    }

    try {
        const regex = new RegExp(expected); // Convert expected string to regex
        const response = await socketClient.expectResponse(`${command}\r`, regex, timeout || 5000);
        res.json({ success: true, response });
    } catch (error) {
        res.status(500).json({ success: false, error: error.message });
    }
});
```
## How It Works:

1. **Send Command**: Use the expectResponse method to send a command.
2. **Match Response**: Wait for a line matching the provided regex.
3. **Timeout Handling**: Reject the promise if the expected response doesn't arrive within the specified timeout.

## Example Request to /expect:
``` json
{
    "command": "PWON",
    "expected": "^PWON$",  // Regex to match "PWON"
    "timeout": 5000
}
```
## Response:
``` json
{
    "success": true,
    "response": "PWON"
}
```
If the expected response is not received within the timeout, the API will return an error:
``` json
{
    "success": false,
    "error": "Expected response not received within 5000ms"
}
```
This enhancement ensures precise interaction with the AVR-3808, waiting for acknowledgment before proceeding to the next operation. Let me know if you need further tweaks!
