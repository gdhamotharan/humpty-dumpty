# User Acceptance Testing (UAT) Scenarios

**Document Version**: 1.0  
**UAT Duration**: 5 Business Days  
**Customer Sign-Off Required**: Yes  
**Last Updated**: December 2025

---

## Table of Contents

1. [UAT Overview](#uat-overview)
2. [Pre-UAT Checklist](#pre-uat-checklist)
3. [Test Scenarios by Module](#test-scenarios-by-module)
4. [Sign-Off Template](#sign-off-template)
5. [Defect Reporting](#defect-reporting)

---

## UAT Overview

### Purpose

User Acceptance Testing validates that the Daybooks Platform meets business requirements and is ready for production use. This document provides structured test scenarios for customer validation.

### UAT Team Composition

| Role | Responsibility | # Required |
|------|----------------|------------|
| UAT Lead | Coordinate testing, track progress | 1 |
| Business SME | Validate business logic | 2-3 |
| End Users | Execute day-to-day scenarios | 3-5 |
| IT Representative | Technical validation | 1 |
| Customer PM | Sign-off authority | 1 |

### Success Criteria

- [ ] All Critical scenarios pass (100%)
- [ ] All High-priority scenarios pass (100%)
- [ ] Medium-priority scenarios pass (≥90%)
- [ ] No open Critical or High defects
- [ ] Customer sign-off obtained

---

## Pre-UAT Checklist

### Environment Readiness

- [ ] UAT environment provisioned
- [ ] Production-like data loaded
- [ ] User accounts created for all testers
- [ ] Integration endpoints configured
- [ ] Email notifications enabled

### Data Setup

- [ ] 100+ product SKUs loaded
- [ ] 50+ customer records
- [ ] 20+ vendor records
- [ ] Sample orders (50 open, 100 historical)
- [ ] Inventory balances populated
- [ ] Work orders created

### Training Complete

- [ ] All UAT testers trained
- [ ] Test scenarios distributed
- [ ] Defect reporting process explained
- [ ] Communication channels established

---

## Test Scenarios by Module

### Module 1: Warehouse Management

#### Scenario WH-001: Goods Receipt with Quality Check
**Priority**: Critical  
**Estimated Time**: 30 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Login as Warehouse Manager | Dashboard loads | ☐ P ☐ F | |
| 2 | Navigate to Warehouse → Receiving | Receiving screen displays | ☐ P ☐ F | |
| 3 | Click "+ New Receipt" | Receipt form opens | ☐ P ☐ F | |
| 4 | Select PO "PO-UAT-001" | PO details populate | ☐ P ☐ F | |
| 5 | Enter received qty: 95 (ordered: 100) | System accepts variance | ☐ P ☐ F | |
| 6 | Flag 3 units as damaged | Damage reason prompt appears | ☐ P ☐ F | |
| 7 | Submit for QC | Receipt moves to QC queue | ☐ P ☐ F | |
| 8 | Navigate to QC queue | Receipt appears in queue | ☐ P ☐ F | |
| 9 | Complete QC (pass 92 units) | Status updates to "QC Complete" | ☐ P ☐ F | |
| 10 | Assign putaway location | Putaway task created | ☐ P ☐ F | |
| 11 | Complete putaway | Inventory updated correctly | ☐ P ☐ F | |
| 12 | Verify inventory balance | Shows +92 units at location | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

#### Scenario WH-002: Pick, Pack, and Ship
**Priority**: Critical  
**Estimated Time**: 45 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Login as Warehouse Operator | Dashboard loads | ☐ P ☐ F | |
| 2 | Navigate to Warehouse → Picking | Picking screen displays | ☐ P ☐ F | |
| 3 | Select SO "SO-UAT-001" | Order details shown | ☐ P ☐ F | |
| 4 | Generate pick list | Pick list created with route | ☐ P ☐ F | |
| 5 | Verify pick route is optimized | Items sorted by location | ☐ P ☐ F | |
| 6 | Pick first item (scan barcode) | Item confirmed, qty updated | ☐ P ☐ F | |
| 7 | Pick remaining items | All items confirmed | ☐ P ☐ F | |
| 8 | Short pick 1 item (insufficient qty) | System prompts for action | ☐ P ☐ F | |
| 9 | Complete pick with shortage | Pick list shows partial | ☐ P ☐ F | |
| 10 | Navigate to packing | Packing screen displays | ☐ P ☐ F | |
| 11 | Pack items into carton | Carton details captured | ☐ P ☐ F | |
| 12 | Weigh package | Weight recorded | ☐ P ☐ F | |
| 13 | Select carrier (UPS Ground) | Rates displayed | ☐ P ☐ F | |
| 14 | Generate shipping label | Label prints correctly | ☐ P ☐ F | |
| 15 | Confirm shipment | Tracking # assigned | ☐ P ☐ F | |
| 16 | Verify inventory decremented | Balance reduced correctly | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

#### Scenario WH-003: Cycle Count with Variance
**Priority**: High  
**Estimated Time**: 20 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Login as Inventory Manager | Dashboard loads | ☐ P ☐ F | |
| 2 | Navigate to Inventory → Cycle Count | Count screen displays | ☐ P ☐ F | |
| 3 | Create new count for location A-01-01 | Count form opens | ☐ P ☐ F | |
| 4 | System shows expected qty: 100 | Qty displayed | ☐ P ☐ F | |
| 5 | Enter counted qty: 97 | Variance calculated (-3) | ☐ P ☐ F | |
| 6 | Select variance reason | Reason options shown | ☐ P ☐ F | |
| 7 | Submit count | Count recorded | ☐ P ☐ F | |
| 8 | Navigate to approval queue | Count pending approval | ☐ P ☐ F | |
| 9 | Approve variance adjustment | Inventory updated to 97 | ☐ P ☐ F | |
| 10 | Verify audit trail | Adjustment logged | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

### Module 2: Sales & Distribution

#### Scenario SD-001: Complete Order-to-Cash Cycle
**Priority**: Critical  
**Estimated Time**: 60 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Login as Sales Representative | Dashboard loads | ☐ P ☐ F | |
| 2 | Navigate to Sales → Customers | Customer list displays | ☐ P ☐ F | |
| 3 | Search for "UAT Customer Inc" | Customer found | ☐ P ☐ F | |
| 4 | Create new sales order | Order form opens | ☐ P ☐ F | |
| 5 | Add Product A (qty: 50) | Line item added | ☐ P ☐ F | |
| 6 | Add Product B (qty: 25) | Line item added | ☐ P ☐ F | |
| 7 | Verify ATP check | Availability confirmed | ☐ P ☐ F | |
| 8 | Apply 10% discount | Total recalculates | ☐ P ☐ F | |
| 9 | Set delivery date (5 days) | Date accepted | ☐ P ☐ F | |
| 10 | Submit order | Order created in "Confirmed" status | ☐ P ☐ F | |
| 11 | Navigate to Warehouse | Order visible for picking | ☐ P ☐ F | |
| 12 | Complete pick and ship | Shipment created | ☐ P ☐ F | |
| 13 | Navigate to Finance → AR | Order ready for invoice | ☐ P ☐ F | |
| 14 | Generate invoice | Invoice created | ☐ P ☐ F | |
| 15 | Verify invoice totals | Amounts match order | ☐ P ☐ F | |
| 16 | Record customer payment | Payment applied | ☐ P ☐ F | |
| 17 | Verify order complete | Status = "Closed" | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

#### Scenario SD-002: Sales Order with Backorder
**Priority**: High  
**Estimated Time**: 30 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Create order for Product C (qty: 200) | Order form opens | ☐ P ☐ F | |
| 2 | ATP shows only 150 available | Warning displayed | ☐ P ☐ F | |
| 3 | Proceed with partial fulfillment | Order split into 2 | ☐ P ☐ F | |
| 4 | Ship available 150 units | First shipment created | ☐ P ☐ F | |
| 5 | Verify backorder created | Backorder for 50 units | ☐ P ☐ F | |
| 6 | Receive new inventory | Stock replenished | ☐ P ☐ F | |
| 7 | Backorder auto-released | Backorder moves to picking | ☐ P ☐ F | |
| 8 | Complete backorder fulfillment | Shipment created | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

### Module 3: Procurement

#### Scenario PR-001: Purchase Requisition to PO
**Priority**: Critical  
**Estimated Time**: 40 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Login as Buyer | Dashboard loads | ☐ P ☐ F | |
| 2 | Navigate to Procurement → Requisitions | PR list displays | ☐ P ☐ F | |
| 3 | Create new requisition | PR form opens | ☐ P ☐ F | |
| 4 | Add Raw Material X (qty: 1000) | Line item added | ☐ P ☐ F | |
| 5 | Add Raw Material Y (qty: 500) | Line item added | ☐ P ☐ F | |
| 6 | Set need-by date | Date accepted | ☐ P ☐ F | |
| 7 | Submit for approval | PR in approval queue | ☐ P ☐ F | |
| 8 | Login as Procurement Manager | Manager dashboard | ☐ P ☐ F | |
| 9 | Approve requisition | PR approved | ☐ P ☐ F | |
| 10 | Convert PR to PO | PO created | ☐ P ☐ F | |
| 11 | Select vendor | Vendor pricing applied | ☐ P ☐ F | |
| 12 | Review PO totals | Amounts correct | ☐ P ☐ F | |
| 13 | Submit PO for approval | PO in approval queue | ☐ P ☐ F | |
| 14 | Approve PO | PO approved | ☐ P ☐ F | |
| 15 | Send PO to vendor | Email sent confirmation | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

### Module 4: Manufacturing

#### Scenario MF-001: Production Work Order Execution
**Priority**: Critical  
**Estimated Time**: 45 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Login as Production Planner | Dashboard loads | ☐ P ☐ F | |
| 2 | Navigate to Manufacturing → Work Orders | WO list displays | ☐ P ☐ F | |
| 3 | Create new work order | WO form opens | ☐ P ☐ F | |
| 4 | Select product: Assembly A | BOM auto-populated | ☐ P ☐ F | |
| 5 | Set quantity: 100 | Components calculated | ☐ P ☐ F | |
| 6 | Set planned dates | Dates accepted | ☐ P ☐ F | |
| 7 | Release work order | Status = "Released" | ☐ P ☐ F | |
| 8 | Login as Shop Floor Operator | Operator dashboard | ☐ P ☐ F | |
| 9 | Start work order | Clock starts, status = "In Progress" | ☐ P ☐ F | |
| 10 | Issue materials | Components decremented | ☐ P ☐ F | |
| 11 | Report progress (qty: 50) | Progress updated | ☐ P ☐ F | |
| 12 | Report scrap (qty: 3) | Scrap recorded with reason | ☐ P ☐ F | |
| 13 | Complete remaining production | Progress = 97 | ☐ P ☐ F | |
| 14 | Confirm work order | Status = "Completed" | ☐ P ☐ F | |
| 15 | Verify finished goods receipt | Inventory +97 | ☐ P ☐ F | |
| 16 | Verify component consumption | Materials decremented | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

#### Scenario MF-002: Downtime Recording
**Priority**: High  
**Estimated Time**: 20 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Navigate to Shop Floor Dashboard | Dashboard displays | ☐ P ☐ F | |
| 2 | Select Work Center 01 | WC details shown | ☐ P ☐ F | |
| 3 | Report unplanned downtime | Downtime form opens | ☐ P ☐ F | |
| 4 | Select reason: Machine Breakdown | Reason recorded | ☐ P ☐ F | |
| 5 | Add notes | Notes saved | ☐ P ☐ F | |
| 6 | Wait 10 minutes (or simulate) | Timer running | ☐ P ☐ F | |
| 7 | End downtime | Duration calculated | ☐ P ☐ F | |
| 8 | Verify OEE impacted | Availability decreased | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

### Module 5: Field Service

#### Scenario FS-001: Service Work Order Complete Cycle
**Priority**: Critical  
**Estimated Time**: 40 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Login as Service Dispatcher | Dashboard loads | ☐ P ☐ F | |
| 2 | Navigate to Field Service → Work Orders | WO list displays | ☐ P ☐ F | |
| 3 | Create new service request | WO form opens | ☐ P ☐ F | |
| 4 | Select customer and site | Details populated | ☐ P ☐ F | |
| 5 | Enter problem description | Description saved | ☐ P ☐ F | |
| 6 | Set priority: High | Priority assigned | ☐ P ☐ F | |
| 7 | Request AI dispatch recommendation | AI suggestion displayed | ☐ P ☐ F | |
| 8 | Verify technician skills match | Skills listed | ☐ P ☐ F | |
| 9 | Accept AI recommendation | Technician assigned | ☐ P ☐ F | |
| 10 | Send notification to technician | Notification sent | ☐ P ☐ F | |
| 11 | Login as Field Technician | Tech dashboard | ☐ P ☐ F | |
| 12 | View assigned work order | WO details displayed | ☐ P ☐ F | |
| 13 | Start travel | Status = "En Route" | ☐ P ☐ F | |
| 14 | Arrive on site | Status = "On Site" | ☐ P ☐ F | |
| 15 | Start work | Clock running | ☐ P ☐ F | |
| 16 | Record parts used | Parts logged | ☐ P ☐ F | |
| 17 | Complete work order | Status = "Completed" | ☐ P ☐ F | |
| 18 | Capture customer signature | Signature recorded | ☐ P ☐ F | |
| 19 | Verify labor hours logged | Hours recorded | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

### Module 6: AI Features

#### Scenario AI-001: QA Auto-Approval
**Priority**: High  
**Estimated Time**: 20 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Navigate to QA → Inspections | Inspection queue | ☐ P ☐ F | |
| 2 | Create inspection for receipt | Inspection form opens | ☐ P ☐ F | |
| 3 | Enter measurements (all pass) | Measurements recorded | ☐ P ☐ F | |
| 4 | Submit for AI decision | AI processes | ☐ P ☐ F | |
| 5 | Verify AI recommendation | "APPROVE" with 95%+ confidence | ☐ P ☐ F | |
| 6 | Verify auto-approval applied | Status = "Approved" | ☐ P ☐ F | |
| 7 | Create inspection (1 fail) | Measurements recorded | ☐ P ☐ F | |
| 8 | Submit for AI decision | AI processes | ☐ P ☐ F | |
| 9 | Verify requires human review | Status = "Pending Review" | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

#### Scenario AI-002: Demand Forecast Review
**Priority**: Medium  
**Estimated Time**: 15 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Navigate to Planning → Demand | Forecast dashboard | ☐ P ☐ F | |
| 2 | Select Product A | Forecast displayed | ☐ P ☐ F | |
| 3 | View 13-week forecast | Chart shows projection | ☐ P ☐ F | |
| 4 | Verify confidence intervals | Bands displayed | ☐ P ☐ F | |
| 5 | Adjust forecast manually | Value updated | ☐ P ☐ F | |
| 6 | Save adjustments | Changes saved | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

### Module 7: Reporting

#### Scenario RP-001: Generate and Export Reports
**Priority**: High  
**Estimated Time**: 20 minutes  
**Tester**: _______________

| Step | Action | Expected Result | Pass/Fail | Notes |
|------|--------|-----------------|-----------|-------|
| 1 | Navigate to Reports | Report categories shown | ☐ P ☐ F | |
| 2 | Select Inventory Valuation | Report parameters | ☐ P ☐ F | |
| 3 | Set date range | Parameters applied | ☐ P ☐ F | |
| 4 | Generate report | Report displays | ☐ P ☐ F | |
| 5 | Verify totals match inventory | Values correct | ☐ P ☐ F | |
| 6 | Export to Excel | File downloads | ☐ P ☐ F | |
| 7 | Export to PDF | File downloads | ☐ P ☐ F | |
| 8 | Schedule report | Schedule created | ☐ P ☐ F | |

**Tester Sign-Off**: _______________ Date: _______________

---

## Sign-Off Template

### UAT Completion Sign-Off

| Module | Scenarios Passed | Scenarios Failed | % Complete | Lead Sign-Off |
|--------|-----------------|------------------|------------|---------------|
| Warehouse | ___/3 | ___ | ___% | ___________ |
| Sales | ___/2 | ___ | ___% | ___________ |
| Procurement | ___/1 | ___ | ___% | ___________ |
| Manufacturing | ___/2 | ___ | ___% | ___________ |
| Field Service | ___/1 | ___ | ___% | ___________ |
| AI Features | ___/2 | ___ | ___% | ___________ |
| Reporting | ___/1 | ___ | ___% | ___________ |
| **TOTAL** | ___/12 | ___ | ___% | |

### Final Sign-Off

**UAT Lead Certification**

I certify that User Acceptance Testing has been completed according to the agreed test plan. All Critical and High priority scenarios have passed. The system meets business requirements and is ready for production deployment.

| Role | Name | Signature | Date |
|------|------|-----------|------|
| UAT Lead | | | |
| Business Owner | | | |
| IT Representative | | | |
| Customer PM | | | |

---

## Defect Reporting

### Defect Severity Levels

| Severity | Definition | Example |
|----------|------------|---------|
| Critical | System unusable, no workaround | Cannot login, data loss |
| High | Major function broken, workaround exists | Cannot ship orders (manual workaround) |
| Medium | Function impaired, easy workaround | Report export slow |
| Low | Minor issue, cosmetic | Typo in label |

### Defect Report Template

**Defect ID**: DEF-UAT-___  
**Reported By**: _______________  
**Date**: _______________  
**Severity**: ☐ Critical ☐ High ☐ Medium ☐ Low

**Summary**: _______________________________________

**Scenario**: _______________

**Steps to Reproduce**:
1. 
2. 
3. 

**Expected Result**: _______________

**Actual Result**: _______________

**Screenshots Attached**: ☐ Yes ☐ No

**Environment**: ☐ UAT ☐ Training

---

*Document Control: UAT-DOC-001 v1.0*
