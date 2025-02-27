# Frequently Asked Questions (FAQ)

This page answers common questions about QuietDrop, its features, and how to use it.

## General Questions

### What is QuietDrop?

QuietDrop is an end-to-end encrypted chat application built in Rust, focusing on privacy, security, and performance. It uses modern cryptographic libraries to ensure your messages remain confidential.

### Is QuietDrop free to use?

Yes, QuietDrop is an open-source project released under the MIT License, which means it's free to use, modify, and distribute.

### Which platforms does QuietDrop support?

Currently, QuietDrop supports:
- Linux
- macOS
- Windows

Mobile and web support are planned for future releases.

### Is QuietDrop ready for production use?

QuietDrop is currently in early development and not yet recommended for production use or sensitive communications. Check our [roadmap](https://github.com/chizy7/QuietDrop/blob/master/docs/PROJECT_ROADMAP.md) for development status.

## Security Questions

### How secure is QuietDrop?

QuietDrop implements end-to-end encryption using established cryptographic libraries (sodiumoxide/libsodium). Messages are encrypted on the sender's device and can only be decrypted by the intended recipient.

### Can the server read my messages?

No. With end-to-end encryption, messages are encrypted before they leave your device and can only be decrypted by the intended recipient. The server only handles encrypted data it cannot read.

### Has QuietDrop been audited?

Not yet. QuietDrop is in early development and has not undergone a formal security audit. We plan to conduct an audit as the project matures.

### What encryption does QuietDrop use?

QuietDrop uses:
- X25519 for key exchange
- XSalsa20 stream cipher for encryption
- Poly1305 for message authentication
- Argon2id for password hashing

### Is my message history stored?

In the current implementation, messages are not persistently stored. Message history storage is planned for future versions, with all stored messages remaining encrypted.

## Usage Questions

### How do I start using QuietDrop?

See our [Getting Started](Getting-Started) guide for installation and usage instructions.

### Can I use QuietDrop on a public network?

Yes, QuietDrop's encryption is designed to protect your messages even on untrusted networks. However, remember that the current version is still in development.

### Does QuietDrop support group chats?

Group chat functionality is under development but not yet available in the current version.

### Can I send files through QuietDrop?

File transfer functionality is planned but not yet implemented in the current version.

### How do I know if my messages were delivered?

The current version does not include delivery receipts. This feature is planned for future releases.

## Technical Questions

### Why is QuietDrop built in Rust?

Rust was chosen for its combination of performance, memory safety, and security. These properties are especially important for cryptographic applications where security bugs can have serious consequences.

### Can I run my own QuietDrop server?

Yes, QuietDrop is designed to allow you to run your own server. See the [Getting Started](Getting-Started) guide for instructions on running the server component.

### How do I back up my encryption keys?

The current version does not include a key backup mechanism. This feature will be added in future versions. For now, make sure to keep the generated key files safe.

### Is QuietDrop compatible with other messaging apps?

No, QuietDrop currently uses its own protocol and is not interoperable with other messaging applications.

### What are the system requirements?

QuietDrop has minimal system requirements:
- Modern operating system (Linux, macOS, Windows)
- Internet connection
- Small amount of disk space (~10MB)
- Minimal RAM usage (~50MB)

## Development Questions

### How can I contribute to QuietDrop?

We welcome contributions! See our [Contributing Guide](https://github.com/chizy7/QuietDrop/blob/master/CONTRIBUTING.md) for details on how to get involved.

### Where can I report bugs?

Please report bugs through the [GitHub Issues](https://github.com/chizy7/QuietDrop/issues) page using the bug report template.

### How do I build QuietDrop from source?

See our [Development Guide](Development-Guide) for detailed instructions on building from source.

### Is there an API for integrating with QuietDrop?

QuietDrop's API is still evolving. You can find current documentation in the [API.md](https://github.com/chizy7/QuietDrop/blob/master/docs/API.md) file.

### Where can I learn more about the project architecture?

Check out the [Architecture](Architecture) wiki page for details on how QuietDrop is designed.

## Still Have Questions?

If your question isn't answered here:

1. Search [GitHub Discussions](https://github.com/chizy7/QuietDrop/discussions) to see if it's been addressed previously
2. Start a new discussion in the Q&A category
3. For potential bugs or features, check [GitHub Issues](https://github.com/chizy7/QuietDrop/issues)