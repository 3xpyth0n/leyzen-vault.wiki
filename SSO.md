# Single Sign-On (SSO)

Leyzen Vault supports Single Sign-On (SSO) authentication through multiple provider types, enabling seamless integration with enterprise identity providers and passwordless authentication via email magic links. SSO support is available in the unreleased version and will be included in future releases.

## Overview

SSO authentication allows users to authenticate using external identity providers instead of (or in addition to) password-based authentication. Leyzen Vault supports:

- **OAuth2** – OAuth2-based authentication (Google, Slack, Discord, GitLab, Generic OAuth2)
- **OpenID Connect (OIDC)** – OIDC-based authentication (Microsoft Entra, Generic OIDC)
- **SAML** – SAML 2.0-based authentication (Generic SAML)
- **Email Magic Link** – Passwordless authentication via email magic links

## SSO Provider Management

SSO providers are managed through the Admin Panel's "Authentication" tab. Administrators can create, edit, activate/deactivate, and delete SSO providers.

### Supported Provider Types

#### Google

- **Provider Type**: OAuth2
- **Configuration**: Client ID, Client Secret, Authorization URL, Token URL, Userinfo URL, Scopes
- **Automatic Detection**: Automatically detected from authorization URL containing "google.com"
- **Preset Configuration**: Predefined fields for Google OAuth2 setup

#### Microsoft Entra (Azure AD)

- **Provider Type**: OIDC
- **Configuration**: Client ID, Client Secret, Issuer URL, Authorization URL, Token URL, Userinfo URL, Scopes
- **Automatic Detection**: Automatically detected from issuer URL containing "microsoftonline.com"
- **Preset Configuration**: Predefined fields for Microsoft Entra setup

#### Slack

- **Provider Type**: OAuth2
- **Configuration**: Client ID, Client Secret, Authorization URL, Token URL, Userinfo URL, Scopes
- **Automatic Detection**: Automatically detected from authorization URL containing "slack.com"
- **Preset Configuration**: Predefined fields for Slack OAuth2 setup

#### Discord

- **Provider Type**: OAuth2
- **Configuration**: Client ID, Client Secret, Authorization URL, Token URL, Userinfo URL, Scopes
- **Automatic Detection**: Automatically detected from authorization URL containing "discord.com"
- **Preset Configuration**: Predefined fields for Discord OAuth2 setup

#### GitLab

- **Provider Type**: OAuth2
- **Configuration**: Client ID, Client Secret, Instance URL, Authorization URL, Token URL, Userinfo URL, Scopes
- **Automatic Detection**: Automatically detected from authorization URL containing "gitlab.com" or presence of instance URL
- **Preset Configuration**: Predefined fields for GitLab OAuth2 setup (supports both GitLab.com and self-hosted instances)

#### OIDC Generic

- **Provider Type**: OIDC
- **Configuration**: Client ID, Client Secret, Issuer URL, Authorization URL, Token URL, Userinfo URL, Scopes
- **Use Case**: Any OIDC-compliant identity provider not covered by presets
- **Preset Configuration**: Generic OIDC fields for custom providers

#### SAML Generic

- **Provider Type**: SAML
- **Configuration**: Metadata URL, Entity ID, X.509 Certificate
- **Use Case**: Any SAML 2.0-compliant identity provider
- **Preset Configuration**: Generic SAML fields for custom providers

#### Email Magic Link

- **Provider Type**: Email Magic Link
- **Configuration**: SMTP configuration (Host, Port, User, Password, TLS, From Email, From Name)
- **Use Case**: Passwordless authentication via email magic links
- **Preset Configuration**: SMTP configuration fields for email delivery
- **Requirements**: SMTP server must be configured for email delivery

### Provider Configuration

#### Creating an SSO Provider

1. **Navigate to Admin Panel** – Log in as an administrator and access the Admin Panel
2. **Open Authentication Tab** – Click on the "Authentication" tab in the Admin Panel navigation
3. **Create New Provider** – Click the "Create SSO Provider" button
4. **Select Provider Type** – Choose the provider type (Google, Microsoft Entra, Slack, Discord, GitLab, OIDC Generic, SAML Generic, Email Magic Link)
5. **Configure Provider** – Enter provider-specific configuration:
   - **Name**: Descriptive name for the provider (e.g., "Company Google SSO", "Email Magic Link")
   - **Provider Type**: Select from available types
   - **Configuration**: Provider-specific fields (Client ID, Client Secret, URLs, etc.)
   - **SMTP Configuration** (Email Magic Link only): SMTP server settings for email delivery
6. **Activate Provider** – Toggle "Active" to enable the provider
7. **Test Configuration** (Email Magic Link only): Test SMTP configuration with built-in testing
8. **Save Provider** – Click "Save" to create the provider

#### Provider Validation

- **Provider Name Uniqueness**: Provider names must be unique across all providers
- **Active Provider Limits**: Only one active provider of the same preset type is allowed (e.g., only one active Google provider at a time)
- **SMTP Configuration** (Email Magic Link): SMTP configuration is required and can be tested before saving
- **Required Fields**: All provider-specific required fields must be provided

#### Editing an SSO Provider

1. **Navigate to Admin Panel** → **Authentication Tab**
2. **Find the Provider** – Locate the provider in the list
3. **Edit Provider** – Click the "Edit" button next to the provider
4. **Update Configuration** – Modify provider configuration as needed
5. **Test Configuration** (Email Magic Link only): Test SMTP configuration if changed
6. **Save Changes** – Click "Save" to update the provider

#### Activating/Deactivating an SSO Provider

- **Activate**: Toggle "Active" to enable the provider for authentication
- **Deactivate**: Toggle "Active" to disable the provider (existing users can still authenticate, but new authentication attempts will fail)
- **At Least One Active Provider**: If password authentication is disabled, at least one active SSO provider (including Email Magic Link) must be active

#### Deleting an SSO Provider

1. **Navigate to Admin Panel** → **Authentication Tab**
2. **Find the Provider** – Locate the provider in the list
3. **Delete Provider** – Click the "Delete" button next to the provider
4. **Confirm Deletion** – Confirm the deletion in the dialog

**Important**: Deleting an SSO provider will permanently remove it from the database. Users who were using this provider for authentication will need to use another authentication method (password or another SSO provider).

## Email Magic Link Authentication

Email Magic Link provides passwordless authentication via email magic links. Users receive a secure link via email to authenticate without a password.

### How It Works

1. **User Requests Magic Link** – User enters their email address on the login page
2. **Magic Link Generation** – System generates a secure, time-limited magic link token
3. **Email Delivery** – Magic link is sent to the user's email address via SMTP
4. **User Clicks Link** – User clicks the magic link in the email
5. **Authentication** – System validates the token and authenticates the user
6. **Redirect to Dashboard** – User is redirected to the dashboard on successful authentication

### Configuration

#### SMTP Configuration

Email Magic Link requires SMTP configuration for email delivery:

- **SMTP Host**: SMTP server hostname (e.g., `smtp.gmail.com`)
- **SMTP Port**: SMTP server port (e.g., `587` for TLS, `465` for SSL)
- **SMTP User**: SMTP username (usually your email address)
- **SMTP Password**: SMTP password (use app-specific password for Gmail/Outlook)
- **SMTP Use TLS**: Enable TLS for SMTP connection (default: `true`)
- **From Email**: Email address that will appear as the sender
- **From Name**: Display name that will appear as the sender (default: "Leyzen Vault")

#### SMTP Configuration Testing

The Admin Panel includes built-in SMTP configuration testing for Email Magic Link providers:

1. **Navigate to Admin Panel** → **Authentication Tab**
2. **Find Email Magic Link Provider** – Locate the Email Magic Link provider
3. **Test SMTP Configuration** – Click "Test SMTP Configuration" button
4. **Review Test Results** – Check test results for success or error messages
5. **Fix Configuration** – If test fails, review error messages and update SMTP configuration

#### Magic Link Expiry

Magic links have configurable expiry times:

- **Default Expiry**: 10 minutes (configurable via `EMAIL_VERIFICATION_EXPIRY_MINUTES` environment variable)
- **Expiry Range**: 1 minute to 24 hours (1440 minutes)
- **Security**: Expired magic links cannot be used for authentication

### Security Considerations

- **Token Security**: Magic link tokens are cryptographically secure and time-limited
- **Single Use**: Magic link tokens are single-use and invalidated after successful authentication
- **Email Verification**: Email Magic Link requires email verification (users must have a valid email address)
- **SMTP Security**: SMTP connections should use TLS/SSL for secure email delivery
- **Link Expiry**: Short expiry times (10 minutes) reduce the risk of unauthorized access

## Domain Rules

Domain rules allow administrators to map email domains to specific SSO providers, enabling domain-based authentication.

### How Domain Rules Work

1. **Domain Pattern Matching** – Domain rules match email domains using pattern matching (e.g., `@example.com`, `@*.example.com`)
2. **SSO Provider Mapping** – Matching domains are mapped to specific SSO providers
3. **Automatic SSO Redirect** – Users with matching email domains are automatically redirected to the configured SSO provider
4. **Fallback to Password** – If SSO authentication fails, users can fall back to password authentication (if enabled)

### Creating Domain Rules

1. **Navigate to Admin Panel** → **Authentication Tab**
2. **Open Domain Rules Section** – Click on "Domain Rules" in the Authentication tab
3. **Create New Rule** – Click "Create Domain Rule" button
4. **Configure Rule**:
   - **Domain Pattern**: Email domain pattern (e.g., `@example.com`, `@*.example.com`)
   - **SSO Provider**: Select the SSO provider to use for this domain
   - **Priority**: Rule priority (higher priority rules are evaluated first)
5. **Save Rule** – Click "Save" to create the domain rule

### Domain Rule Examples

- **Exact Domain Match**: `@example.com` – Matches all emails from `example.com`
- **Wildcard Domain Match**: `@*.example.com` – Matches all emails from subdomains of `example.com` (e.g., `@admin.example.com`, `@users.example.com`)
- **Multiple Rules**: Multiple domain rules can be created for different domains or subdomains

### Domain Rule Management

Domain rules are managed alongside SSO provider configuration in the Admin Panel's "Authentication" tab:

- **Create**: Create new domain rules for specific email domains
- **Edit**: Update domain rule configuration (domain pattern, SSO provider, priority)
- **Delete**: Remove domain rules that are no longer needed
- **Priority**: Adjust rule priority to control evaluation order

## Password Authentication Toggle

Administrators can disable password authentication and CAPTCHA, requiring users to authenticate via SSO providers only.

### Enabling Password Authentication Toggle

1. **Navigate to Admin Panel** → **Authentication Tab**
2. **Find Password Authentication Toggle** – Locate the "Password Authentication" toggle
3. **Disable Password Authentication** – Toggle "Password Authentication" to disabled
4. **Verify Active SSO Providers** – Ensure at least one active SSO provider (including Email Magic Link) is configured
5. **Save Settings** – Click "Save" to apply the changes

### Requirements

- **At Least One Active SSO Provider**: If password authentication is disabled, at least one active SSO provider (including Email Magic Link) must be active
- **Existing Users**: Existing users can still authenticate via SSO providers that map to their email address
- **New Users**: New users must use SSO authentication (password registration is disabled)

### Security Considerations

- **SSO Provider Availability**: Ensure SSO providers are highly available and reliable
- **Backup Authentication**: Consider keeping Email Magic Link as a backup authentication method
- **User Communication**: Inform users about the change to SSO-only authentication
- **Migration Plan**: Plan migration from password authentication to SSO authentication

## SSO Callback Handling

SSO authentication uses callback URLs to handle authentication responses from identity providers.

### Callback URL Structure

- **Base URL**: Determined by `VAULT_URL` environment variable (required for security)
- **Callback Path**: `/api/sso/callback/<provider_id>`
- **Full Callback URL**: `https://vault.example.com/api/sso/callback/<provider_id>`

### Callback Flow

1. **User Initiates SSO** – User clicks "Sign in with [Provider]" on the login page
2. **Redirect to Identity Provider** – User is redirected to the identity provider's authentication page
3. **User Authenticates** – User authenticates with the identity provider
4. **Callback to Leyzen Vault** – Identity provider redirects user back to Leyzen Vault callback URL
5. **Token Exchange** – Leyzen Vault exchanges authorization code for access token
6. **User Information Retrieval** – Leyzen Vault retrieves user information from identity provider
7. **User Creation/Login** – Leyzen Vault creates or logs in the user
8. **Redirect to Dashboard** – User is redirected to the dashboard on successful authentication

### Error Handling

- **Invalid Callback**: Invalid callback URLs are rejected with error messages
- **Authentication Failure**: Authentication failures are displayed to users with error messages
- **Provider Errors**: Provider-specific errors are logged and displayed to users
- **URL Cleanup**: Error parameters are automatically removed from URLs after display

### Security Considerations

- **Host Header Validation**: Host header is validated against `VAULT_URL` to prevent Host header injection attacks
- **Callback URL Validation**: Callback URLs are validated to ensure they match the configured `VAULT_URL`
- **Token Security**: Authorization codes and access tokens are handled securely and never exposed to clients
- **CSRF Protection**: SSO callback endpoints are protected against CSRF attacks

## Configuration

### Environment Variables

SSO configuration uses the following environment variables:

- **VAULT_URL**: Base URL for the vault (required for SSO callback URLs)
- **SMTP_HOST**: SMTP server hostname (required for Email Magic Link)
- **SMTP_PORT**: SMTP server port (required for Email Magic Link)
- **SMTP_USER**: SMTP username (required for Email Magic Link)
- **SMTP_PASSWORD**: SMTP password (required for Email Magic Link)
- **SMTP_USE_TLS**: Enable TLS for SMTP connection (default: `true`)
- **SMTP_FROM_EMAIL**: From email address for Email Magic Link (defaults to `SMTP_USER`)
- **SMTP_FROM_NAME**: From name for Email Magic Link (default: "Leyzen Vault")
- **EMAIL_VERIFICATION_EXPIRY_MINUTES**: Magic link expiry time in minutes (default: `10`)

### Database Schema

SSO providers are stored in the `sso_providers` table:

- **id**: UUID primary key
- **name**: Provider name (unique)
- **provider_type**: Provider type (SAML, OAuth2, OIDC, Email Magic Link)
- **is_active**: Active status (boolean)
- **config**: Provider configuration (JSON string)
- **created_at**: Creation timestamp
- **updated_at**: Last update timestamp

Domain rules are stored in the `domain_rules` table:

- **id**: UUID primary key
- **domain_pattern**: Email domain pattern (e.g., `@example.com`)
- **sso_provider_id**: Foreign key to `sso_providers` table
- **priority**: Rule priority (integer)
- **created_at**: Creation timestamp
- **updated_at**: Last update timestamp

## Security Best Practices

### SSO Provider Security

- **Use HTTPS**: Always use HTTPS for SSO callback URLs
- **Validate Callback URLs**: Validate callback URLs against `VAULT_URL` to prevent Host header injection
- **Secure Client Secrets**: Store client secrets securely and never expose them to clients
- **Rotate Secrets**: Regularly rotate client secrets and access tokens
- **Monitor Authentication**: Monitor SSO authentication attempts for suspicious activity

### Email Magic Link Security

- **SMTP Security**: Use TLS/SSL for SMTP connections
- **Short Expiry Times**: Use short expiry times (10 minutes) for magic links
- **Single Use Tokens**: Magic link tokens are single-use and invalidated after authentication
- **Email Verification**: Require email verification for Email Magic Link authentication
- **Rate Limiting**: Implement rate limiting for magic link requests to prevent abuse

### Domain Rules Security

- **Pattern Validation**: Validate domain patterns to prevent injection attacks
- **Priority Management**: Use priority to control rule evaluation order
- **Regular Review**: Regularly review domain rules to ensure they are still needed
- **Audit Logging**: Log domain rule changes for audit purposes

## Troubleshooting

### Common Issues

#### SSO Provider Not Working

**Problem**: SSO provider authentication fails.

**Solutions**:

- Verify SSO provider configuration (Client ID, Client Secret, URLs)
- Check callback URL matches `VAULT_URL` configuration
- Verify SSO provider is active in Admin Panel
- Check identity provider logs for authentication errors
- Verify `VAULT_URL` is correctly configured in environment variables

#### Email Magic Link Not Sending

**Problem**: Email Magic Link emails are not being sent.

**Solutions**:

- Verify SMTP configuration (Host, Port, User, Password)
- Test SMTP configuration using Admin Panel's built-in testing
- Check SMTP server logs for delivery errors
- Verify `SMTP_FROM_EMAIL` is set correctly
- Check email server firewall rules for SMTP port access

#### Domain Rules Not Matching

**Problem**: Domain rules are not matching user email addresses.

**Solutions**:

- Verify domain pattern matches user email domains
- Check domain rule priority (higher priority rules are evaluated first)
- Verify SSO provider is active and configured correctly
- Test domain pattern matching with sample email addresses

#### Callback URL Mismatch

**Problem**: SSO callback fails with "callback URL mismatch" error.

**Solutions**:

- Verify `VAULT_URL` matches the callback URL configured in identity provider
- Check Host header validation is not blocking legitimate requests
- Verify callback URL format: `https://vault.example.com/api/sso/callback/<provider_id>`
- Check identity provider callback URL configuration

### Getting Help

For detailed SSO configuration and troubleshooting, see the [Security Model](Security-Model) documentation.

For general troubleshooting and questions, see the [FAQ](FAQ) page.

---

← [Previous](Security-Model) | [Home](Home) | [Next](Vault)
