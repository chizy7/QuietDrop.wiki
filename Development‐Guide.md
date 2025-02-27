# Development Guide

This guide provides instructions for setting up a development environment for QuietDrop and explains the development workflow.

## Setting Up Your Development Environment

### Prerequisites

1. **Install Rust and Cargo**
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```
   Follow the on-screen instructions to complete the installation.

2. **Install Development Tools**
   ```bash
   # Add rustfmt and clippy components
   rustup component add rustfmt clippy
   
   # (Optional) Install cargo-edit for easier dependency management
   cargo install cargo-edit
   ```

3. **Required Dependencies**
   - Make sure you have the necessary system libraries for cryptography:
   
   **Ubuntu/Debian:**
   ```bash
   sudo apt-get install libsodium-dev
   ```
   
   **macOS:**
   ```bash
   brew install libsodium
   ```
   
   **Windows:**
   Use the pre-compiled binaries or build using MSVC.

### Cloning and Building

1. **Fork the Repository**
   First, fork the QuietDrop repository on GitHub.

2. **Clone Your Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/QuietDrop.git
   cd QuietDrop
   ```

3. **Add Upstream Remote**
   ```bash
   git remote add upstream https://github.com/chizy7/QuietDrop.git
   ```

4. **Build the Project**
   ```bash
   cargo build
   ```

5. **Run Tests**
   ```bash
   cargo test
   ```

## Development Workflow

### Creating a Feature Branch

1. **Sync with upstream**
   ```bash
   git fetch upstream
   git checkout main
   git merge upstream/main
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
   
   Use prefixes to categorize your branch:
   - `feature/` for new features
   - `fix/` for bug fixes
   - `docs/` for documentation
   - `refactor/` for code refactoring

### Making Changes

1. **Code Style**
   - Follow Rust's coding conventions
   - Run `cargo fmt` before committing to ensure consistent formatting
   - Use `cargo clippy` to check for common mistakes and non-idiomatic code

2. **Writing Tests**
   - Add tests for new functionality in the same file (unit tests) or in the `tests/` directory (integration tests)
   - Ensure all tests pass with `cargo test`

3. **Documentation**
   - Add code documentation using Rust doc comments (`///`)
   - Update relevant documentation files in the `docs/` directory

### Committing Changes

1. **Make small, focused commits**
   ```bash
   git add specific_file.rs
   git commit -m "feat: add feature X to component Y"
   ```

2. **Follow commit message conventions**
   - Use a prefix to indicate the type of change:
     - `feat:` for new features
     - `fix:` for bug fixes
     - `docs:` for documentation changes
     - `test:` for adding or modifying tests
     - `refactor:` for code refactoring
     - `perf:` for performance improvements
     - `chore:` for other changes

3. **Push your branch**
   ```bash
   git push origin feature/your-feature-name
   ```

### Creating a Pull Request

1. Go to GitHub and create a new pull request from your feature branch
2. Fill out the PR template with details about your changes
3. Link any related issues with "Fixes #123" or "Relates to #456"
4. Request reviews from maintainers

### Addressing Review Feedback

1. Make requested changes in your feature branch
2. Push additional commits to address feedback
3. Engage in discussion on the PR if needed

## Project Structure

Understanding the project organization:

```
QuietDrop/
├── src/                - Source code
│   ├── authentication.rs  - User authentication
│   ├── client.rs       - Client implementation
│   ├── encryption.rs   - Cryptographic operations
│   ├── lib.rs          - Library exports
│   ├── main.rs         - Application entry point
│   ├── message.rs      - Message handling
│   └── server.rs       - Server implementation
├── tests/              - Integration tests
├── docs/               - Documentation
│   ├── API.md          - API documentation
│   ├── ENCRYPTION.md   - Encryption details
│   └── ...             - Other documentation
├── .github/            - GitHub configuration
│   ├── ISSUE_TEMPLATE/ - Issue templates
│   └── workflows/      - CI/CD workflows
└── ...
```

## Testing

### Running Tests

```bash
# Run all tests
cargo test

# Run specific tests
cargo test test_name

# Run tests with output
cargo test -- --nocapture
```

### Writing Tests

Example of a unit test:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_encryption_decryption() {
        let (alice_pk, alice_sk) = generate_keypair();
        let (bob_pk, bob_sk) = generate_keypair();
        
        let original_msg = "Hello, this is a secret message!";
        let encrypted = encrypt_message(original_msg, &bob_pk, &alice_sk);
        let decrypted = decrypt_message(&encrypted, &alice_pk, &bob_sk).unwrap();
        
        assert_eq!(original_msg, decrypted);
    }
}
```

## Debugging

### Local Debugging

1. **Print debugging**
   ```rust
   println!("Debug value: {:?}", some_variable);
   ```

2. **Using a debugger**
   - VS Code with the Rust extension provides debugging support
   - Use `rust-lldb` or `rust-gdb` from the command line

### Logging

Consider using the `log` crate with a logger like `env_logger` for more structured logging:

```rust
use log::{info, warn, error, debug};

fn some_function() {
    debug!("Debug information");
    info!("Something happened: {}", value);
    warn!("Warning: something might be wrong");
    error!("Error occurred: {}", err);
}
```

## Common Development Tasks

### Adding a New Dependency

```bash
cargo add dependency_name
```

### Updating Dependencies

```bash
cargo update
```

### Running with Debug Information

```bash
RUST_LOG=debug cargo run server
```

### Profiling Performance

Use tools like:
- `perf` on Linux
- Instruments on macOS
- The `flame` crate for in-code profiling

## Getting Help

If you need assistance:
- Check [existing issues](https://github.com/chizy7/QuietDrop/issues)
- Ask questions in [Discussions](https://github.com/chizy7/QuietDrop/discussions)
- Consult the [Architecture](Architecture) documentation
- Review the [API documentation](https://github.com/chizy7/QuietDrop/blob/master/docs/API.md)

## Advanced Topics

### Working with Cryptography

- Always use the provided cryptographic functions rather than implementing your own
- Be cautious about side-channel attacks when working with sensitive data
- Ensure secrets are properly zeroed in memory after use

### Performance Considerations

- Use async Rust appropriately for I/O-bound operations
- Be mindful of allocations in performance-critical code
- Consider message batching for high-volume scenarios

## Next Steps

Ready to contribute? Check out the [open issues](https://github.com/chizy7/QuietDrop/issues) labeled with `good first issue` to find a good starting point!