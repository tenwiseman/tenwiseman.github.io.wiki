# I asked: how do i change the linereader delimiter to \r

To change the lineReader delimiter to use \r instead of the default \n, you can implement a custom delimiter logic using the readline module in Node.js.

Here’s how you can modify the setupLineReader method in the SocketClient class:

## Updated setupLineReader with Custom Delimiter

Instead of using readline.createInterface, we can manually buffer incoming data and split lines based on the \r delimiter:
``` javascript
setupLineReader() {
    if (this.socket) {
        let buffer = '';

        this.socket.on('data', (chunk) => {
            buffer += chunk; // Append incoming data to the buffer
            let lines = buffer.split('\r'); // Split buffer on '\r'

            // Process complete lines and leave the rest in the buffer
            buffer = lines.pop();

            for (const line of lines) {
                console.log(`Received line: ${line}`);
                this.receivedLines.push(line);

                // Process expectations
                if (this.expectations.length > 0) {
                    const expectation = this.expectations[0];
                    if (expectation.regex.test(line)) {
                        expectation.resolve(line);
                        this.expectations.shift();
                    }
                }

                // Call the line callback if set
                if (this.onLineCallback) {
                    this.onLineCallback(line);
                }
            }
        });

        this.socket.on('close', () => {
            // Handle any remaining buffered data
            if (buffer) {
                console.log(`Processing remaining buffered line: ${buffer}`);
                this.receivedLines.push(buffer);
                buffer = ''; // Clear the buffer
            }
        });
    }
}
```
## How It Works:

### Buffer Management:
* Data chunks from the socket are appended to a buffer.
* The buffer is split into lines using split('\r').
* Complete lines are processed, and the remainder stays in the buffer for future data.

### Custom Delimiter:
* Lines are terminated by \r as per the AVR protocol.
* Incomplete lines are retained in the buffer until the next chunk of data arrives.

### Remaining Data on Close:
* If the socket closes with data left in the buffer, it’s processed before clearing the buffer.

## Testing the Custom Delimiter

After implementing this, ensure the AVR-3808 responses are being correctly split and processed line-by-line. If there are other delimiters like \n, you can adapt the logic by replacing '\r' with a combined regex like /[\r\n]+/.

Let me know if you need further assistance!