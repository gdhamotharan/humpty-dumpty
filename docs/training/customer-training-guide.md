# Daybooks Platform Customer Training Guide

**Version**: 1.0  
**Duration**: 2 Days (16 Hours)  
**Audience**: End Users, Supervisors, Administrators  
**Prerequisites**: Basic computer skills, familiarity with business processes

---

## Table of Contents

1. [Training Overview](#training-overview)
2. [Day 1: Core Operations](#day-1-core-operations)
3. [Day 2: Advanced Features & Administration](#day-2-advanced-features--administration)
4. [Quick Reference Cards](#quick-reference-cards)
5. [Hands-On Exercises](#hands-on-exercises)
6. [Troubleshooting Guide](#troubleshooting-guide)
7. [Certification Assessment](#certification-assessment)

---

## Training Overview

### Objectives

By the end of this training, participants will be able to:

1. Navigate the Daybooks Platform interface confidently
2. Execute core business processes (receiving, picking, shipping, production)
3. Use AI-powered features for decision support
4. Generate reports and dashboards
5. Troubleshoot common issues independently
6. Administer user accounts and system settings (administrators only)

### Training Environment

- **URL**: https://training.daybooks-platform.com
- **Training Tenant**: `training_[company_name]`
- **Sample Data**: Pre-loaded with realistic scenarios

### Materials Provided

- [ ] This training guide (digital + printed)
- [ ] Quick reference cards (laminated)
- [ ] Practice exercises workbook
- [ ] Certification exam access

---

## Day 1: Core Operations

### Session 1: Platform Orientation (2 hours)

#### 1.1 Logging In and Navigation

**Login Process:**
1. Open your web browser (Chrome recommended)
2. Navigate to https://app.daybooks-platform.com
3. Enter your email and password
4. Complete MFA verification (if enabled)
5. Select your organization (if multiple)

**Main Navigation:**
| Area | Purpose | Icon |
|------|---------|------|
| Dashboard | Overview & KPIs | 📊 |
| Warehouse | Inventory operations | 🏭 |
| Sales | Order management | 💰 |
| Procurement | Purchase orders | 🛒 |
| Manufacturing | Production control | ⚙️ |
| Field Service | Service dispatching | 🔧 |
| Reports | Analytics & exports | 📈 |
| Settings | Configuration | ⚙️ |

**Quick Tips:**
- Press `Ctrl + K` (Windows) or `Cmd + K` (Mac) for command palette
- Use the search bar for quick navigation
- Pin frequently used pages to your sidebar
- Set your default dashboard view

#### 1.2 Understanding the Dashboard

**Key Dashboard Components:**
1. **Summary Cards** - KPIs at a glance
2. **Charts** - Visual trends and comparisons
3. **Alerts Panel** - Action items requiring attention
4. **Activity Feed** - Recent system events
5. **Quick Actions** - Common tasks

**🎯 Exercise 1.1: Dashboard Exploration**
> Navigate to the Dashboard and identify:
> - Today's open orders count
> - Current inventory value
> - Any critical alerts
> - The top-selling product this week

---

### Session 2: Warehouse Operations (3 hours)

#### 2.1 Goods Receiving

**Process Flow:**
```
PO Arrives → Verify Delivery → Create Goods Receipt → QC Check → Putaway
```

**Steps to Receive Goods:**
1. Navigate to **Warehouse** → **Receiving**
2. Click **+ New Receipt** or scan inbound barcode
3. Select or scan the Purchase Order number
4. Verify item quantities against packing slip
5. Enter any variances or damages
6. Assign storage locations
7. Complete receipt

**Quality Check Options:**
- **Skip QC** - For pre-approved vendors
- **Sampling QC** - Check percentage of items
- **Full QC** - Inspect every unit
- **AI-Assisted** - Let system recommend based on vendor history

**🎯 Exercise 2.1: Process a Goods Receipt**
> 1. Go to Warehouse → Receiving
> 2. Find PO #PO-TRAIN-001
> 3. Receive 100 units of Widget A
> 4. Report 2 units damaged
> 5. Complete the receipt with putaway to LOC-A-01-01

#### 2.2 Picking Operations

**Pick Methods:**
| Method | Best For | Description |
|--------|----------|-------------|
| Single Order | Small orders | One order at a time |
| Batch | Multiple small orders | Group similar items |
| Wave | Large volume | Scheduled release times |
| Zone | Large warehouses | By warehouse area |

**Picking Process:**
1. Navigate to **Warehouse** → **Picking**
2. Select orders to pick (or let system optimize)
3. Generate pick list
4. Follow optimized route on screen
5. Scan items and locations
6. Confirm quantities
7. Stage for shipping

**Using Mobile Device:**
- Open Daybooks Mobile app
- Scan your user badge
- Select "Picking" from menu
- Follow on-screen instructions
- Use camera to scan barcodes

**🎯 Exercise 2.2: Complete a Pick List**
> 1. Go to Warehouse → Picking
> 2. Create pick list for SO-TRAIN-001
> 3. Pick all items following the system route
> 4. Stage at Dock 01

#### 2.3 Shipping

**Shipping Workflow:**
1. Select staged orders
2. Choose carrier and service
3. Generate shipping labels
4. Load onto vehicle
5. Confirm dispatch
6. Track delivery

**Carrier Integration:**
- UPS, FedEx, USPS built-in
- Auto rate shopping
- Label printing to thermal printers
- Tracking number auto-capture

**🎯 Exercise 2.3: Ship an Order**
> 1. Go to Warehouse → Shipping
> 2. Find the staged order from Exercise 2.2
> 3. Select UPS Ground as carrier
> 4. Generate and print label
> 5. Confirm shipment

---

### Session 3: Sales Order Management (2 hours)

#### 3.1 Creating Sales Orders

**Order Entry Methods:**
- Manual entry
- Customer portal (B2B)
- EDI integration
- API (e-commerce)

**Manual Order Entry:**
1. Navigate to **Sales** → **Orders**
2. Click **+ New Order**
3. Select or create customer
4. Add products (search or scan)
5. Adjust quantities and pricing
6. Select shipping address
7. Review and confirm

**ATP (Available to Promise):**
- System checks real-time inventory
- Shows available quantities by location
- Suggests alternatives if out of stock
- Reserves inventory upon confirmation

**🎯 Exercise 3.1: Create a Sales Order**
> 1. Go to Sales → Orders → + New Order
> 2. Customer: "Training Corp" (CUST-TRAIN-001)
> 3. Add: 25x Widget A, 10x Widget B
> 4. Use standard pricing
> 5. Ship to default address
> 6. Confirm the order

#### 3.2 Order Lifecycle

```
Draft → Confirmed → Picking → Packed → Shipped → Delivered → Invoiced
```

**Order Actions:**
| Status | Available Actions |
|--------|-------------------|
| Draft | Edit, Delete, Confirm |
| Confirmed | Release to warehouse, Modify, Cancel |
| Picking | View progress, Expedite |
| Packed | Ship, Hold |
| Shipped | Track, Update delivery |
| Delivered | Invoice, Complete |

---

### Session 4: Procurement Basics (1 hour)

#### 4.1 Purchase Order Creation

**When to Create POs:**
- Below reorder point
- Production requirements
- Customer orders (MTO)
- AI recommendations

**PO Creation Steps:**
1. Navigate to **Procurement** → **Purchase Orders**
2. Click **+ New PO**
3. Select vendor
4. Add materials and quantities
5. Set delivery date
6. Request approval (if required)
7. Send to vendor

**🎯 Exercise 4.1: Create a Purchase Order**
> 1. Go to Procurement → Purchase Orders
> 2. Vendor: "Training Supplier Inc"
> 3. Add: 500x Raw Material A
> 4. Delivery: 2 weeks from today
> 5. Submit for approval

---

## Day 2: Advanced Features & Administration

### Session 5: Manufacturing Operations (2 hours)

#### 5.1 Work Order Management

**Work Order Lifecycle:**
```
Created → Released → Started → In Progress → Completed → Closed
```

**Starting a Work Order:**
1. Navigate to **Manufacturing** → **Work Orders**
2. Find released work order
3. Click **Start Production**
4. Select work center/machine
5. Confirm operator
6. Begin production

**Progress Reporting:**
- Report quantities produced
- Log scrap and reasons
- Record labor hours
- Report machine downtime
- Attach quality data

**🎯 Exercise 5.1: Run a Production Order**
> 1. Go to Manufacturing → Work Orders
> 2. Find WO-TRAIN-001
> 3. Start production at Work Center 01
> 4. Report 50 units produced, 2 scrapped
> 5. Complete the work order

#### 5.2 Shop Floor Dashboard

**Real-time Visibility:**
- Work center status (Running/Idle/Down)
- Current work order progress
- OEE metrics per machine
- Active alerts and notifications

**OEE Components:**
| Metric | Formula | Target |
|--------|---------|--------|
| Availability | Runtime / Planned Time | >90% |
| Performance | Actual Output / Target Output | >95% |
| Quality | Good Units / Total Units | >99% |
| **OEE** | A × P × Q | >85% |

---

### Session 6: AI-Powered Features (2 hours)

#### 6.1 AI Copilots Overview

**Available AI Assistants:**
| Copilot | Function |
|---------|----------|
| **Inventory Copilot** | Demand forecasting, reorder suggestions |
| **QA Copilot** | Auto-approval, defect prediction |
| **Production Copilot** | Schedule optimization, downtime prediction |
| **Dispatch Copilot** | Technician matching, route optimization |
| **Decision Copilot** | Multi-scenario what-if analysis |

#### 6.2 Using AI Recommendations

**Accepting/Rejecting AI Suggestions:**
1. Review the recommendation
2. Check the confidence score
3. Read the reasoning
4. Click **Accept** or **Reject**
5. Provide feedback (helps AI learn)

**Understanding Confidence Scores:**
| Score | Meaning | Action |
|-------|---------|--------|
| 95-100% | Very confident | Auto-approved (configurable) |
| 80-94% | Confident | Review recommended |
| 60-79% | Moderate | Manual review required |
| <60% | Low | Requires expert review |

**🎯 Exercise 6.1: Use AI Recommendations**
> 1. Go to Inventory → AI Recommendations
> 2. Review the reorder suggestions
> 3. Accept suggestion for Widget A
> 4. Reject suggestion for Widget B (provide reason)

#### 6.3 Decision Wizard

**What-If Analysis:**
1. Navigate to **Intelligence** → **Decision Wizard**
2. Select scenario type
3. Adjust variables
4. Run simulation
5. Compare outcomes
6. Select preferred option

---

### Session 7: Reporting & Analytics (2 hours)

#### 7.1 Standard Reports

**Report Categories:**
- **Inventory Reports**: Stock levels, aging, valuation
- **Sales Reports**: Orders, revenue, customer analysis
- **Procurement Reports**: PO status, vendor performance
- **Manufacturing Reports**: Production, OEE, quality
- **Financial Reports**: AR/AP aging, cash flow

**Running a Report:**
1. Navigate to **Reports**
2. Select report category
3. Choose specific report
4. Set parameters (date range, filters)
5. Click **Generate**
6. Export (PDF, Excel, CSV)

**🎯 Exercise 7.1: Generate Reports**
> Generate and export:
> 1. Inventory valuation report
> 2. Open sales orders report
> 3. Production summary for this week

#### 7.2 Custom Dashboards

**Creating a Dashboard:**
1. Go to **Dashboards** → **+ New Dashboard**
2. Name your dashboard
3. Add widgets (drag and drop)
4. Configure each widget
5. Arrange layout
6. Save and share

**Widget Types:**
- KPI cards
- Line/bar charts
- Pie charts
- Tables
- Maps
- Gauges

---

### Session 8: Administration (2 hours)

*For Administrators Only*

#### 8.1 User Management

**Creating Users:**
1. Navigate to **Admin** → **Users**
2. Click **+ Add User**
3. Enter email and name
4. Assign roles
5. Set permissions
6. Send invitation

**Roles and Permissions:**
| Role | Access Level |
|------|--------------|
| Admin | Full access |
| Manager | Department-wide |
| Supervisor | Team-level |
| Operator | Task-specific |
| Viewer | Read-only |

**🎯 Exercise 8.1: Create a User**
> 1. Go to Admin → Users
> 2. Create test user "training.user@company.com"
> 3. Assign "Warehouse Operator" role
> 4. Send invitation

#### 8.2 System Configuration

**Key Settings:**
- Company information
- Warehouses and locations
- Products and categories
- Vendors and customers
- Workflows and approvals
- Integrations

---

## Quick Reference Cards

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + K` | Command palette |
| `Ctrl/Cmd + S` | Save |
| `Ctrl/Cmd + F` | Search |
| `Esc` | Cancel/Close |
| `Enter` | Confirm |
| `Tab` | Next field |
| `Shift + Tab` | Previous field |

### Common Tasks Quick Reference

#### Receive Goods
```
Warehouse → Receiving → + New Receipt → Select PO → 
Enter quantities → Assign locations → Complete
```

#### Create Sales Order
```
Sales → Orders → + New Order → Select customer → 
Add items → Confirm pricing → Submit
```

#### Create Pick List
```
Warehouse → Picking → Select orders → 
Generate list → Pick items → Stage → Complete
```

#### Ship Order
```
Warehouse → Shipping → Select staged order → 
Choose carrier → Print label → Confirm dispatch
```

#### Create Work Order
```
Manufacturing → Work Orders → + New → 
Select product → Enter quantity → Set dates → Create
```

---

## Hands-On Exercises

### Exercise Set A: Complete Order Cycle

**Scenario**: Customer "ABC Corp" orders 50 widgets.

1. Create sales order for 50x Widget A
2. Check ATP availability
3. Confirm the order
4. Generate pick list
5. Complete picking
6. Create shipment with FedEx Ground
7. Print shipping label
8. Confirm dispatch

**Expected Time**: 15 minutes

### Exercise Set B: Procurement Cycle

**Scenario**: Inventory low on Raw Material X.

1. Review reorder recommendation
2. Create PO for 1000 units
3. Submit for approval
4. Simulate vendor shipment arrival
5. Create goods receipt
6. Complete QC inspection
7. Putaway to storage

**Expected Time**: 20 minutes

### Exercise Set C: Production Cycle

**Scenario**: Produce 100 finished goods.

1. Create work order
2. Release to shop floor
3. Issue materials from inventory
4. Start production
5. Report progress (partial)
6. Report completion
7. Receive finished goods to inventory

**Expected Time**: 20 minutes

---

## Troubleshooting Guide

### Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Can't login | Wrong password | Use "Forgot Password" |
| Page won't load | Session expired | Refresh and login again |
| Can't find order | Wrong tenant | Check tenant selector |
| Print not working | Printer offline | Check printer status |
| Barcode won't scan | Camera permission | Enable in browser settings |
| Slow performance | Too much data | Apply filters, reduce date range |

### Getting Help

1. **In-App Help**: Click `?` icon in top-right
2. **Search Documentation**: https://docs.daybooks-platform.com
3. **Submit Ticket**: Help → Submit Support Ticket
4. **Emergency**: support@daybooks-platform.com

---

## Certification Assessment

### Assessment Details

- **Duration**: 60 minutes
- **Questions**: 50 multiple choice + 5 practical
- **Passing Score**: 80%
- **Retakes**: 2 attempts allowed

### Topics Covered

1. Navigation and Interface (10%)
2. Warehouse Operations (25%)
3. Sales Order Management (20%)
4. Procurement (15%)
5. Manufacturing (15%)
6. AI Features (10%)
7. Administration (5%)

### Sample Questions

**Question 1**: What is the correct sequence for receiving goods?
- A) QC → Receipt → Putaway
- B) Receipt → QC → Putaway ✓
- C) Putaway → Receipt → QC
- D) QC → Putaway → Receipt

**Question 2**: What does ATP stand for?
- A) Automatic Transfer Processing
- B) Available to Promise ✓
- C) Advance Transport Planning
- D) Asset Tracking Protocol

**Question 3**: Which AI confidence score triggers automatic approval by default?
- A) 80%
- B) 85%
- C) 90%
- D) 95% ✓

---

## Training Completion Checklist

### Day 1 ☐
- [ ] Login and navigation
- [ ] Dashboard exploration
- [ ] Goods receiving
- [ ] Picking operations
- [ ] Shipping
- [ ] Sales order creation
- [ ] Purchase order creation

### Day 2 ☐
- [ ] Work order management
- [ ] Shop floor dashboard
- [ ] AI copilots usage
- [ ] Decision wizard
- [ ] Report generation
- [ ] Custom dashboards
- [ ] User management (admin)

### Assessment ☐
- [ ] Practice exercises completed
- [ ] Certification exam passed
- [ ] Certificate downloaded

---

## Contact Information

**Training Team**
- Email: training@daybooks-platform.com
- Phone: 1-800-DAYBOOKS-HELP

**Technical Support**
- Email: support@daybooks-platform.com
- Portal: https://support.daybooks-platform.com

**Account Manager**
- Contact your dedicated account manager for additional training sessions

---

*© 2025 Daybooks Platform. All rights reserved.*
