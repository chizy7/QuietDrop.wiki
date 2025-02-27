# QuietDrop Security Model

This page explains QuietDrop's security model, the cryptographic primitives used, and the threat models it addresses.

## Core Security Principles

QuietDrop is built on several fundamental security principles:

1. **End-to-End Encryption (E2EE)**: Messages are encrypted on the sender's device and can only be decrypted by the intended recipient.

2. **Zero Trust Server**: The server cannot read message contents even if compromised.

3. **Forward Secrecy**: Past communications remain secure even if keys are later compromised.

4. **Strong Authentication**: Secure password hashing protects user credentials.

## Cryptographic Implementation

### Key Management

QuietDrop uses asymmetric cryptography for secure message exchange:

- **Key Pairs**: Each entity (client and server) generates its own public/private key pair
- **Key Algorithm**: X25519 (Curve25519) for efficient elliptic curve cryptography
- **Key Storage**: Private keys never leave the device where they were generated

### Message Encryption

Messages are encrypted using:

- **Algorithm**: XSalsa20-Poly1305 authenticated encryption (via NaCl crypto_box)
- **Process**:
  1. Generate a random nonce (number used once)
  2. Encrypt message using recipient's public key and sender's private key
  3. Combine nonce and ciphertext for transmission

```rust
// Simplified encryption process
let nonce = box_::gen_nonce();  // 24-byte random nonce
let encrypted_msg = box_::seal(message.as_bytes(), &nonce, recipient_public_key, sender_private_key);
let complete_ciphertext = [nonce.as_ref(), encrypted_msg.as_slice()].concat();
```

### Authentication Security

User authentication uses industry best practices:

- **Password Hashing**: Argon2id (winner of the Password Hashing Competition)
- **Parameters**:
  - Memory usage: 4096 KB (memory-hard to resist hardware attacks)
  - Iterations: 3 passes
  - Parallelism: 1 thread
- **Salting**: Unique random salt for each password

```rust
// Password hashing configuration
let config = Params::new(3, 4096, 1, None);
let argon2 = Argon2::new(Algorithm::Argon2id, Version::V0x13, config);
```

## Threat Models Addressed

QuietDrop's security model protects against several types of threats:

### Network Surveillance

**Threat**: Adversaries monitoring network traffic to intercept communications.

**Protection**: All message content is encrypted end-to-end, making it unreadable to anyone monitoring the network.

### Compromised Server

**Threat**: The server being hacked or operated by a malicious entity.

**Protection**: Since messages are encrypted with the recipient's public key, the server only handles encrypted data it cannot decrypt.

### Password Attacks

**Threat**: Attempts to crack user passwords through brute force.

**Protection**: Argon2id with tuned parameters makes password cracking computationally expensive, even with specialized hardware.

### Man-in-the-Middle Attacks

**Threat**: An attacker positioning themselves between clients and the server.

**Protection**: Public key authentication ensures messages can only be decrypted by the intended recipient.

## Current Limitations

QuietDrop's security model has some limitations in its current implementation:

1. **Key Distribution**: The current implementation has a simplified key exchange mechanism

2. **Metadata Protection**: While message content is encrypted, metadata (sender, recipient, timestamp) is currently not protected

3. **Perfect Forward Secrecy**: Current implementation doesn't yet implement key rotation or the Double Ratchet Algorithm

4. **Authentication Mechanism**: Current authentication is basic and will be enhanced with more robust methods

## Security Roadmap

Future security enhancements planned for QuietDrop:

1. **Double Ratchet Algorithm**: Implementing the Signal Protocol's ratcheting system for improved forward secrecy

2. **Metadata Encryption**: Encrypting message metadata to protect communication patterns

3. **Key Verification**: Adding support for out-of-band key verification

4. **Formal Verification**: Mathematical verification of the cryptographic implementation

5. **Security Auditing**: Professional third-party security audit

## Reporting Security Issues

If you discover security vulnerabilities in QuietDrop, please follow our [Security Policy](https://github.com/chizy7/QuietDrop/blob/master/docs/SECURITY.md) for responsible disclosure.

## References

1. NaCl / libsodium cryptography library: [https://nacl.cr.yp.to/](https://nacl.cr.yp.to/)
2. Argon2 password hashing: [https://github.com/P-H-C/phc-winner-argon2](https://github.com/P-H-C/phc-winner-argon2)
3. Signal Protocol (Double Ratchet): [https://signal.org/docs/](https://signal.org/docs/)