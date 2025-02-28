# Getting Started with QuietDrop

This guide will help you install, configure, and start using QuietDrop for secure messaging.

## Installation

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (1.54.0 or later)
- [Cargo](https://doc.rust-lang.org/cargo/getting-started/installation.html)

### Steps

1. **Clone the repository**

```bash
git clone https://github.com/chizy7/QuietDrop.git
cd QuietDrop
```

2. **Build the project**

```bash
cargo build --release
```

This will create an executable in the `target/release` directory.

## Running QuietDrop

QuietDrop consists of both server and client components. You'll need to run the server first, then connect with clients.

### Starting the Server

```bash
cargo run server
```

This command:
- Generates encryption keys for the server if they don't exist
- Saves these keys to your local directory
- Starts listening for connections on 127.0.0.1:8080

### Starting a Client

In a new terminal window:

```bash
cargo run client
```

Follow the prompts to:
1. Enter your name
2. Type your message
3. The message will be encrypted and sent to the server

## Basic Usage

### Sending Messages

When running the client, you'll be prompted to enter:
- Your name: This identifies you to other users
- Recipient name: Who should receive the message
- Message content: What you want to send

### Understanding Encryption

All messages in QuietDrop are automatically encrypted:
- Messages are encrypted on your device before being sent
- Only the intended recipient can decrypt the message
- The server cannot read the content of your messages

## Troubleshooting

### Common Issues

1. **"Cannot connect to server"**
   - Ensure the server is running
   - Check that you're using the correct address (default is 127.0.0.1:8080)

2. **"Error reading key file"**
   - Make sure you've run the server at least once to generate keys
   - Check that key files haven't been deleted or corrupted

3. **"Decryption failed"**
   - This usually indicates a mismatch in encryption keys
   - Try restarting both client and server

### Getting Help

If you encounter issues not covered here:
- Check the [FAQ](FAQ) for common questions
- Look for similar issues in the [GitHub Issues](https://github.com/chizy7/QuietDrop/issues)
- Create a new issue with details about your problem

## Next Steps

- Learn about QuietDrop's [Security Model](Security-Model)
- Explore the [Architecture](Architecture) to understand how it works
- Consider [contributing](https://github.com/chizy7/QuietDrop/blob/master/CONTRIBUTING.md) to the project