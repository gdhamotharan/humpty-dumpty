# Daybooks Platform - Administrator Guide

**Version**: 2.0  
**Last Updated**: December 2025

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [User Management](#user-management)
3. [Organization Settings](#organization-settings)
4. [Security Configuration](#security-configuration)
5. [Integration Management](#integration-management)
6. [Monitoring & Alerts](#monitoring--alerts)
7. [Backup & Recovery](#backup--recovery)
8. [Troubleshooting](#troubleshooting)

---

## Getting Started

### First-Time Setup

1. **Access Admin Console**
   - Navigate to `https://app.daybooks.ai/admin`
   - Log in with your admin credentials
   - Complete MFA setup if prompted

2. **Organization Configuration**
   - Go to **Settings > Organization**
   - Set timezone and locale
   - Upload company logo
   - Configure default currency

3. **Initial User Import**
   - Navigate to **Users > Import**
   - Download CSV template
   - Fill in user details
   - Upload and review mappings
   - Click **Import Users**

### Admin Dashboard Overview

```
┌────────────────────────────────────────────────────────────────┐
│  Admin Dashboard                                                │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐│
│  │ Active Users│ │System Health│ │ Open Tickets│ │ Storage   ││
│  │    1,247    │ │    99.9%    │ │     12      │ │   75GB    ││
│  └─────────────┘ └─────────────┘ └─────────────┘ └───────────┘│
│                                                                 │
│  Recent Activity          │  System Alerts                     │
│  ─────────────────────────│────────────────────────────────────│
│  • User john.doe logged in│  ⚠️ Storage at 75% capacity        │
│  • Settings updated       │  ℹ️ Scheduled maintenance 1/20     │
│  • New integration added  │                                    │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## User Management

### Creating Users

1. Navigate to **Users > Add User**
2. Fill in required fields:
   - Email address
   - First name, Last name
   - Role assignment
   - Department
3. Optional: Send welcome email with temporary password

### User Roles

| Role | Description | Permissions |
|------|-------------|-------------|
| Super Admin | Full system access | All permissions |
| Tenant Admin | Organization admin | All org-level permissions |
| Manager | Department manager | Module-specific admin |
| User | Standard user | Feature access |
| Viewer | Read-only access | View only |

### Role Customization

1. Go to **Settings > Roles & Permissions**
2. Click **Create Custom Role** or edit existing
3. Select permissions by module:
   - Inventory: View, Create, Edit, Delete, Approve
   - Finance: View, Create, Post, Approve
   - HR: View, Create, Edit, Sensitive Data

### Deactivating Users

1. Navigate to **Users > [User Name]**
2. Click **Actions > Deactivate**
3. Choose deactivation options:
   - Revoke all active sessions
   - Transfer ownership of items
   - Archive user data
4. Confirm deactivation

### Password Policies

Configure at **Settings > Security > Password Policy**:

| Setting | Recommended Value |
|---------|-------------------|
| Minimum length | 12 characters |
| Require uppercase | Yes |
| Require numbers | Yes |
| Require symbols | Yes |
| Password history | 12 previous |
| Max age | 90 days |
| Lockout threshold | 5 attempts |
| Lockout duration | 30 minutes |

---

## Organization Settings

### General Settings

**Settings > Organization > General**

- **Organization Name**: Displayed in UI and exports
- **Primary Domain**: For SSO and email validation
- **Timezone**: Default for reports and scheduling
- **Date Format**: MM/DD/YYYY or DD/MM/YYYY
- **Number Format**: 1,000.00 or 1.000,00

### Module Activation

Control which modules are available:

**Settings > Organization > Modules**

```
┌─────────────────────────────────────────────────────────┐
│  Module Configuration                                    │
├─────────────────────────────────────────────────────────┤
│  ☑ Inventory Management                    [Configure]  │
│  ☑ Sales & Distribution                    [Configure]  │
│  ☑ Procurement                             [Configure]  │
│  ☑ Finance & Accounting                    [Configure]  │
│  ☑ Human Capital Management                [Configure]  │
│  ☐ Field Service Management                [Enable]     │
│  ☐ Advanced Planning                       [Enable]     │
└─────────────────────────────────────────────────────────┘
```

### Data Retention Settings

**Settings > Organization > Data Retention**

| Data Type | Default | Configurable Range |
|-----------|---------|-------------------|
| Transaction logs | 7 years | 1-10 years |
| Audit trails | 7 years | 1-10 years |
| User activity | 2 years | 1-7 years |
| Archived documents | 10 years | 1-unlimited |
| Backups | 30 days | 7-90 days |

---

## Security Configuration

### Multi-Factor Authentication

**Settings > Security > MFA**

1. **Enforcement Options**:
   - Disabled
   - Optional (user choice)
   - Required for admins
   - Required for all users

2. **Allowed Methods**:
   - TOTP Authenticator (Google, Microsoft, Authy)
   - SMS (backup only)
   - Hardware keys (FIDO2)

3. **Recovery Options**:
   - Recovery codes (one-time use)
   - Admin reset capability

### Single Sign-On (SSO)

**Settings > Security > SSO**

#### SAML 2.0 Configuration

```yaml
Identity Provider: Azure AD / Okta / OneLogin
Entity ID: https://sso.daybooks.ai/saml/metadata
ACS URL: https://api.daybooks.ai/auth/saml/callback
SLO URL: https://api.daybooks.ai/auth/saml/logout
Name ID Format: emailAddress
```

#### OIDC Configuration

```yaml
Client ID: [Your Client ID]
Client Secret: [Your Client Secret]
Authorization URL: https://login.company.com/oauth2/authorize
Token URL: https://login.company.com/oauth2/token
User Info URL: https://login.company.com/oauth2/userinfo
Scopes: openid email profile
```

### IP Allowlisting

**Settings > Security > IP Restrictions**

1. Enable IP restrictions
2. Add allowed IP ranges:
   - Office network: `203.0.113.0/24`
   - VPN: `10.0.0.0/8`
3. Configure bypass for specific users

### Session Settings

| Setting | Recommended |
|---------|-------------|
| Session timeout (idle) | 30 minutes |
| Absolute timeout | 8 hours |
| Concurrent sessions | 3 max |
| Remember me duration | 14 days |

---

## Integration Management

### API Keys

**Settings > Integrations > API Keys**

1. Click **Generate New Key**
2. Configure:
   - Name: Descriptive identifier
   - Permissions: Select scopes
   - Expiration: 90 days recommended
   - IP restrictions (optional)
3. Copy key immediately (shown once)

### Pre-Built Integrations

| Integration | Status | Actions |
|-------------|--------|---------|
| SAP | ⚙️ Configure | Connect, Sync, Logs |
| Salesforce | ✅ Connected | Sync, Logs, Disconnect |
| QuickBooks | ⚙️ Configure | Connect, Settings |
| Teams | ✅ Connected | Notifications, Disconnect |

### Webhook Management

**Settings > Integrations > Webhooks**

1. Add endpoint URL
2. Select events to subscribe:
   - `order.created`
   - `order.status_changed`
   - `inventory.low_stock`
3. Set retry policy
4. Test webhook delivery

### File Storage Configuration

**Settings > Integrations > Storage**

Options:
- **Daybooks Cloud** (default): Managed, encrypted
- **AWS S3**: Bring your own bucket
- **Azure Blob**: Azure integration
- **Google Cloud Storage**: GCP integration

---

## Monitoring & Alerts

### System Health Dashboard

**Admin > Monitoring > Health**

```
┌────────────────────────────────────────────────────────────────┐
│  System Health                                                  │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  API Response Time        │  Database Performance              │
│  ────────────────────────│─────────────────────────────────────│
│  Avg: 145ms              │  Query Time: 12ms avg               │
│  P95: 320ms              │  Connections: 45/100                │
│  P99: 580ms              │  Replication Lag: 0ms               │
│                          │                                      │
│  Error Rate              │  Background Jobs                     │
│  ────────────────────────│─────────────────────────────────────│
│  Last Hour: 0.02%        │  Queued: 12                         │
│  Last 24h: 0.01%         │  Processing: 3                      │
│                          │  Failed: 0                          │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Alert Configuration

**Admin > Monitoring > Alerts**

Create alert rules:

| Condition | Threshold | Action |
|-----------|-----------|--------|
| Error rate > 1% | 5 min window | Email + Webhook |
| Response time > 500ms | P95, 10 min | Email |
| Failed logins > 10 | Per user, 15 min | Email + Lock |
| Storage > 90% | - | Email |

### Activity Logs

**Admin > Monitoring > Activity**

Filterable audit log:
- User actions
- System events
- Security events
- Integration activity

Export to CSV or JSON for compliance.

---

## Backup & Recovery

### Automated Backups

Backups are automatic and include:
- Full database (daily)
- Incremental changes (hourly)
- Document storage (daily)
- Configuration (on change)

**Retention**: 30 days by default

### Manual Backup

**Admin > Backup > Create Backup**

1. Select backup type:
   - Full backup
   - Configuration only
   - Specific modules
2. Choose destination:
   - Daybooks Cloud
   - Download
   - External storage
3. Initiate backup

### Point-in-Time Recovery

**Admin > Backup > Restore**

1. Select restore point (datetime)
2. Choose scope:
   - Full restore
   - Specific tables
   - Configuration only
3. Preview changes
4. Confirm restore

⚠️ **Warning**: Restoration will overwrite current data

### Data Export

**Admin > Data > Export**

Export options:
- **Full Export**: All data in JSON/CSV
- **Module Export**: Specific modules
- **Compliance Export**: Formatted for auditors
- **Migration Export**: For platform migration

---

## Troubleshooting

### Common Issues

#### Users Can't Log In

1. Check user status (active/locked)
2. Verify password policy compliance
3. Check IP restrictions
4. Review MFA configuration
5. Check SSO provider status

#### Slow Performance

1. Check **Admin > Monitoring > Health**
2. Review large data operations in progress
3. Check integration sync status
4. Contact support if persists

#### Integration Failures

1. Check **Integrations > [Name] > Logs**
2. Verify API credentials are valid
3. Check rate limits
4. Test connectivity to external service

#### Missing Data

1. Check user permissions
2. Verify data filters/views
3. Review audit log for deletions
4. Check data retention settings

### Support Escalation

**Tier 1**: In-app chat (response: <1 hour)
**Tier 2**: Email support@daybooks.ai (response: <4 hours)
**Tier 3**: Phone (Enterprise only): +1-800-DAYBOOKS

### Diagnostic Tools

**Admin > Tools > Diagnostics**

- Connection test to all services
- Database health check
- Storage verification
- Integration connectivity test

### Maintenance Windows

Scheduled maintenance is announced:
- 72 hours in advance (email)
- In-app banner
- Status page: status.daybooks.ai

---

## Appendices

### A. Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+K` | Quick search |
| `Ctrl+/` | Help |
| `Ctrl+S` | Save |
| `Esc` | Close modal |

### B. Contact Information

| Resource | Contact |
|----------|---------|
| Technical Support | support@daybooks.ai |
| Security Issues | security@daybooks.ai |
| Sales | sales@daybooks.ai |
| Status Page | status.daybooks.ai |
| Documentation | docs.daybooks.ai |

### C. Glossary

- **Tenant**: An organization using the platform
- **Module**: A functional area (Inventory, Finance, etc.)
- **Role**: A set of permissions assigned to users
- **Integration**: Connection to external system

---

*Last Updated: December 2025*
