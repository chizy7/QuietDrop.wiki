# QuietDrop Architecture

This page describes the overall architecture of QuietDrop, its components, and how they interact.

## System Overview

QuietDrop follows a client-server architecture for message exchange, with end-to-end encryption ensuring that only intended recipients can decrypt messages.

```
┌─────────┐                ┌─────────┐                ┌─────────┐
│         │◄──Encrypted──►│         │◄──Encrypted──►│         │
│ Client A│    Messages    │ Server  │    Messages    │ Client B│
│         │                │         │                │         │
└─────────┘                └─────────┘                └─────────┘
```

## Core Components

### Authentication Module (`authentication.rs`)

Handles user authentication and password security:
- Password hashing using Argon2id algorithm
- Salt generation and management
- Password verification

```rust
// Key functions
pub fn hash_password(password: &str) -> Result<(String, String)>
pub fn verify_password(hashed_password: &str, salt: &str, password: &str) -> Result<bool>
```

### Encryption Module (`encryption.rs`)

Manages cryptographic operations:
- Key pair generation for asymmetric encryption
- Message encryption and decryption
- Uses libsodium (via sodiumoxide) for cryptographic primitives

```rust
// Key functions
pub fn generate_keypair() -> KeyPair
pub fn encrypt_message(message: &str, public_key: &PublicKey, secret_key: &SecretKey) -> Vec<u8>
pub fn decrypt_message(encrypted_data: &[u8], public_key: &PublicKey, secret_key: &SecretKey) -> Result<String, &'static str>
```

### Message Module (`message.rs`)

Defines message structure and handling:
- Message serialization and deserialization
- Message types (text, file, etc.)
- Content encryption

```rust
// Data structures
pub struct Message {
    pub timestamp: DateTime<Utc>,
    pub message_type: MessageType,
    pub sender: String,
    pub recipient: String,
    pub content: Vec<u8>,
    pub public_key: PublicKey,
}

pub enum MessageType {
    Text,
    File,
}
```

### Client Module (`client.rs`)

Manages the client side of communication:
- Connection to server
- Message sending
- User interface interaction

```rust
// Key functions
pub async fn send_message(message: &Message, server_addr: &str) -> Result<(), Box<dyn std::error::Error>>
```

### Server Module (`server.rs`)

Handles server-side operations:
- Listening for client connections
- Message routing
- Rate limiting for security

```rust
// Key functions
pub async fn run_server(addr: &str, server_secret_key: &SecretKey) -> Result<(), Box<dyn std::error::Error>>
```

## Data Flow

### Key Exchange

1. Both server and clients generate their own key pairs (public and private keys)
2. Server's public key is stored in a file that clients can access
3. Clients send their public key along with each message

### Message Sending

1. Client constructs a message with sender, recipient, and content
2. Client encrypts the message content using:
   - Recipient's public key (or server's public key in current implementation)
   - Client's private key
3. Encrypted message is sent to the server

### Message Reception

1. Server receives the encrypted message
2. Server decrypts the message using:
   - Sender's public key (included in the message)
   - Server's private key
3. Server processes the message and can relay it to other clients

## Technology Stack

- **Language**: Rust (for memory safety and performance)
- **Cryptography**: sodiumoxide (Rust bindings for libsodium)
- **Networking**: Tokio (asynchronous runtime)
- **Serialization**: Serde (for structuring messages)
- **Password Hashing**: Argon2 (memory-hard function resistant to attacks)

## Security Considerations

- **End-to-End Encryption**: Messages can only be decrypted by intended recipients
- **Forward Secrecy**: Compromise of keys doesn't expose past communications
- **Authentication**: Strong password hashing prevents credential theft
- **Rate Limiting**: Protects against brute force and DoS attacks

## Future Architecture Extensions

- **Database Backend**: For message persistence and user management
- **Federation Protocol**: To allow communication between different QuietDrop servers
- **Web Client**: Using WebAssembly for browser-based secure messaging
- **Mobile Clients**: Native implementations for iOS and Android

## Deployment Architecture

Current deployment is simplified for development:

```
┌───────────────────────┐
│                       │
│    Single Machine     │
│                       │
│  ┌─────────┐ ┌─────┐  │
│  │         │ │     │  │
│  │ Server  │ │Client│  │
│  │         │ │     │  │
│  └─────────┘ └─────┘  │
│                       │
└───────────────────────┘
```

Future scalable deployment architecture:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│              │     │              │     │              │
│  Server 1    │◄───►│  Load        │◄───►│  Server 2    │
│  (Primary)   │     │  Balancer    │     │  (Replica)   │
│              │     │              │     │              │
└───────┬──────┘     └──────────────┘     └──────┬───────┘
        │                                         │
        ▼                                         ▼
┌──────────────┐                          ┌──────────────┐
│              │                          │              │
│  Database 1  │◄────────Sync────────────►│  Database 2  │
│              │                          │              │
└──────────────┘                          └──────────────┘
        ▲                                         ▲
        │                                         │
        │                                         │
┌───────┴──────┐     ┌──────────────┐     ┌──────┴───────┐
│              │     │              │     │              │
│  Desktop     │     │  Web         │     │  Mobile      │
│  Clients     │     │  Clients     │     │  Clients     │
│              │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

For more detailed technical information, please see the [API documentation](https://github.com/chizy7/QuietDrop/blob/master/docs/API.md).