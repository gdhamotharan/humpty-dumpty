# Manual Test Script - Sprint 1 Warehouse Workflows

## Version: 1.0.0
## Date: December 2024
## Module: Mobile Scanner - Warehouse Workflows

---

## Pre-Test Setup

### Required Equipment
- [ ] Android device (API 24+) or iOS device (iOS 12+)
- [ ] Zebra TC52/TC21 scanner (if available) OR device camera
- [ ] Sample barcodes (printed or on screen)
- [ ] Network connectivity (for online tests)
- [ ] Access to test environment backend

### Sample Barcodes for Testing
| Barcode | Type | Description |
|---------|------|-------------|
| 1234567890123 | EAN-13 | Organic Flour 25kg |
| 2345678901234 | EAN-13 | Brown Sugar 10kg |
| 3456789012345 | EAN-13 | Fresh Apples 1kg |
| ABC-001-2024 | CODE-128 | Test Location A-01-02 |
| PO-2024-001 | CODE-128 | Test Purchase Order |

### Test Environment
- **Backend URL**: https://api-dev.daybooks.com (or localhost:3000)
- **Test Tenant**: DaybooksTest
- **Test User**: warehouse_operator@test.com / TestPassword123!
- **Warehouse**: MAIN-WH

---

## Test Case 1: User Authentication

### TC-1.1: Successful Login
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Launch app | Login screen displayed | |
| 2 | Enter username: warehouse_operator@test.com | Username field populated | |
| 3 | Enter password: TestPassword123! | Password field masked | |
| 4 | Tap "Login" button | Loading indicator shown | |
| 5 | Wait for response | Dashboard displayed with user name | |
| 6 | Verify offline data synced | Sync icon shows green checkmark | |

### TC-1.2: Invalid Credentials
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Enter invalid username/password | Fields populated | |
| 2 | Tap "Login" button | Error message: "Invalid credentials" | |
| 3 | Verify app doesn't crash | Login screen remains | |
| 4 | Verify no data leak | No sensitive info in error | |

### TC-1.3: Session Persistence
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Login successfully | Dashboard displayed | |
| 2 | Close app completely | App closed | |
| 3 | Reopen app | Dashboard displayed (no login) | |
| 4 | Verify session valid | User data loaded | |

---

## Test Case 2: Receiving Workflow

### TC-2.1: Complete PO Receipt
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Tap "Receiving" tile | Receiving screen displayed | |
| 2 | Enter PO: "PO-2024-001" | PO number entered | |
| 3 | Tap "Lookup PO" | PO details loaded with line items | |
| 4 | Verify supplier: "Acme Foods Inc." | Supplier name displayed | |
| 5 | Tap first line item | Item detail expanded | |
| 6 | Tap "Scan" button | Camera/scanner activated | |
| 7 | Scan barcode: 1234567890123 | Item matched, success sound | |
| 8 | Enter quantity: 100 | Quantity field updated | |
| 9 | Tap "Confirm" | Item marked as received (green check) | |
| 10 | Repeat for remaining items | All items received | |
| 11 | Tap "Complete Receipt" | Confirmation dialog shown | |
| 12 | Tap "Confirm" | PO marked complete, return to list | |

### TC-2.2: Partial Receipt
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Load PO with 100 units expected | PO loaded | |
| 2 | Receive only 75 units | Partial quantity entered | |
| 3 | Tap "Save Partial" | Warning about partial receipt | |
| 4 | Confirm partial | PO status shows "Partial" | |
| 5 | Verify remaining can be received later | Open quantity shows 25 | |

### TC-2.3: Over Receipt (>100%)
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Load PO expecting 100 units | PO loaded | |
| 2 | Enter quantity: 120 | Over-receipt warning displayed | |
| 3 | Verify tolerance setting | System shows 10% tolerance | |
| 4 | Attempt to confirm | Blocked without approval | |
| 5 | Enter supervisor override | Receipt allowed with audit log | |

### TC-2.4: Wrong Item Scan
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Load PO expecting item A | PO loaded | |
| 2 | Scan barcode for item B | Error: "Wrong item scanned" | |
| 3 | Verify red indicator | Red flash/error sound | |
| 4 | Verify no quantity added | Quantity remains 0 | |
| 5 | Scan correct barcode | Success indicator | |

### TC-2.5: Quality Inspection During Receipt
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Receive item requiring QC | QC flag shown | |
| 2 | Tap "Quality Check" | Inspection form opens | |
| 3 | Complete inspection checklist | All items checked | |
| 4 | Mark as Pass/Fail | QC result recorded | |
| 5 | Verify lot/batch tracked | Lot number linked to receipt | |

---

## Test Case 3: Picking Workflow

### TC-3.1: Complete Pick List
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Tap "Picking" tile | Pick list screen displayed | |
| 2 | Verify assigned pick lists shown | User's pick lists visible | |
| 3 | Tap first pick list | Pick details displayed | |
| 4 | Tap "Start Picking" | First item guidance shown | |
| 5 | Navigate to location A-01-02 | Location displayed prominently | |
| 6 | Scan location barcode | Location verified, success | |
| 7 | Scan item barcode | Item matched | |
| 8 | Confirm quantity: 10 | Quantity confirmed | |
| 9 | Tap "Next Item" | Next pick displayed | |
| 10 | Complete all picks | Pick list 100% complete | |
| 11 | Tap "Complete Pick" | Completion confirmation | |
| 12 | Confirm | Pick list closed | |

### TC-3.2: Short Pick
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Start pick requiring 10 units | Pick started | |
| 2 | Find only 7 units at location | Shortage identified | |
| 3 | Tap "Short Pick" | Short pick form opens | |
| 4 | Enter available quantity: 7 | Quantity entered | |
| 5 | Select reason: "Stock not found" | Reason selected | |
| 6 | Tap "Confirm Short" | Short pick recorded | |
| 7 | Verify exception created | Exception visible in queue | |
| 8 | Verify remaining 3 units backordered | Backorder created | |

### TC-3.3: Carton Pick
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Start pick for full carton | Carton pick mode | |
| 2 | Scan carton barcode (SSCC) | Full carton identified | |
| 3 | Verify carton quantity: 24 | Quantity auto-populated | |
| 4 | Confirm pick | Full carton picked | |
| 5 | Verify SSCC recorded | Tracking updated | |

### TC-3.4: Zone Pick Optimization
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Load multi-zone pick list | Pick list loaded | |
| 2 | Verify route optimization | Picks sorted by zone | |
| 3 | Verify sequence (A->B->C zones) | Logical travel path | |
| 4 | Complete zone A picks | Zone A completed | |
| 5 | Prompted for next zone | Zone B guidance shown | |

---

## Test Case 4: Cycle Counting Workflow

### TC-4.1: Standard Count
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Tap "Cycle Counting" tile | Count sheet list displayed | |
| 2 | Select count sheet CC-2024-001 | Sheet details shown | |
| 3 | Verify ABC category: A | High-value items flagged | |
| 4 | Enter location: A-01-02 | Location entered | |
| 5 | Tap "Start Counting" | Counting mode active | |
| 6 | Scan first item barcode | Item identified | |
| 7 | Enter counted quantity: 50 | Quantity entered | |
| 8 | Verify system shows expected: 48 | System quantity visible | |
| 9 | Tap "Add" | Item added to count | |
| 10 | Complete all items at location | Location finished | |
| 11 | Tap "Finish Location" | Move to next location | |
| 12 | Complete all locations | Count sheet complete | |
| 13 | Tap "Submit Count" | Submission confirmation | |
| 14 | Review variance summary | Variances highlighted | |
| 15 | Confirm submission | Count submitted to backend | |

### TC-4.2: Blind Count Mode
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Select blind count sheet | Sheet loaded | |
| 2 | Verify "Blind Count" indicator | Blind mode active | |
| 3 | Start counting at location | Counting active | |
| 4 | Scan item | Item identified by SKU only | |
| 5 | Verify system quantity HIDDEN | No expected qty shown | |
| 6 | Enter counted quantity | Quantity entered | |
| 7 | Submit count | Variances calculated post-submit | |
| 8 | View variance report | Variances now visible | |

### TC-4.3: Variance Threshold Alerts
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Count item with large variance | e.g., expected 100, counted 50 | |
| 2 | Variance exceeds 10% threshold | Warning displayed immediately | |
| 3 | Verify re-count prompt | "Please re-count" option | |
| 4 | Confirm variance | Supervisor approval required | |
| 5 | Enter supervisor credentials | Approval captured | |
| 6 | Verify audit trail | Approval logged | |

### TC-4.4: Zero Count Recording
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Location shows expected inventory | Expected qty > 0 | |
| 2 | Location is actually empty | Physical count = 0 | |
| 3 | Enter quantity: 0 | Zero entered | |
| 4 | Tap "Record Zero" | Zero count confirmation | |
| 5 | Provide reason: "Location empty" | Reason captured | |
| 6 | Submit | Zero count recorded | |

---

## Test Case 5: Offline Mode

### TC-5.1: Offline Transaction Queue
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Enable airplane mode on device | Network disconnected | |
| 2 | Verify offline indicator | Cloud-off icon shown | |
| 3 | Perform receiving transaction | Transaction saved locally | |
| 4 | Verify local storage confirmation | "Saved for sync" message | |
| 5 | Perform 10 more transactions | All saved locally | |
| 6 | Check sync queue | 11 pending items shown | |

### TC-5.2: Auto-Sync on Reconnect
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Disable airplane mode | Network restored | |
| 2 | Wait for auto-sync (10 seconds) | Sync indicator spinning | |
| 3 | Verify sync progress | Progress bar shown | |
| 4 | Verify all transactions synced | Queue empty | |
| 5 | Verify backend received data | API confirms transactions | |

### TC-5.3: Sync Conflict Resolution
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Go offline | Offline mode | |
| 2 | Receive item A with qty 50 | Saved locally | |
| 3 | Another user receives same item online | Conflict created | |
| 4 | Go online and sync | Conflict detected | |
| 5 | Review conflict resolution | Options presented | |
| 6 | Select resolution | Conflict resolved | |

### TC-5.4: High-Volume Offline Storage (100+ Items)
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Go offline | Offline mode | |
| 2 | Perform 100 scan transactions | All saved | |
| 3 | Verify app performance | No lag or crash | |
| 4 | Check storage usage | < 50MB used | |
| 5 | Go online and sync | All 100 synced successfully | |

---

## Test Case 6: Performance Benchmarks

### TC-6.1: Scan Latency
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Navigate to any scan screen | Screen ready | |
| 2 | Start stopwatch | Timer running | |
| 3 | Scan barcode | Scan initiated | |
| 4 | Stop when result displayed | Time captured | |
| 5 | Record latency | Target: < 500ms | |
| 6 | Repeat 10 times | Average all readings | |

**Performance Target: Average scan latency < 500ms**

| Scan # | Latency (ms) | Pass/Fail |
|--------|--------------|-----------|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | | |
| **Average** | | |

### TC-6.2: App Startup Time
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Force close app | App terminated | |
| 2 | Start stopwatch | Timer running | |
| 3 | Launch app | App starting | |
| 4 | Stop when dashboard visible | Time captured | |
| 5 | Record startup time | Target: < 3 seconds | |

**Performance Target: Cold start < 3 seconds**

### TC-6.3: Memory Usage
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Open device developer options | Settings open | |
| 2 | Launch app and login | App running | |
| 3 | Perform 50 scans | Transactions completed | |
| 4 | Check memory usage | Target: < 200MB | |
| 5 | Perform 50 more scans | 100 total | |
| 6 | Check for memory leaks | Memory stable | |

### TC-6.4: Battery Consumption
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Note battery level | Starting: ____% | |
| 2 | Use app continuously for 1 hour | Normal warehouse operations | |
| 3 | Note battery level | Ending: ____% | |
| 4 | Calculate drain | Target: < 10% per hour | |

---

## Test Case 7: Error Handling

### TC-7.1: Network Timeout
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Slow network to 2G speed | Network throttled | |
| 2 | Perform API call | Request initiated | |
| 3 | Wait for timeout (30s) | Timeout message shown | |
| 4 | Verify retry option | "Retry" button visible | |
| 5 | Tap retry | Request retried | |
| 6 | Verify exponential backoff | 2s, 4s, 8s delays | |

### TC-7.2: Server Error (500)
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Trigger server error (test endpoint) | 500 response | |
| 2 | Verify error message | "Server error" shown | |
| 3 | Verify no crash | App remains stable | |
| 4 | Verify transaction preserved | Data not lost | |

### TC-7.3: Invalid Barcode Format
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Scan random/invalid barcode | Scan completed | |
| 2 | Verify error handling | "Unknown barcode" message | |
| 3 | Verify no crash | App stable | |
| 4 | Allow retry | User can scan again | |

### TC-7.4: Session Expiry
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Login and use app | Session active | |
| 2 | Wait for session expiry (or trigger) | Session invalid | |
| 3 | Perform action | Auth error detected | |
| 4 | Verify redirect to login | Login screen shown | |
| 5 | Verify pending data preserved | Sync queue intact | |

---

## Test Case 8: Accessibility

### TC-8.1: Screen Reader Support
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Enable TalkBack/VoiceOver | Screen reader active | |
| 2 | Navigate through app | All elements readable | |
| 3 | Perform scan | Audio feedback provided | |
| 4 | Complete transaction | Success announced | |

### TC-8.2: Large Text Mode
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Set device to large text | Text scaled up | |
| 2 | Launch app | App renders correctly | |
| 3 | Verify no text truncation | All text visible | |
| 4 | Verify buttons still accessible | Buttons usable | |

### TC-8.3: High Contrast Mode
| Step | Action | Expected Result | Pass/Fail |
|------|--------|-----------------|-----------|
| 1 | Enable high contrast | Display adjusted | |
| 2 | Verify color contrast | Sufficient contrast | |
| 3 | Verify icons visible | Icons clear | |

---

## Test Execution Summary

### Sprint 1 Test Results

| Test Category | Total Tests | Passed | Failed | Blocked |
|--------------|-------------|--------|--------|---------|
| Authentication | 3 | | | |
| Receiving | 5 | | | |
| Picking | 4 | | | |
| Cycle Counting | 4 | | | |
| Offline Mode | 4 | | | |
| Performance | 4 | | | |
| Error Handling | 4 | | | |
| Accessibility | 3 | | | |
| **TOTAL** | **31** | | | |

### Performance Metrics Summary

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Scan Latency | < 500ms | ms | |
| App Startup | < 3s | s | |
| Memory Usage | < 200MB | MB | |
| Offline Capacity | 100+ items | items | |
| Sync Time | < 30s | s | |
| Battery Drain | < 10%/hr | %/hr | |

### Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| QA Tester | | | |
| QA Lead | | | |
| Dev Lead | | | |
| Product Owner | | | |

---

## Appendix A: Bug Report Template

### Bug ID: BUG-SPRINT1-XXX

**Title**: [Brief description]

**Severity**: Critical / High / Medium / Low

**Steps to Reproduce**:
1. 
2. 
3. 

**Expected Result**: 

**Actual Result**: 

**Screenshots/Logs**: 

**Device Info**:
- Model: 
- OS Version: 
- App Version: 

**Assigned To**: 

---

## Appendix B: Test Environment Reset

Before each test session:
1. Clear app cache and data
2. Reset test database to known state
3. Verify backend services running
4. Confirm test user credentials valid
5. Check network connectivity stable

---

*Document Version: 1.0.0*
*Last Updated: December 2024*
*Author: QA Team*
