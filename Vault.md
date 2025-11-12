# Vault

The Vault service is the unified component of Leyzen Vault, providing secure encrypted file storage with end-to-end encryption (E2EE) and moving-target defense through container rotation. **Version 2.0.0** introduces PostgreSQL database, Vue.js SPA frontend, REST API v2, and VaultSpaces workspace system.

## Architecture Overview

The Vault service implements a zero-knowledge architecture where:

- **Files are encrypted client-side** using Web Crypto API (AES-GCM) before upload
- **The server stores only encrypted data** and never has access to encryption keys or decrypted content
- **Decryption happens entirely in the browser** when downloading files
- **Container instances are rotated** periodically to provide moving-target defense
- **PostgreSQL database** stores all metadata, users, VaultSpaces, files, audit logs, and system data
- **Vue.js SPA frontend** provides a modern, responsive user interface with client-side routing
- **REST API v2** provides comprehensive RESTful endpoints with JWT authentication
- **VaultSpaces** organizes files into workspaces, each with its own encryption keys

## End-to-End Encryption (E2EE)

### Client-Side Encryption

Files are encrypted in the user's browser before upload:

1. **Key Generation** – An encryption key is generated client-side using Web Crypto API
2. **Encryption** – The file is encrypted using AES-GCM (Advanced Encryption Standard - Galois/Counter Mode)
3. **Upload** – Only the encrypted blob is uploaded to the server
4. **Key Storage** – The encryption key is never transmitted to the server; it remains client-side or is embedded in share URLs

### Server-Side Storage

The server receives and stores only encrypted data:

- **Encrypted Blobs** – Files are stored as encrypted binary data in tmpfs volumes (in-memory) and persistent storage volumes
- **Metadata** – File metadata (ID, size, upload timestamp, VaultSpace ID) is stored in PostgreSQL database
- **VaultSpaces** – Workspace metadata is stored in PostgreSQL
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
- **File Management** – Upload, download, delete, and list files through the Vue.js SPA frontend or REST API v2
- **API Access & Automation** – Comprehensive REST API v2 with API key authentication for automation workflows, integrations, and non-web clients. See the [API Access & Automation](API-Access) guide for complete API documentation.
- **Metadata Tracking** – File metadata (name, size, upload date, VaultSpace ID) is maintained in PostgreSQL database
- **VaultSpaces** – Organize files into workspaces, each with its own encryption keys. VaultSpace names are unique per owner (users can create VaultSpaces with the same name as other users' VaultSpaces, but cannot create duplicate names within their own VaultSpaces)
- **Folders & Hierarchy** – Full folder structure support with nested folders and hierarchical organization
- **Search** – Encrypted search functionality with searchable encryption for secure, privacy-preserving file search
- **Trash System** – File deletion with trash/recycle bin functionality for recovery

### Secure Sharing

- **Share Links** – Generate shareable URLs with embedded encryption keys via REST API v2
- **Expiration** – Share links can be configured with expiration times
- **Download Limits** – Control maximum number of downloads per share link
- **Password-Protected Sharing** – Enhanced sharing system with password protection and access controls
- **Secure Access** – Only users with the correct key can decrypt shared files

### Integrity Verification

- **Hash Verification** – Files are verified using SHA-256 hashes
- **Integrity Checks** – Verify file integrity on-demand
- **Tamper Detection** – Detect any modifications to encrypted files

### Security Controls

- **Rate Limiting** – Limit uploads per hour per IP address
- **File Size Limits** – Configurable maximum file size
- **Audit Logging** – All file operations are logged for security auditing
- **CAPTCHA Protection** – Authentication protected with CAPTCHA challenges (can be disabled when SSO is enabled)
- **Password Change with Key Re-encryption** – Password change automatically re-encrypts all VaultSpace keys with the new master key before updating the password. This ensures that all encrypted files remain accessible after password change. Password verification ensures the current password can decrypt at least one VaultSpace key before proceeding with password change

## Configuration

The Vault service is configured through environment variables:

- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` – PostgreSQL connection configuration
- `VAULT_SECRET_KEY` – Secret key for Flask sessions
- `VAULT_MAX_FILE_SIZE_MB` – Maximum file size allowed (default: 100MB)
- `VAULT_MAX_UPLOADS_PER_HOUR` – Maximum uploads per hour per IP (default: 50)
- `VAULT_WEB_REPLICAS` – Number of vault container replicas
- `VAULT_ROTATION_INTERVAL` – Container rotation interval in seconds
- `JWT_SECRET_KEY` – Secret key for JWT token generation
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` – SMTP configuration for email services

**Note**: Version 2.0.0 requires PostgreSQL 16 for production deployments. The database schema is automatically created on first startup. On first startup, visit `/setup` to create your superadmin account.

See the [Quickstart](Quickstart) guide for detailed configuration instructions.

## Operational Considerations

### Container Rotation

- Rotation happens automatically at configured intervals
- Only one healthy replica receives traffic at a time
- Rotation state is tracked and exposed via telemetry
- Old containers are stopped after new ones are promoted

### Data Persistence

- Encrypted files are stored in tmpfs volumes (in-memory) and persistent storage volumes
- Volumes persist across container rotations
- Backup strategies should include volume backups and PostgreSQL database backups
- File metadata, users, VaultSpaces, and audit logs are stored in PostgreSQL database
- PostgreSQL schema is automatically created on first startup using SQLAlchemy ORM

### Performance

- Encryption/decryption happens client-side, reducing server load
- Large files are streamed during upload/download
- Rate limiting prevents abuse and ensures fair usage
- Container rotation has minimal impact on performance

## Account Management

### Password Change with Automatic Key Re-encryption

Leyzen Vault supports password change with automatic key re-encryption to ensure all encrypted files remain accessible after password change:

- **Automatic VaultSpace Key Re-encryption**: When a user changes their password, all VaultSpace keys are automatically re-encrypted with the new master key before updating the password. This ensures that all encrypted files remain accessible after password change.
- **Password Verification**: The system verifies that the current password can decrypt at least one VaultSpace key before proceeding with password change. This prevents password change with an incorrect password and ensures data integrity.
- **Zero Downtime**: Password change and key re-encryption happen seamlessly without interrupting file access or service availability.
- **Data Integrity**: The re-encryption process ensures that all VaultSpace keys are properly encrypted with the new master key, maintaining the hierarchical key structure.

**Note**: This feature is available in the unreleased version and will be included in future releases.

### Admin Panel Migration

Administrative functionalities have been migrated to the dedicated Admin Panel:

- **User Management**: All user management functionalities have been moved from the `/account` page to the Admin Panel's "Users" tab. Administrators can view, edit, and manage users from the centralized admin interface.
- **User Invitations**: User invitation management has been migrated to the Admin Panel's "Users" tab. Administrators can create, view, resend, and cancel user invitations directly from the centralized admin interface.
- **Domain Rules**: Domain rules management has been migrated to the Admin Panel's "Authentication" tab. Domain rules for SSO authentication are now managed alongside SSO provider configuration for better organization and workflow.
- **Centralized Admin Interface**: The "Administration" section has been removed from the `/account` page, centralizing all administrative actions in the dedicated Admin Panel. All admin functionalities are now accessible through the Admin Panel's dedicated tabs.

**Note**: This feature is available in the unreleased version and will be included in future releases.

## Security Model

The Vault service implements multiple layers of security:

1. **End-to-End Encryption** – Files encrypted client-side before upload
2. **Zero-Knowledge Architecture** – Server never sees encryption keys or plaintext
3. **Moving Target Defense** – Container rotation minimizes attack surface
4. **Defense-in-Depth** – Multiple security controls (JWT authentication, rate limiting, audit logging)
5. **Secure Sharing** – Share links with expiration and download limits
6. **VaultSpace Key Management** – Hierarchical key management with VaultSpace keys and file keys, all encrypted with user master keys
7. **Master Key Derivation** – PBKDF2-based master key derivation with per-user salts for enhanced security
8. **Password Change Security** – Password change with automatic key re-encryption ensures data integrity and accessibility
9. **PostgreSQL Security** – Database access controls and parameterized queries prevent SQL injection

For detailed security information, see the [Security Model](Security-Model) documentation.

---

← [Previous](leyzenctl) | [Home](Home) | [Next](Telemetry)
