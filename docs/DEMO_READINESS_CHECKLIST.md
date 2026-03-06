# Demo Readiness Checklist
## Sprint 1 Week 2: Mobile Scanning Foundation
### Customer Pilot Demo - Week 3

**Target Audience:** Food & Beverage Pilot Customer
- 10 warehouse workers
- 1 operations manager
- 1 IT director

**Success Criteria:**
- ✅ Zero crashes during demo
- ✅ All scans detected in < 500ms
- ✅ Sync completes in < 30 seconds
- 🎯 Customer says "wow" at least once

---

## Demo Script (20 minutes)

### Segment 1: Receiving Workflow (5 minutes)
**Scenario:** Supplier delivery of flour, sugar, and cooking oil

| Step | Action | Expected Result | "Wow" Factor |
|------|--------|-----------------|--------------|
| 1 | Open app, login | Dashboard shows with today's deliveries | Clean, modern UI |
| 2 | Tap "Receiving" | List of open POs appears | Quick load time |
| 3 | Select PO-2024-001234 | PO details with line items | Color-coded status |
| 4 | Tap "Start Receiving" | Camera scanner activates | Smooth camera activation |
| 5 | Scan flour bag barcode | ✨ Item details auto-populate | **GS1-128 parsing!** |
| 6 | Enter quantity "50" | Keyboard appears | Large touch-friendly input |
| 7 | Scan location barcode | Location A-01-02-03 confirmed | Location validation |
| 8 | Tap "Confirm" | Item added to receipt | Haptic feedback |
| 9 | Tap "Complete" | GRN-2024-001234 created | **Real-time SAP update** |

**Demo Notes:**
- Have pre-printed barcodes ready (GS1-128 with lot + expiry)
- Pre-configure test PO in system
- Ensure Wi-Fi is strong for this segment

### Segment 2: Picking Workflow (5 minutes)
**Scenario:** Grocery store order with 5 items

| Step | Action | Expected Result | "Wow" Factor |
|------|--------|-----------------|--------------|
| 1 | Tap "Picking" | Pick lists sorted by priority | Priority badges (red = urgent) |
| 2 | Select high-priority pick | Pick details appear | Due time countdown |
| 3 | Tap "Start Picking" | First location shown | **Route optimization** |
| 4 | Walk to location A-01-02-03 | Large location display | Easy to read |
| 5 | Scan product barcode | ✨ Product matches, qty shown | Barcode validation |
| 6 | Enter "10" and confirm | Item marked complete | Satisfying checkmark |
| 7 | See "Next: A-02-01-01" | Direction guidance | **Smart routing** |
| 8 | Demonstrate short pick | Enter 7 of 10 | Short pick reason picker |
| 9 | Complete pick list | Summary with stats | **Pick performance metrics** |

**Demo Notes:**
- Set up pick list with items in logical warehouse path
- Have one item with low stock to demo short pick
- Show the route optimization by comparing optimized vs non-optimized

### Segment 3: Cycle Count Workflow (3 minutes)
**Scenario:** Daily cycle count of A-class items

| Step | Action | Expected Result | "Wow" Factor |
|------|--------|-----------------|--------------|
| 1 | Tap "Cycle Count" | Assigned counts shown | ABC classification badges |
| 2 | Select blind count | Count details (qty hidden) | Blind count mode |
| 3 | Go to first location | Location code large | Easy navigation |
| 4 | Enter count "95" | Submit count | No system qty shown |
| 5 | See variance "-5 (5%)" | Variance warning | **Automatic variance calc** |
| 6 | "Recount" option | Recount prompt | Variance threshold alert |
| 7 | Enter "95" again | Confirm variance | Recount workflow |
| 8 | Select reason | Shrinkage selected | Reason tracking |
| 9 | Complete count | Summary + adjustments | **Pending approval workflow** |

**Demo Notes:**
- Explain A/B/C classification and variance thresholds
- Show how blind count prevents bias
- Mention audit trail capabilities

### Segment 4: Offline Mode (2 minutes)
**Scenario:** Wi-Fi drops during receiving

| Step | Action | Expected Result | "Wow" Factor |
|------|--------|-----------------|--------------|
| 1 | Turn off Wi-Fi | Offline indicator appears | Graceful offline detection |
| 2 | Continue receiving | App works normally | **Full offline capability** |
| 3 | Complete items | Items stored locally | Local storage indicator |
| 4 | Turn on Wi-Fi | Sync icon animates | Auto-sync detection |
| 5 | See "Synced" message | All items uploaded | **No data loss** |
| 6 | Show sync queue | Pending/synced history | Transparency |

**Demo Notes:**
- Practice the Wi-Fi toggle beforehand
- Have 2-3 items ready to receive while offline
- Emphasize zero data loss

### Segment 5: Analytics Dashboard (5 minutes)
**Scenario:** Operations manager daily review

| Step | Action | Expected Result | "Wow" Factor |
|------|--------|-----------------|--------------|
| 1 | Open web dashboard | Modern dashboard loads | Professional design |
| 2 | Show real-time updates | See transactions live | **Real-time sync** |
| 3 | Receiving metrics | PODs received, avg time | Operational insights |
| 4 | Picking metrics | Pick rate, accuracy % | **Performance tracking** |
| 5 | Cycle count metrics | Variance trends | Trend analysis |
| 6 | Worker performance | Individual stats | Gamification potential |
| 7 | Export report | PDF/Excel export | Easy reporting |

**Demo Notes:**
- Pre-populate with realistic data from demo transactions
- Show how metrics update in real-time during demo
- Highlight SAP integration points

---

## Pre-Demo Setup Checklist

### Hardware
- [ ] Mobile device (Android) charged to 100%
- [ ] Backup mobile device ready
- [ ] Laptop with dashboard (Chrome)
- [ ] Portable Wi-Fi hotspot (backup)
- [ ] Printed barcode cards (10 product, 5 location)
- [ ] Demo warehouse aisle setup

### Software
- [ ] App installed and logged in
- [ ] Test user account verified
- [ ] All test data seeded
- [ ] API health check passed
- [ ] WebSocket connection verified

### Data Setup
- [ ] 3 open Purchase Orders
- [ ] 5 assigned Pick Lists (1 high priority)
- [ ] 3 Cycle Count documents (1 blind)
- [ ] 50+ historical transactions for dashboard

### Environment
- [ ] Stable Wi-Fi connection (backup hotspot ready)
- [ ] Demo warehouse area marked
- [ ] Quiet area for presentation
- [ ] Screen sharing capability tested

---

## Demo Day Schedule

| Time | Activity | Owner |
|------|----------|-------|
| T-60 min | Arrive at customer site | Demo team |
| T-45 min | Connect to Wi-Fi, verify connectivity | Tech lead |
| T-30 min | Run full demo sequence solo | Demo lead |
| T-15 min | Final data refresh | Tech lead |
| T-5 min | Welcome attendees, intro | Account manager |
| T+0 | Begin demo | Demo lead |
| T+20 | Q&A session | Demo team |
| T+30 | Close and next steps | Account manager |

---

## Known Limitations (Be Prepared to Address)

| Limitation | Mitigation | Script |
|------------|------------|--------|
| Camera focus delay | Use high-quality barcodes | "Real hardware scanners are faster" |
| Large PO scrolling | Pre-filter list | "Filtering is available" |
| Offline sync time | Demo with few items | "Background sync optimized for production" |
| No thermal printer | Show print preview | "Zebra integration coming Q2" |

---

## Emergency Procedures

### App Crash
1. Force quit app
2. Re-open (offline data preserved)
3. Continue from where left off
4. "The app auto-saves, so no data lost"

### Network Failure
1. Continue in offline mode
2. Complete demo segment
3. Sync when connection restored
4. "This is actually a feature!"

### Data Issues
1. Switch to backup demo account
2. Use pre-seeded data set B
3. Continue with different PO/pick list

### Hardware Failure
1. Switch to backup device
2. Login takes 30 seconds
3. Resume demo

---

## Post-Demo Follow-up

### Immediate (Same Day)
- [ ] Send thank you email
- [ ] Share demo recording (if permitted)
- [ ] Provide feature comparison document

### Within 48 Hours
- [ ] Send detailed proposal
- [ ] Include ROI calculation
- [ ] Schedule follow-up call

### Within 1 Week
- [ ] Pilot program details
- [ ] Implementation timeline
- [ ] Pricing options

---

## Metrics to Capture

During the demo, observe and note:
- [ ] Customer reactions to GS1 parsing
- [ ] Questions about specific features
- [ ] Concerns raised
- [ ] Requested features
- [ ] Decision maker engagement level
- [ ] Technical questions from IT
- [ ] Operational questions from warehouse team

---

## Demo Environment URLs

| Service | URL | Credentials |
|---------|-----|-------------|
| Mobile App | Download from internal store | demo@daybooks.com / Demo123! |
| Web Dashboard | https://demo.daybooks.com | Same as above |
| API Health | https://api.demo.daybooks.com/health | N/A |

---

## Success Metrics for Demo

| Metric | Target | Measured |
|--------|--------|----------|
| App crashes | 0 | ☐ |
| Sync failures | 0 | ☐ |
| Barcode scan success | 100% | ☐ |
| Average scan time | < 500ms | ☐ |
| Demo completion | 100% | ☐ |
| Customer "wow" moments | ≥ 3 | ☐ |
| Questions asked | ≥ 5 | ☐ |
| Follow-up scheduled | Yes | ☐ |

---

## Final Checklist (Day Before)

- [ ] All test data verified
- [ ] Demo script reviewed
- [ ] Backup plans confirmed
- [ ] Team roles assigned
- [ ] Presentation materials printed
- [ ] Customer contact confirmed
- [ ] Travel arrangements set
- [ ] Demo devices fully charged
- [ ] Barcode cards printed and verified
- [ ] Practice run completed successfully
