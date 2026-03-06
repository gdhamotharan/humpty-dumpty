# Credential Management

## Overview

This document describes the secure credential management process for Daybooks deployments. Following these procedures ensures that your production environment is properly secured with unique, strong credentials.

## Generating Super Admin Credentials

Before deploying to production, you **must** generate secure admin credentials:

```bash
cd backend
pnpm run generate:admin-credentials
```

This interactive script will:
1. Prompt for admin email address
2. Generate or accept a strong password (minimum 16 characters)
3. Generate a TOTP MFA secret for authenticator apps
4. Output environment variables to add to production

### Example Output

```
═════════════════════════════════════════════════════════════════
🔐 Daybooks Super Admin Credential Generator
═════════════════════════════════════════════════════════════════

💡 Suggested secure password: Kx9#mP2$vL8@nQ5

✅ Credentials generated successfully!

──────────────────────────────────────────────────────────────────
Add these lines to your .env file:

SUPER_ADMIN_EMAIL=admin@yourcompany.com
SUPER_ADMIN_PASSWORD_HASH=$2a$12$...
SUPER_ADMIN_MFA_SECRET=JBSWY3DPEHPK3PXP...
──────────────────────────────────────────────────────────────────
```

## Required Environment Variables

### Production Required

```bash
# Super Admin Credentials
SUPER_ADMIN_EMAIL=admin@yourcompany.com
SUPER_ADMIN_PASSWORD_HASH=$2a$12$...  # Generated bcrypt hash
SUPER_ADMIN_MFA_SECRET=JBSWY3DPEHPK3PXP...  # 32-char base32 string

# Security Keys
JWT_SECRET=your-64-char-random-hex-string
ENCRYPTION_KEY=your-64-char-random-hex-string

# Database
DATABASE_URL=postgresql://user:pass@host:5432/dbname?sslmode=require
```

### Optional Security Settings

```bash
# Require MFA for all admin logins
REQUIRE_ADMIN_MFA=true

# Session timeout (seconds)
SESSION_TIMEOUT=3600

# Maximum login attempts before lockout
MAX_LOGIN_ATTEMPTS=5
```

## Generating Security Keys

### JWT Secret
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### Encryption Key
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Or use the helper script:
```bash
npx ts-node backend/scripts/generate-encryption-key.ts
```

## MFA Setup

After generating credentials, set up MFA in your authenticator app:

### Manual Entry
1. Open your authenticator app (Google Authenticator, Authy, 1Password, etc.)
2. Add a new account manually
3. Enter these details:
   - **Account Name**: Daybooks Super Admin
   - **Secret Key**: The SUPER_ADMIN_MFA_SECRET value
   - **Type**: Time-based (TOTP)
   - **Digits**: 6
   - **Period**: 30 seconds

### QR Code
Generate a QR code URL for easier setup:
```
https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=otpauth://totp/Daybooks:SuperAdmin?secret=YOUR_MFA_SECRET&issuer=Daybooks
```

## Security Best Practices

### 1. Never Commit Credentials
- Add `.env` to `.gitignore`
- Use environment variables or secrets management
- Never log or display credential values

### 2. Use Different Credentials Per Environment
- Development: Use default dev credentials (disabled in production)
- Staging: Unique credentials, can share structure
- Production: Completely unique, maximum security

### 3. Rotate Credentials Regularly
- Super admin password: Every 90 days
- JWT secret: Every 180 days or on suspected compromise
- Encryption key: Annually (requires data re-encryption)

### 4. Store Credentials Securely
- Use a password manager (1Password, Bitwarden, LastPass)
- For production: Use secrets management (AWS Secrets Manager, HashiCorp Vault)
- Keep offline backup of recovery codes

### 5. Audit Access
- Monitor admin login attempts
- Review access logs regularly
- Set up alerts for suspicious activity

## Startup Validation

The server validates credentials on startup. If validation fails:

```
❌ Credential validation failed:
   - SUPER_ADMIN_PASSWORD_HASH is required in production
   - JWT_SECRET must be at least 32 characters in production

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Generate proper credentials with:
  cd backend && pnpm run generate:admin-credentials
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Manual Validation
```bash
cd backend
pnpm run validate:credentials
```

## Troubleshooting

### "Credential validation failed" on startup

1. Ensure all required environment variables are set
2. Verify the password hash is a valid bcrypt hash (starts with `$2a$`, `$2b$`, or `$2y$`)
3. Check that JWT_SECRET is at least 32 characters
4. Run `pnpm run validate:credentials` for detailed errors

### "Invalid bcrypt hash" error

The password hash must be generated using bcrypt with cost factor 10 or higher:
```bash
# Generate a new hash
node -e "require('bcryptjs').hash('your-password', 12).then(console.log)"
```

### Forgot admin password

Options:
1. Generate new credentials and update environment variables
2. Use database direct access to update the user record (not recommended)
3. Contact system administrator with recovery code

### MFA not working

1. Verify time sync on server and device (TOTP is time-sensitive)
2. Check MFA secret is exactly as generated (base32, no spaces)
3. Ensure authenticator app is using TOTP, not HOTP
4. Try the next/previous code (window tolerance is ±30 seconds)

## Development Mode

In development (`NODE_ENV !== 'production'`), the system uses fallback credentials:

- **Email**: `gdhamotharan@daybooks.com`
- **Password**: Auto-generated per session (`Init-<UUID>`)
- **MFA**: Enabled with test secret

⚠️ **These credentials are disabled in production mode.** The server will refuse to start without properly configured credentials.

## Related Documentation

- [Environment Configuration](./../guides/environment-setup.md)
- [Security Architecture](./../security/architecture.md)
- [Authentication Flow](./../security/authentication.md)
