# Manual Testing Checklist - Week 4 Day 16

**Version**: 1.0  
**Date**: December 2025  
**Platform**: Daybooks Enterprise ERP Platform

---

## Instructions

- Execute each test case manually
- Mark status: ✅ PASS | ❌ FAIL | ⚠️ BLOCKED | ➖ N/A
- Document any defects in the Comments column
- Defects should be logged in issue tracker with severity
- All FAIL items must be resolved before go-live

---

## 1. Warehouse Management

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| WM-001 | Create goods receipt from PO | 1. Go to Receiving > New Receipt<br>2. Select PO<br>3. Enter quantities<br>4. Submit | GR created, inventory updated | ☐ | |
| WM-002 | Scan barcode with mobile (online) | 1. Open mobile scanner<br>2. Scan item barcode<br>3. Verify item details | Item details displayed correctly | ☐ | |
| WM-003 | Scan barcode with mobile (offline) | 1. Disable WiFi<br>2. Scan item barcode<br>3. Queue transaction | Transaction queued locally | ☐ | |
| WM-004 | Sync offline data when online | 1. Enable WiFi<br>2. Wait for auto-sync<br>3. Verify data | All queued transactions synced | ☐ | |
| WM-005 | Create pick list from sales order | 1. Go to Picking > Generate<br>2. Select sales order<br>3. Create pick list | Pick list generated with locations | ☐ | |
| WM-006 | Pick items using mobile scanner | 1. Open pick list on mobile<br>2. Navigate to location<br>3. Scan items<br>4. Confirm | Items picked, inventory decremented | ☐ | |
| WM-007 | Create wave plan for 50+ orders | 1. Go to Wave Planning<br>2. Select 50 orders<br>3. Generate wave | Wave created with optimized routes | ☐ | |
| WM-008 | Schedule dock appointment | 1. Go to Dock Scheduling<br>2. Select dock/time<br>3. Assign carrier | Appointment confirmed | ☐ | |
| WM-009 | Perform cycle count | 1. Go to Cycle Count<br>2. Select locations<br>3. Count items<br>4. Submit | Variances recorded, adjustments made | ☐ | |
| WM-010 | Print shipping label (Zebra) | 1. Create shipment<br>2. Click Print Label<br>3. Select Zebra printer | Label prints with correct data | ☐ | |
| WM-011 | Print location label | 1. Go to Locations<br>2. Select location<br>3. Print label | Location label with barcode prints | ☐ | |
| WM-012 | Transfer inventory between locations | 1. Go to Transfers<br>2. Select source/dest<br>3. Enter quantity<br>4. Confirm | Inventory moved, audit trail created | ☐ | |

---

## 2. Procurement

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| PR-001 | Create purchase requisition | 1. Go to Procurement > Requisitions<br>2. Add items<br>3. Submit | PR created with status "Pending" | ☐ | |
| PR-002 | Convert requisition to PO | 1. Select approved PR<br>2. Click "Create PO"<br>3. Select vendor | PO created linked to PR | ☐ | |
| PR-003 | Approve PO (workflow) | 1. Login as approver<br>2. Review PO<br>3. Approve | PO status = "Approved" | ☐ | |
| PR-004 | Receive against PO | 1. Select PO<br>2. Enter received quantities<br>3. Submit | GR created, PO updated | ☐ | |
| PR-005 | Handle partial receipt | 1. Receive 50 of 100 ordered<br>2. Submit | PO shows 50% fulfilled | ☐ | |
| PR-006 | Handle over-receipt | 1. Try to receive > ordered<br>2. Submit | Warning shown, option to override | ☐ | |
| PR-007 | Return to vendor | 1. Select received item<br>2. Create RTV<br>3. Submit | RTV created, inventory adjusted | ☐ | |
| PR-008 | 3-way match (PO, GR, Invoice) | 1. Create AP invoice<br>2. System matches<br>3. Review results | Match status shown, variances flagged | ☐ | |

---

## 3. Sales & Distribution

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| SD-001 | Create sales order | 1. Go to Sales > New Order<br>2. Select customer<br>3. Add items<br>4. Submit | SO created with pricing | ☐ | |
| SD-002 | Check ATP (Available to Promise) | 1. Add item to order<br>2. View ATP | Available quantity displayed | ☐ | |
| SD-003 | Reserve inventory | 1. On sales order<br>2. Click Reserve<br>3. Confirm | Inventory reserved for order | ☐ | |
| SD-004 | Create pick list | 1. Select confirmed SO<br>2. Generate pick list | Pick list with locations created | ☐ | |
| SD-005 | Pack order | 1. Complete picking<br>2. Go to Packing<br>3. Assign packages | Packages created with weights | ☐ | |
| SD-006 | Create shipment | 1. Select packed order<br>2. Create shipment<br>3. Select carrier | Shipment created with tracking | ☐ | |
| SD-007 | AI carrier selection | 1. Click "AI Recommend"<br>2. Review options<br>3. Select carrier | Best carrier selected with savings shown | ☐ | |
| SD-008 | Print shipping label | 1. Select shipment<br>2. Print label | Label with carrier format prints | ☐ | |
| SD-009 | Track shipment | 1. View shipment<br>2. Click tracking link | External tracking page opens | ☐ | |
| SD-010 | Create customer invoice | 1. Select shipped order<br>2. Generate invoice | Invoice created with correct amounts | ☐ | |
| SD-011 | Record payment | 1. Select invoice<br>2. Record payment<br>3. Submit | Payment applied, invoice closed | ☐ | |

---

## 4. Manufacturing

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| MF-001 | Create work order | 1. Go to Manufacturing > Work Orders<br>2. Select product<br>3. Enter quantity<br>4. Submit | WO created with BOM | ☐ | |
| MF-002 | Run MRP calculation | 1. Select work order<br>2. Click "Run MRP"<br>3. Review results | Material requirements calculated | ☐ | |
| MF-003 | Check capacity | 1. View work center capacity<br>2. Compare to WO requirements | Capacity vs demand shown | ☐ | |
| MF-004 | Release work order | 1. Select planned WO<br>2. Click Release | WO status = "Released" | ☐ | |
| MF-005 | Start production operation | 1. Go to Shop Floor Terminal<br>2. Select WO<br>3. Click Start | Operation started, timer running | ☐ | |
| MF-006 | Report progress | 1. Enter quantity produced<br>2. Submit | Progress updated on dashboard | ☐ | |
| MF-007 | Complete operation | 1. Report final quantity<br>2. Click Complete | Operation completed | ☐ | |
| MF-008 | Report downtime | 1. Click "Report Downtime"<br>2. Select reason<br>3. Submit | Downtime recorded | ☐ | |
| MF-009 | Report quality issue | 1. Click "Quality Issue"<br>2. Enter details<br>3. Submit | QA issue created, workflow triggered | ☐ | |
| MF-010 | Complete work order | 1. Complete all operations<br>2. Click Complete WO | WO closed, inventory updated | ☐ | |

---

## 5. Field Service

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| FS-001 | Create work order | 1. Go to Field Service > Work Orders<br>2. Enter details<br>3. Submit | WO created | ☐ | |
| FS-002 | AI dispatch recommendation | 1. Click "AI Recommend"<br>2. Review options | Best technician suggested with reasons | ☐ | |
| FS-003 | Assign technician | 1. Select technician<br>2. Assign | Technician notified | ☐ | |
| FS-004 | Technician views WO on mobile | 1. Login to technician app<br>2. View assigned WO | WO details displayed | ☐ | |
| FS-005 | Start work order | 1. On mobile, click Start<br>2. Confirm arrival | WO status = "In Progress" | ☐ | |
| FS-006 | Report parts usage | 1. Add parts used<br>2. Submit | Parts deducted from van stock | ☐ | |
| FS-007 | Capture customer signature | 1. Request signature<br>2. Customer signs on device | Signature captured and stored | ☐ | |
| FS-008 | Complete work order | 1. Enter completion notes<br>2. Complete | WO closed, invoice generated | ☐ | |
| FS-009 | SLA breach prediction | 1. View WO with tight deadline<br>2. Check AI prediction | Risk level and recommendation shown | ☐ | |
| FS-010 | View technician schedule | 1. Go to Dispatch Board<br>2. View schedule | All assignments displayed | ☐ | |

---

## 6. Finance & Treasury

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| FN-001 | Create AP invoice | 1. Go to AP > Invoices<br>2. Enter details<br>3. Submit | Invoice created | ☐ | |
| FN-002 | 3-way match validation | 1. System auto-matches<br>2. Review results | Match status displayed | ☐ | |
| FN-003 | Approve invoice | 1. Review invoice<br>2. Approve | Invoice approved for payment | ☐ | |
| FN-004 | Schedule payment | 1. Select approved invoices<br>2. Schedule payment date | Payment batch created | ☐ | |
| FN-005 | Process ACH payment | 1. Submit payment batch<br>2. Download ACH file | NACHA file generated | ☐ | |
| FN-006 | Bank reconciliation | 1. Import bank statement<br>2. Run auto-match<br>3. Review | Transactions matched | ☐ | |
| FN-007 | Create AR invoice | 1. Go to AR > Invoices<br>2. Create from SO<br>3. Submit | Invoice sent to customer | ☐ | |
| FN-008 | Record customer payment | 1. Select invoice<br>2. Record payment | Payment applied | ☐ | |
| FN-009 | View aging reports | 1. Go to Reports > AR Aging<br>2. Generate | Report shows correct balances | ☐ | |
| FN-010 | Cash position dashboard | 1. Go to Treasury<br>2. View dashboard | Real-time cash displayed | ☐ | |
| FN-011 | 13-week cash forecast | 1. Go to Cash Forecast<br>2. View 13 weeks | Forecast with confidence bands | ☐ | |

---

## 7. AI Agents

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| AI-001 | QA auto-approval (≥95% confidence) | 1. Submit inspection with good data<br>2. Check decision | Auto-approved, confidence shown | ☐ | |
| AI-002 | QA flag for review (<95% confidence) | 1. Submit inspection with borderline data<br>2. Check decision | Flagged for manual review | ☐ | |
| AI-003 | Route optimization (30%+ savings) | 1. Submit multiple deliveries<br>2. Get optimized route | Route optimized, savings calculated | ☐ | |
| AI-004 | Carrier selection (best score) | 1. Request carrier recommendation<br>2. Review options | Best carrier with score displayed | ☐ | |
| AI-005 | Demand forecast (13 weeks) | 1. Select SKU<br>2. Generate forecast | 13-week forecast with confidence | ☐ | |
| AI-006 | Technician dispatch (best match) | 1. Request dispatch recommendation<br>2. Review | Best technician with reasoning | ☐ | |
| AI-007 | SLA breach prediction | 1. View at-risk work orders<br>2. Check predictions | Risk levels and actions shown | ☐ | |
| AI-008 | Bias detection (5 types) | 1. Go to Decision Noise<br>2. Run analysis | Bias types identified if present | ☐ | |
| AI-009 | Automation recommendations | 1. Review AI suggestions<br>2. Check feasibility | Actionable recommendations shown | ☐ | |
| AI-010 | Multi-agent workflow | 1. Trigger complex decision<br>2. Verify agent coordination | Multiple agents collaborate correctly | ☐ | |

---

## 8. Admin & Configuration

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| AD-001 | Create user | 1. Go to Admin > Users<br>2. Add user<br>3. Submit | User created, invite sent | ☐ | |
| AD-002 | Assign roles | 1. Select user<br>2. Assign role(s) | Roles applied | ☐ | |
| AD-003 | Configure warehouse | 1. Go to Settings > Warehouses<br>2. Add/edit warehouse | Warehouse saved | ☐ | |
| AD-004 | Configure work center | 1. Go to Settings > Work Centers<br>2. Add/edit | Work center saved | ☐ | |
| AD-005 | Configure printer | 1. Go to Settings > Printers<br>2. Add printer<br>3. Test print | Printer connected, test successful | ☐ | |
| AD-006 | Configure AI agent settings | 1. Go to AI Settings<br>2. Adjust thresholds<br>3. Save | Settings applied | ☐ | |
| AD-007 | View audit logs | 1. Go to Audit Logs<br>2. Filter by date/user | Logs displayed correctly | ☐ | |
| AD-008 | Export data | 1. Go to any list view<br>2. Click Export<br>3. Download | CSV/Excel file downloaded | ☐ | |
| AD-009 | Import data (CSV) | 1. Go to Import<br>2. Upload CSV<br>3. Map columns<br>4. Import | Data imported successfully | ☐ | |

---

## 9. Mobile Apps

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| MB-001 | Mobile scanner login | 1. Open app<br>2. Enter credentials<br>3. Login | User authenticated | ☐ | |
| MB-002 | Barcode scanning (camera) | 1. Tap scan<br>2. Point at barcode | Barcode decoded correctly | ☐ | |
| MB-003 | QR code scanning | 1. Tap scan<br>2. Point at QR code | QR data decoded | ☐ | |
| MB-004 | Offline mode (8 hours) | 1. Work offline for 8 hours<br>2. Verify data retention | All data retained | ☐ | |
| MB-005 | Background sync | 1. Minimize app<br>2. Enable WiFi<br>3. Verify sync | Sync completes in background | ☐ | |
| MB-006 | Technician mobile login | 1. Open tech app<br>2. Login | Dashboard displayed | ☐ | |
| MB-007 | GPS navigation | 1. Select work order<br>2. Tap Navigate | Maps app opens with route | ☐ | |
| MB-008 | Signature capture | 1. Request signature<br>2. Customer signs | Signature saved | ☐ | |
| MB-009 | Photo upload | 1. Take photo<br>2. Attach to WO<br>3. Upload | Photo uploaded successfully | ☐ | |

---

## 10. Performance

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| PF-001 | Dashboard loads in < 2 seconds | 1. Clear cache<br>2. Navigate to dashboard<br>3. Measure time | Load time < 2s | ☐ | |
| PF-002 | API responses < 500ms | 1. Use browser dev tools<br>2. Monitor API calls | Avg response < 500ms | ☐ | |
| PF-003 | 100 concurrent users | 1. Run load test<br>2. Monitor performance | No errors, acceptable response times | ☐ | |
| PF-004 | 10,000 transactions/day | 1. Simulate daily load<br>2. Monitor system | System remains stable | ☐ | |
| PF-005 | Mobile app responsive on 3G | 1. Throttle to 3G<br>2. Test key functions | App usable (may be slower) | ☐ | |
| PF-006 | Print job completes in < 2 seconds | 1. Print label<br>2. Measure time | Print completes < 2s | ☐ | |

---

## 11. Security

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| SC-001 | Login/logout | 1. Login<br>2. Verify session<br>3. Logout | Session managed correctly | ☐ | |
| SC-002 | Password reset | 1. Click "Forgot Password"<br>2. Enter email<br>3. Reset | Reset email sent, new password works | ☐ | |
| SC-003 | 2FA (if enabled) | 1. Enable 2FA<br>2. Login<br>3. Enter code | 2FA required and works | ☐ | |
| SC-004 | Role-based access control | 1. Login as restricted user<br>2. Try unauthorized action | Access denied | ☐ | |
| SC-005 | Tenant isolation | 1. Login as Tenant A user<br>2. Try to access Tenant B data | Data not accessible | ☐ | |
| SC-006 | SQL injection attempts | 1. Enter `'; DROP TABLE--` in search<br>2. Submit | Input sanitized, no error | ☐ | |
| SC-007 | XSS attempts | 1. Enter `<script>alert('XSS')</script>` in field<br>2. Submit | Script not executed | ☐ | |
| SC-008 | CSRF protection | 1. Try cross-site form submission<br>2. Verify rejection | Request rejected | ☐ | |
| SC-009 | API rate limiting | 1. Make 200 rapid API calls<br>2. Check response | Rate limited after threshold | ☐ | |

---

## 12. Edge Cases

| # | Test Case | Steps | Expected Result | Status | Comments |
|---|-----------|-------|-----------------|--------|----------|
| EC-001 | Duplicate barcode scan | 1. Scan same barcode twice rapidly<br>2. Check result | Handled gracefully (warning or ignore) | ☐ | |
| EC-002 | Invalid data entry | 1. Enter text in numeric field<br>2. Submit | Validation error shown | ☐ | |
| EC-003 | Network timeout | 1. Simulate slow network<br>2. Submit form | Timeout handled, retry offered | ☐ | |
| EC-004 | Database connection lost | 1. Simulate DB disconnect<br>2. Try operation | Error message, data not lost | ☐ | |
| EC-005 | Printer offline | 1. Turn off printer<br>2. Try to print | Error shown, retry when online | ☐ | |
| EC-006 | AI agent unavailable | 1. Stop AI service<br>2. Request recommendation | Fallback to manual, error shown | ☐ | |
| EC-007 | Concurrent updates (same record) | 1. Open same record in 2 browsers<br>2. Update both | Conflict detected, handled | ☐ | |
| EC-008 | Large file upload | 1. Upload 50MB file<br>2. Check result | File accepted or size limit enforced | ☐ | |
| EC-009 | Empty search results | 1. Search for non-existent item<br>2. View results | "No results" message shown | ☐ | |
| EC-010 | Maximum limits (999,999 quantity) | 1. Enter 999,999 quantity<br>2. Submit | Accepted or limit enforced | ☐ | |

---

## Test Summary

| Category | Total Tests | Pass | Fail | Blocked | N/A |
|----------|-------------|------|------|---------|-----|
| Warehouse Management | 12 | | | | |
| Procurement | 8 | | | | |
| Sales & Distribution | 11 | | | | |
| Manufacturing | 10 | | | | |
| Field Service | 10 | | | | |
| Finance & Treasury | 11 | | | | |
| AI Agents | 10 | | | | |
| Admin & Configuration | 9 | | | | |
| Mobile Apps | 9 | | | | |
| Performance | 6 | | | | |
| Security | 9 | | | | |
| Edge Cases | 10 | | | | |
| **TOTAL** | **105** | | | | |

---

## Sign-Off

**Tested By**: _________________________ **Date**: _____________

**QA Lead**: _________________________ **Date**: _____________

**Product Manager**: _________________________ **Date**: _____________

---

## Defect Log

| ID | Test Case | Severity | Description | Assigned To | Status |
|----|-----------|----------|-------------|-------------|--------|
| | | | | | |
| | | | | | |
| | | | | | |

**Severity Levels**: 🔴 Critical | 🟠 High | 🟡 Medium | 🟢 Low
