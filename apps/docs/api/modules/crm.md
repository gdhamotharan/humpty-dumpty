---
id: crm
title: CRM API
sidebar_position: 1
---

# CRM API

The CRM module provides account, contact, opportunity, and lead management.

## Accounts

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/crm/accounts` | List accounts |
| POST | `/api/crm/accounts` | Create account |
| GET | `/api/crm/accounts/:id` | Get account |
| PUT | `/api/crm/accounts/:id` | Update account |
| DELETE | `/api/crm/accounts/:id` | Delete account |

### Create Account

```bash
POST /api/crm/accounts
{
  "name": "Acme Corp",
  "industry": "Technology",
  "website": "https://acme.com",
  "annualRevenue": 5000000
}
```

## Contacts

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/crm/contacts` | List contacts |
| POST | `/api/crm/contacts` | Create contact |
| GET | `/api/crm/contacts/:id` | Get contact |
| PUT | `/api/crm/contacts/:id` | Update contact |
| DELETE | `/api/crm/contacts/:id` | Delete contact |

## Opportunities

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/crm/opportunities` | List opportunities |
| POST | `/api/crm/opportunities` | Create opportunity |
| GET | `/api/crm/opportunities/:id` | Get opportunity |
| PUT | `/api/crm/opportunities/:id` | Update opportunity |
| DELETE | `/api/crm/opportunities/:id` | Delete opportunity |
| GET | `/api/crm/pipeline` | Pipeline summary |

### Pipeline Stages

`PROSPECTING` → `QUALIFICATION` → `PROPOSAL` → `NEGOTIATION` → `CLOSED_WON` / `CLOSED_LOST`

## Leads

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/crm/leads` | List leads |
| POST | `/api/crm/leads` | Create lead |
| PUT | `/api/crm/leads/:id` | Update lead |
| POST | `/api/crm/leads/:id/convert` | Convert to contact + opportunity |

### Lead Statuses

`NEW` → `CONTACTED` → `QUALIFIED` → `CONVERTED` / `DISQUALIFIED`
