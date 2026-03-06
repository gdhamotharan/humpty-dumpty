# User Acceptance Testing (UAT) Checklist

## Pre-UAT Requirements

- [ ] All unit tests passing (>90% coverage)
- [ ] Integration tests passing
- [ ] Security scan clean
- [ ] Performance benchmarks within targets
- [ ] Staging environment deployed and stable

---

## UAT Test Scenarios

### 1. User Authentication & Authorization

#### 1.1 Login Flow
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 1.1.1 | Valid login | Enter valid email/password, click Sign In | Redirect to dashboard, JWT token issued | ☐ |
| 1.1.2 | Invalid password | Enter valid email, wrong password | "Invalid credentials" error, no token | ☐ |
| 1.1.3 | MFA flow | Login with MFA enabled account | Prompt for MFA code, verify, then dashboard | ☐ |
| 1.1.4 | Locked account | Attempt 5 failed logins | Account locked message, email notification | ☐ |
| 1.1.5 | Password reset | Click "Forgot Password", enter email | Reset email sent, link works, password updated | ☐ |

#### 1.2 Role-Based Access
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 1.2.1 | Admin access | Login as admin | Full menu access, all CRUD operations | ☐ |
| 1.2.2 | Standard user | Login as standard user | Limited menu, no admin settings | ☐ |
| 1.2.3 | Read-only user | Login as read-only | View-only access, no create/edit/delete | ☐ |
| 1.2.4 | API key auth | Use API key for request | Request authorized, rate limits apply | ☐ |

---

### 2. Inventory Management

#### 2.1 Product Catalog
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 2.1.1 | Create product | Fill form, save | Product created, audit log entry | ☐ |
| 2.1.2 | Edit product | Change name/price, save | Product updated, version incremented | ☐ |
| 2.1.3 | Search products | Enter search term | Relevant results, fuzzy matching works | ☐ |
| 2.1.4 | Filter products | Apply category/status filters | Filtered list displays correctly | ☐ |
| 2.1.5 | Delete product | Click delete, confirm | Soft delete, not visible in list | ☐ |

#### 2.2 Stock Management
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 2.2.1 | View stock levels | Navigate to inventory | Current balances displayed | ☐ |
| 2.2.2 | Stock adjustment | Enter adjustment, reason | Balance updated, transaction logged | ☐ |
| 2.2.3 | Transfer stock | Create transfer between locations | Source decreased, destination increased | ☐ |
| 2.2.4 | Low stock alert | Stock falls below reorder point | Alert generated, notification sent | ☐ |
| 2.2.5 | Cycle count | Perform count, enter discrepancies | Variances recorded, adjustments posted | ☐ |

---

### 3. Sales Order Processing

#### 3.1 Order Creation
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 3.1.1 | Create order | Select customer, add items, save | Order created with PENDING status | ☐ |
| 3.1.2 | Price calculation | Add items with different prices | Total calculated correctly with tax | ☐ |
| 3.1.3 | Apply discount | Enter discount code/amount | Discount applied, total recalculated | ☐ |
| 3.1.4 | Check availability | Add item exceeding stock | Warning displayed, order still saveable | ☐ |
| 3.1.5 | Order confirmation | Confirm order | Status → CONFIRMED, inventory reserved | ☐ |

#### 3.2 Order Fulfillment
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 3.2.1 | Pick order | Generate pick list, complete | Status → PICKING_COMPLETE | ☐ |
| 3.2.2 | Ship order | Enter tracking, mark shipped | Status → SHIPPED, customer notified | ☐ |
| 3.2.3 | Deliver order | Mark as delivered | Status → DELIVERED, invoice generated | ☐ |
| 3.2.4 | Cancel order | Cancel confirmed order | Stock unreserved, status → CANCELLED | ☐ |
| 3.2.5 | Return order | Process return | Stock returned, credit issued | ☐ |

---

### 4. Procurement

#### 4.1 Purchase Orders
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 4.1.1 | Create PO | Select vendor, add items | PO created with DRAFT status | ☐ |
| 4.1.2 | Submit for approval | Submit PO | Status → PENDING_APPROVAL | ☐ |
| 4.1.3 | Approve PO | Approve as approver | Status → APPROVED, sent to vendor | ☐ |
| 4.1.4 | Receive goods | Enter receipt quantity | GRN created, inventory increased | ☐ |
| 4.1.5 | Match invoice | Match invoice to PO/GRN | 3-way match validated | ☐ |

---

### 5. Field Service Management

#### 5.1 Work Order Management
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 5.1.1 | Create work order | Fill details, assign technician | WO created, technician notified | ☐ |
| 5.1.2 | Dispatch | Dispatch to technician | Status → DISPATCHED, mobile sync | ☐ |
| 5.1.3 | Start work | Technician starts on mobile | Status → IN_PROGRESS, clock starts | ☐ |
| 5.1.4 | Log parts | Add parts used | Inventory deducted, cost tracked | ☐ |
| 5.1.5 | Complete work | Mark complete, capture signature | Status → COMPLETED, report generated | ☐ |

#### 5.2 Mobile App
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 5.2.1 | Login on mobile | Enter credentials | Dashboard with assigned WOs | ☐ |
| 5.2.2 | View route | Open route map | Optimized route with directions | ☐ |
| 5.2.3 | Offline mode | Disable network, complete WO | Data saved locally, syncs when online | ☐ |
| 5.2.4 | Barcode scan | Scan part barcode | Part added to WO | ☐ |
| 5.2.5 | GPS tracking | Allow location access | Location logged during work | ☐ |

---

### 6. Quality Assurance (QA Copilot)

#### 6.1 Inspection Processing
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 6.1.1 | Submit inspection | Enter measurements, submit | AI processes, decision returned | ☐ |
| 6.1.2 | Auto-approve | High confidence inspection | Auto-approved, no human review | ☐ |
| 6.1.3 | Manual review | Low confidence inspection | Queued for human review | ☐ |
| 6.1.4 | Override decision | Override AI recommendation | Override logged, decision saved | ☐ |
| 6.1.5 | NCR creation | Reject material | NCR created with details | ☐ |

---

### 7. Finance & Treasury

#### 7.1 Invoicing
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 7.1.1 | Generate invoice | Create from delivered order | Invoice created, GL entries posted | ☐ |
| 7.1.2 | Send invoice | Email to customer | Email delivered, status → SENT | ☐ |
| 7.1.3 | Record payment | Enter payment details | Applied to invoice, balance updated | ☐ |
| 7.1.4 | Aging report | View AR aging | Correct aging buckets displayed | ☐ |

#### 7.2 Treasury
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 7.2.1 | Cash position | View dashboard | Real-time balances displayed | ☐ |
| 7.2.2 | 13-week forecast | Generate forecast | Forecast created with confidence | ☐ |
| 7.2.3 | Payment batch | Create ACH batch | NACHA file generated | ☐ |
| 7.2.4 | Reconciliation | Run auto-reconcile | Transactions matched | ☐ |

---

### 8. Reporting & Analytics

| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 8.1 | Sales dashboard | View sales metrics | Real-time KPIs displayed | ☐ |
| 8.2 | Inventory report | Generate inventory report | Accurate stock levels, values | ☐ |
| 8.3 | Export to Excel | Export any report | Valid Excel file downloads | ☐ |
| 8.4 | Date range filter | Filter by custom dates | Data filtered correctly | ☐ |
| 8.5 | Drill-down | Click on chart element | Detail view opens | ☐ |

---

### 9. Integration Testing

| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 9.1 | Webhook delivery | Trigger event | Webhook delivered, logged | ☐ |
| 9.2 | API rate limiting | Exceed rate limit | 429 response, retry-after header | ☐ |
| 9.3 | AI agent response | Call AI endpoint | Response within SLA | ☐ |
| 9.4 | Print server | Send print job | Label printed successfully | ☐ |
| 9.5 | Email notifications | Trigger notification | Email received, correct content | ☐ |

---

### 10. Non-Functional Testing

#### 10.1 Performance
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 10.1.1 | Page load time | Load dashboard | <3 seconds | ☐ |
| 10.1.2 | API response | Call any API | P95 <200ms | ☐ |
| 10.1.3 | Search latency | Search products | <500ms | ☐ |
| 10.1.4 | Report generation | Generate large report | <10 seconds | ☐ |

#### 10.2 Security
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 10.2.1 | SQL injection | Attempt injection in input | Input sanitized, no error | ☐ |
| 10.2.2 | XSS attack | Enter script in field | Script escaped, not executed | ☐ |
| 10.2.3 | CSRF protection | Attempt cross-site request | Request blocked | ☐ |
| 10.2.4 | Session timeout | Leave idle for 30 min | Session expired, re-auth required | ☐ |

#### 10.3 Accessibility
| # | Test Case | Steps | Expected Result | Status |
|---|-----------|-------|-----------------|--------|
| 10.3.1 | Keyboard navigation | Tab through UI | All elements reachable | ☐ |
| 10.3.2 | Screen reader | Test with NVDA/JAWS | Labels announced correctly | ☐ |
| 10.3.3 | Color contrast | Check contrast ratios | WCAG AA compliant | ☐ |

---

## UAT Sign-Off

### Test Summary
| Category | Total Tests | Passed | Failed | Blocked |
|----------|-------------|--------|--------|---------|
| Authentication | 9 | | | |
| Inventory | 10 | | | |
| Sales Orders | 10 | | | |
| Procurement | 5 | | | |
| Field Service | 10 | | | |
| Quality | 5 | | | |
| Finance | 8 | | | |
| Reporting | 5 | | | |
| Integration | 5 | | | |
| Non-Functional | 11 | | | |
| **TOTAL** | **78** | | | |

### Defects Found
| ID | Description | Severity | Status |
|----|-------------|----------|--------|
| | | | |

### Sign-Off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Project Manager | | | |
| QA Lead | | | |
| Business Owner | | | |
| IT Operations | | | |

---

## Go/No-Go Criteria

### Must Pass (Go-Live Blockers)
- [ ] All Critical and High severity defects resolved
- [ ] All authentication tests pass
- [ ] Core business flows (O2C, P2P) working
- [ ] Performance within targets
- [ ] Security tests pass
- [ ] Data migration verified

### Should Pass (Acceptable with Workaround)
- [ ] All Medium severity defects documented
- [ ] Mobile app fully functional
- [ ] All reports generating correctly
- [ ] Integrations tested

### Nice to Have
- [ ] Low severity defects logged for post-launch
- [ ] UI polish items noted
- [ ] Enhancement requests documented

---

## Final Approval

**UAT Status:** ☐ PASS / ☐ FAIL

**Go-Live Decision:** ☐ GO / ☐ NO-GO

**Target Go-Live Date:** _______________

**Approved By:**

Signature: _________________________ Date: _______________

Name: _________________________ Title: _______________
