# Daybooks Platform - User Guide

**Version**: 2.0  
**Last Updated**: December 2025

---

## Welcome to Daybooks

Daybooks is an enterprise management platform that helps you manage your business operations efficiently. This guide will help you get started and make the most of the platform.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Dashboard & Navigation](#dashboard--navigation)
3. [Inventory Management](#inventory-management)
4. [Sales & Orders](#sales--orders)
5. [Procurement](#procurement)
6. [Finance](#finance)
7. [Mobile App](#mobile-app)
8. [Tips & Shortcuts](#tips--shortcuts)

---

## Getting Started

### Logging In

1. Go to `https://app.daybooks.ai`
2. Enter your email and password
3. Complete two-factor authentication if enabled
4. You'll land on your personalized dashboard

### First-Time Setup

1. **Update Your Profile**
   - Click your avatar (top right) → **Profile**
   - Add your profile photo
   - Set your timezone and notification preferences

2. **Set Up Two-Factor Authentication** (Recommended)
   - Go to **Settings > Security**
   - Click **Enable 2FA**
   - Scan QR code with authenticator app
   - Enter verification code

### Password Reset

If you forget your password:
1. Click **"Forgot Password"** on login page
2. Enter your email
3. Check your inbox for reset link
4. Create a new password meeting requirements:
   - At least 12 characters
   - Mix of uppercase, lowercase, numbers, symbols

---

## Dashboard & Navigation

### Main Navigation

```
┌─────────────────────────────────────────────────────────────────┐
│  [Logo]  Dashboard  Inventory  Sales  Procurement  Finance  ... │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                     Your Dashboard                        │   │
│  │                                                           │   │
│  │  Today's Tasks          Quick Actions                    │   │
│  │  ─────────────          ─────────────                    │   │
│  │  ✓ Review PO-1234       [+ New Order]                    │   │
│  │  • Approve invoice      [+ Create PO]                    │   │
│  │  • Check inventory      [Run Report]                     │   │
│  │                                                           │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Quick Search

Press `Ctrl+K` (or `Cmd+K` on Mac) to open quick search:
- Search orders, products, customers
- Jump to any page
- Access recent items

### Notifications

Click the bell icon to see:
- **Alerts**: Important items needing attention
- **Updates**: Status changes on items you follow
- **Messages**: Team communications

---

## Inventory Management

### Checking Stock Levels

1. Navigate to **Inventory > Stock Overview**
2. Use filters to narrow down:
   - Location/Warehouse
   - Product category
   - Stock status (In Stock, Low, Out)

### Stock Inquiry

To check a specific product:

1. Go to **Inventory > Products**
2. Search by name, SKU, or barcode
3. Click product to see:
   - Current stock by location
   - Reserved quantities
   - Incoming orders
   - Transaction history

### Recording Stock Adjustments

1. Go to **Inventory > Adjustments > New Adjustment**
2. Select adjustment type:
   - **Count Adjustment**: Physical count difference
   - **Damage**: Write-off damaged goods
   - **Transfer**: Move between locations
3. Enter quantities and reason
4. Submit for approval (if required)

### Cycle Counts

1. Go to **Inventory > Cycle Counts**
2. View assigned counts or create new
3. For each item:
   - Enter counted quantity
   - Note any discrepancies
   - Add photos if needed
4. Submit count for review

---

## Sales & Orders

### Creating a Sales Order

1. Go to **Sales > New Order**
2. Select or create customer
3. Add line items:
   - Search products
   - Enter quantities
   - Apply discounts if authorized
4. Set shipping details
5. Review totals
6. Click **Create Order**

### Order Status Workflow

```
DRAFT → CONFIRMED → PICKING → SHIPPED → DELIVERED → INVOICED → CLOSED
```

### Checking Order Status

1. Go to **Sales > Orders**
2. Find order by:
   - Order number
   - Customer name
   - Date range
3. Click order to see:
   - Current status
   - Shipment tracking
   - Invoice status

### Creating a Return

1. Find original order
2. Click **Actions > Create Return**
3. Select items being returned
4. Choose return reason
5. Specify return type:
   - **Refund**: Credit back to customer
   - **Exchange**: Replace with new items
6. Generate return label if needed
7. Submit return

---

## Procurement

### Creating a Purchase Requisition

1. Go to **Procurement > Requisitions > New**
2. Enter details:
   - Items needed
   - Quantities
   - Required by date
   - Cost center/Project
3. Add justification notes
4. Submit for approval

### Approval Workflow

```
SUBMITTED → MANAGER REVIEW → BUDGET APPROVAL → PURCHASING → APPROVED
```

You can track status at **Procurement > My Requests**

### Creating a Purchase Order

1. Go to **Procurement > Purchase Orders > New**
2. Select vendor
3. Add items:
   - From catalog
   - From approved requisition
   - Free-text item
4. Confirm pricing
5. Set delivery details
6. Send to vendor

### Recording Goods Receipt

When items arrive:

1. Go to **Procurement > Goods Receipts > New**
2. Select purchase order
3. For each line:
   - Enter quantity received
   - Note any damages
   - Assign storage location
4. Attach delivery note photo
5. Complete receipt

---

## Finance

### Viewing Financial Documents

**Finance > Documents** gives you access to:
- Invoices (incoming and outgoing)
- Credit notes
- Payment records
- Bank statements

### Submitting Expense Reports

1. Go to **Finance > Expenses > New Report**
2. Add expenses:
   - Upload receipt photo
   - Enter amount
   - Select category
   - Add notes
3. Submit for approval

### Checking Payment Status

**Finance > Payments** shows:
- Pending payments
- Completed payments
- Payment history

Filter by vendor, date, or status.

### Running Reports

1. Go to **Finance > Reports**
2. Select report type:
   - Profit & Loss
   - Balance Sheet
   - Aged Receivables
   - Aged Payables
3. Set parameters (date range, filters)
4. Click **Generate**
5. Export to PDF or Excel

---

## Mobile App

### Installing the App

1. Download from App Store or Google Play
2. Search "Daybooks Mobile"
3. Install and open
4. Scan QR code from web app settings
   - OR enter server URL and credentials

### Mobile Features

#### Warehouse Operations
- Barcode scanning for receiving
- Pick list execution
- Inventory counts
- Location lookups

#### Field Service
- View assigned work orders
- Update job status
- Capture customer signatures
- Record time and parts

#### Approvals
- Approve/reject from anywhere
- View supporting documents
- Add comments

### Offline Mode

The app works offline for:
- Viewing recently accessed data
- Scanning barcodes
- Recording counts

Data syncs automatically when online.

---

## Tips & Shortcuts

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+K` | Quick search |
| `Ctrl+N` | New item (context-aware) |
| `Ctrl+S` | Save current form |
| `Ctrl+P` | Print current view |
| `Esc` | Close modal/cancel |
| `?` | Show help |

### Power User Tips

1. **Saved Filters**: Save frequently used filter combinations
2. **Favorites**: Star items for quick access
3. **Custom Views**: Create personalized list views
4. **Bulk Actions**: Select multiple items for batch operations
5. **Export**: Most lists can be exported to Excel

### Notification Preferences

Control what notifications you receive:

1. Go to **Settings > Notifications**
2. For each category, choose:
   - In-app notification
   - Email notification
   - Push notification (mobile)
   - None

### Getting Help

- **In-App Help**: Click `?` icon on any page
- **Chat Support**: Click chat bubble (bottom right)
- **Documentation**: docs.daybooks.ai
- **Training Videos**: Learn at daybooks.ai/academy

---

## Common Tasks Quick Reference

| Task | Navigation |
|------|------------|
| Check stock | Inventory > Stock Overview |
| Create sales order | Sales > New Order |
| Submit expense | Finance > Expenses > New |
| Approve request | Notifications > Approvals |
| Run inventory report | Inventory > Reports |
| Find customer | Sales > Customers > Search |
| Create PO | Procurement > Purchase Orders > New |
| Record receipt | Procurement > Goods Receipts > New |

---

## Troubleshooting

### Page Won't Load

1. Refresh the page (`Ctrl+R`)
2. Clear browser cache
3. Try a different browser
4. Check internet connection

### Can't Find Something

1. Use global search (`Ctrl+K`)
2. Check your permission level
3. Verify filters aren't hiding results
4. Contact your administrator

### Data Looks Wrong

1. Refresh the page
2. Check selected date range
3. Verify filters and views
4. If persists, contact support

---

*Need more help? Visit docs.daybooks.ai or contact support@daybooks.ai*
