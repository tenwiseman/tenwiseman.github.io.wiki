I asked: Add a command queue

Adding a **command queue** ensures that commands sent to the Denon AVR-3808 are processed sequentially, avoiding conflicts and overlapping messages. This is particularly useful for devices like AVRs that process commands one at a time.

Here’s how you can integrate a **command queue** into your script:

## 1. Add a Command Queue Class

The command queue manages command execution order. Each command is queued and processed sequentially.
``` javascript
class CommandQueue {
    constructor(socketClient) {
        this.socketClient = socketClient; // Reference to the SocketClient
        this.queue = [];
        this.processing = false;
    }

    enqueue(command, expectRegex = null, timeout = 5000) {
        return new Promise((resolve, reject) => {
            this.queue.push({ command, expectRegex, timeout, resolve, reject });
            this.processQueue();
        });
    }

    async processQueue() {
        if (this.processing || this.queue.length === 0) return;

        this.processing = true;
        const { command, expectRegex, timeout, resolve, reject } = this.queue.shift();

        try {
            if (expectRegex) {
                const response = await this.socketClient.expectResponse(command, expectRegex, timeout);
                resolve(response);
            } else {
                await this.socketClient.ensureSocketAndSend(command);
                resolve();
            }
        } catch (error) {
            reject(error);
        } finally {
            this.processing = false;
            this.processQueue(); // Process the next command
        }
    }
}
```
## 2. Integrate the Command Queue

Modify the existing code to use the CommandQueue for all commands sent to the AVR.
### Initialize the Queue:
``` javascript
const socketClient = new SocketClient(HOST, SOCKET_PORT);
const commandQueue = new CommandQueue(socketClient);
```
## 3. Update REST Endpoints

Update REST endpoints to use the commandQueue.enqueue method.

### Example: Power Control
``` javascript
app.post('/power', async (req, res) => {
    const { state } = req.body;
    if (!['on', 'off'].includes(state)) {
        return res.status(400).send('Invalid power state. Use "on" or "off".');
    }

    const command = state === 'on' ? 'PWON\r' : 'PWSTANDBY\r';
    try {
        await commandQueue.enqueue(command);
        res.send(`Power turned ${state}`);
    } catch (error) {
        res.status(500).send(error.message);
    }
});
```
### Example: Volume Control
``` javascript
app.post('/volume', async (req, res) => {
    const { level } = req.body;
    if (isNaN(level) || level < 0 || level > 99) {
        return res.status(400).send('Volume level must be between 0 and 99');
    }

    const command = `MV${String(level).padStart(2, '0')}\r`;
    try {
        await commandQueue.enqueue(command);
        res.send(`Volume set to ${level}`);
    } catch (error) {
        res.status(500).send(error.message);
    }
});
```
### Example: Expect Command
``` javascript
app.post('/expect', async (req, res) => {
    const { command, expected, timeout } = req.body;

    if (!command || !expected) {
        return res.status(400).send('Command and expected response pattern are required');
    }

    try {
        const regex = new RegExp(expected); // Convert expected string to regex
        const response = await commandQueue.enqueue(`${command}\r`, regex, timeout || 5000);
        res.json({ success: true, response });
    } catch (error) {
        res.status(500).json({ success: false, error: error.message });
    }
});
```
Adding a command queue ensures that commands sent to the Denon AVR-3808 are processed sequentially, avoiding conflicts and overlapping messages. This is particularly useful for devices like AVRs that process commands one at a time.

Here’s how you can integrate a command queue into your script:
## 1. Add a Command Queue Class

The command queue manages command execution order. Each command is queued and processed sequentially.
``` javascript
class CommandQueue {
    constructor(socketClient) {
        this.socketClient = socketClient; // Reference to the SocketClient
        this.queue = [];
        this.processing = false;
    }

    enqueue(command, expectRegex = null, timeout = 5000) {
        return new Promise((resolve, reject) => {
            this.queue.push({ command, expectRegex, timeout, resolve, reject });
            this.processQueue();
        });
    }

    async processQueue() {
        if (this.processing || this.queue.length === 0) return;

        this.processing = true;
        const { command, expectRegex, timeout, resolve, reject } = this.queue.shift();

        try {
            if (expectRegex) {
                const response = await this.socketClient.expectResponse(command, expectRegex, timeout);
                resolve(response);
            } else {
                await this.socketClient.ensureSocketAndSend(command);
                resolve();
            }
        } catch (error) {
            reject(error);
        } finally {
            this.processing = false;
            this.processQueue(); // Process the next command
        }
    }
}
```
## 2. Integrate the Command Queue

Modify the existing code to use the CommandQueue for all commands sent to the AVR.

### Initialize the Queue:
``` javascript
const socketClient = new SocketClient(HOST, SOCKET_PORT);
const commandQueue = new CommandQueue(socketClient);
```
## 3. Update REST Endpoints

Update REST endpoints to use the commandQueue.enqueue method.
### Example: Power Control
``` javascript
app.post('/power', async (req, res) => {
    const { state } = req.body;
    if (!['on', 'off'].includes(state)) {
        return res.status(400).send('Invalid power state. Use "on" or "off".');
    }

    const command = state === 'on' ? 'PWON\r' : 'PWSTANDBY\r';
    try {
        await commandQueue.enqueue(command);
        res.send(`Power turned ${state}`);
    } catch (error) {
        res.status(500).send(error.message);
    }
});
```
### Example: Volume Control
``` javascript
app.post('/volume', async (req, res) => {
    const { level } = req.body;
    if (isNaN(level) || level < 0 || level > 99) {
        return res.status(400).send('Volume level must be between 0 and 99');
    }

    const command = `MV${String(level).padStart(2, '0')}\r`;
    try {
        await commandQueue.enqueue(command);
        res.send(`Volume set to ${level}`);
    } catch (error) {
        res.status(500).send(error.message);
    }
});
```
### Example: Expect Command
``` javascript
app.post('/expect', async (req, res) => {
    const { command, expected, timeout } = req.body;

    if (!command || !expected) {
        return res.status(400).send('Command and expected response pattern are required');
    }

    try {
        const regex = new RegExp(expected); // Convert expected string to regex
        const response = await commandQueue.enqueue(`${command}\r`, regex, timeout || 5000);
        res.json({ success: true, response });
    } catch (error) {
        res.status(500).json({ success: false, error: error.message });
    }
});
```
## 4. Command Queue Usage

* Commands are added to the queue using commandQueue.enqueue.
* If the command expects a specific response, the expectRegex parameter is provided.
* Commands are processed one at a time to ensure orderly execution.

## Benefits of the Command Queue

* Sequential Execution: Ensures commands are executed in the order they are received.
* Response Handling: Supports commands that require acknowledgment or specific responses.
* Error Isolation: Errors in one command don't affect the execution of subsequent commands.

This setup is robust for controlling the Denon AVR-3808, ensuring orderly communication while handling expected responses gracefully. Let me know if you need additional features!

