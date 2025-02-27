# Welcome to the QuietDrop Wiki

<div align="center">
    <img src="https://via.placeholder.com/150x150?text=🔒" alt="QuietDrop" height="136" />
</div>

Welcome to the official wiki for QuietDrop, an end-to-end encrypted chat application built in Rust. This wiki contains detailed documentation to help you use, understand, and contribute to QuietDrop.

## Navigation

### For Users
- [Getting Started](Getting-Started) - How to install and use QuietDrop
- [FAQ](FAQ) - Frequently asked questions
- [Security Overview](Security-Model) - Understanding QuietDrop's security features

### For Developers
- [Architecture](Architecture) - System design and components
- [Development Guide](Development-Guide) - Setting up your development environment
- [API Reference](https://github.com/chizy7/QuietDrop/blob/master/docs/API.md) - Detailed API documentation

## Project Overview

QuietDrop is an end-to-end encrypted chat application built using Rust. It provides a secure, private, and easy-to-use communication platform, leveraging Rust's memory safety and performance benefits. QuietDrop uses modern cryptographic libraries and protocols to ensure the confidentiality and integrity of messages exchanged between users.

### Core Features

- **End-to-end encryption**: Messages are encrypted on the sender's device and decrypted on the receiver's device
- **Strong Authentication**: Secure user authentication with Argon2id password hashing
- **Forward Secrecy**: Protection of past communications even if keys are compromised
- **Group Chats**: Support for encrypted group conversations (in development)
- **File Transfer**: Encrypted file sharing between users (in development)

## Contributing

We welcome contributions to both the code and this wiki! Check out our [Contributing Guide](https://github.com/chizy7/QuietDrop/blob/master/CONTRIBUTING.md) to get started.

## License

QuietDrop is licensed under the [MIT License](https://github.com/chizy7/QuietDrop/blob/master/LICENSE).