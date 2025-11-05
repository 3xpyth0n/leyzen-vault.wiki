# Vault

The Vault service is the core component of Leyzen Vault, providing secure encrypted file storage with end-to-end encryption (E2EE) and moving-target defense through container rotation.

## Architecture Overview

The Vault service implements a zero-knowledge architecture where:

- **Files are encrypted client-side** using Web Crypto API (AES-GCM) before upload
- **The server stores only encrypted data** and never has access to encryption keys or decrypted content
- **Decryption happens entirely in the browser** when downloading files
- **Container instances are rotated** periodically to provide moving-target defense

## End-to-End Encryption (E2EE)

### Client-Side Encryption

Files are encrypted in the user's browser before upload:

1. **Key Generation** – An encryption key is generated client-side using Web Crypto API
2. **Encryption** – The file is encrypted using AES-GCM (Advanced Encryption Standard - Galois/Counter Mode)
3. **Upload** – Only the encrypted blob is uploaded to the server
4. **Key Storage** – The encryption key is never transmitted to the server; it remains client-side or is embedded in share URLs

### Server-Side Storage

The server receives and stores only encrypted data:

- **Encrypted Blobs** – Files are stored as encrypted binary data on disk
- **Metadata** – File metadata (ID, size, upload timestamp) is stored separately
- **No Plaintext** – The server never sees decrypted file contents
- **No Keys** – Encryption keys are never stored on the server

### Client-Side Decryption

When downloading files:

1. **Download** – The encrypted file is retrieved from server storage
2. **Decryption** – The file is decrypted entirely in the browser using the encryption key
3. **Display** – The decrypted file is presented to the user or saved locally

## Moving Target Defense

The Vault service containers are rotated periodically:

- **Container Rotation** – Multiple vault container instances are maintained, with only one active at a time
- **Health Checks** – New containers must pass health checks before being promoted
- **Zero Downtime** – Rotation happens seamlessly without interrupting service
- **Persistence** – Encrypted files persist across rotations via shared volumes

## Features

### Secure File Storage

- **Encrypted Storage** – All files are encrypted at rest using client-side encryption
- **File Management** – Upload, download, delete, and list files through a web interface
- **Metadata Tracking** – File metadata (name, size, upload date) is maintained separately from encrypted content

### Secure Sharing

- **Share Links** – Generate shareable URLs with embedded encryption keys
- **Expiration** – Share links can be configured with expiration times
- **Download Limits** – Control maximum number of downloads per share link
- **Secure Access** – Only users with the correct key can decrypt shared files

### Integrity Verification

- **Hash Verification** – Files are verified using SHA-256 hashes
- **Integrity Checks** – Verify file integrity on-demand
- **Tamper Detection** – Detect any modifications to encrypted files

### Security Controls

- **Rate Limiting** – Limit uploads per hour per IP address
- **File Size Limits** – Configurable maximum file size
- **Audit Logging** – All file operations are logged for security auditing
- **CAPTCHA Protection** – Authentication protected with CAPTCHA challenges

## Configuration

The Vault service is configured through environment variables:

- `VAULT_USER` – Administrator username
- `VAULT_PASS` – Administrator password (hashed)
- `VAULT_SECRET_KEY` – Secret key for Flask sessions
- `VAULT_MAX_FILE_SIZE_MB` – Maximum file size allowed (default: 100MB)
- `VAULT_MAX_UPLOADS_PER_HOUR` – Maximum uploads per hour per IP (default: 50)
- `VAULT_WEB_REPLICAS` – Number of vault container replicas
- `VAULT_ROTATION_INTERVAL` – Container rotation interval in seconds

See the [Quickstart](Quickstart) guide for detailed configuration instructions.

## Operational Considerations

### Container Rotation

- Rotation happens automatically at configured intervals
- Only one healthy replica receives traffic at a time
- Rotation state is tracked and exposed via telemetry
- Old containers are stopped after new ones are promoted

### Data Persistence

- Encrypted files are stored in Docker volumes
- Volumes persist across container rotations
- Backup strategies should include volume backups
- File metadata is stored in SQLite databases

### Performance

- Encryption/decryption happens client-side, reducing server load
- Large files are streamed during upload/download
- Rate limiting prevents abuse and ensures fair usage
- Container rotation has minimal impact on performance

## Security Model

The Vault service implements multiple layers of security:

1. **End-to-End Encryption** – Files encrypted client-side before upload
2. **Zero-Knowledge Architecture** – Server never sees encryption keys or plaintext
3. **Moving Target Defense** – Container rotation minimizes attack surface
4. **Defense-in-Depth** – Multiple security controls (CAPTCHA, rate limiting, audit logging)
5. **Secure Sharing** – Share links with expiration and download limits

For detailed security information, see the [Security Model](Security-Model) documentation.

---

← [Previous](leyzenctl) | [Home](Home) | [Next](Telemetry)
