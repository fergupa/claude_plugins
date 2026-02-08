# SOX 404 Audit Plan — Q1 2026

**Company:** Acme Manufacturing Corp  
**Period:** Q1 2026 (January - March)  
**Prepared by:** Internal Audit Team  
**Date:** March 5, 2026  

---

## 1. Executive Summary

This audit plan outlines the SOX 404 control testing procedures for Q1 2026, covering financial close and journal entry controls. Testing will leverage the February 2026 close documentation as the primary sample period.

### Scope

| Control Area | Risk Level | Sample Period | Status |
|--------------|------------|---------------|--------|
| Financial Close Controls | High | February 2026 | In Progress |
| Journal Entry Controls | High | February 2026 | In Progress |

### Key Objectives

1. Test design effectiveness of financial close controls
2. Test operating effectiveness through sample-based testing
3. Validate delegation of authority compliance
4. Assess control environment and documentation quality

---

## 2. Control Matrix — Financial Close

### 2.1 Journal Entry Controls

| Control ID | Control Description | Control Owner | Frequency | Type | Key Control | Assertions |
|------------|---------------------|---------------|-----------|------|-------------|------------|
| JE-01 | All journal entries require supporting documentation before posting | Accounting Manager | Per transaction | Preventive | Yes | C, A, V |
| JE-02 | Journal entries are approved per delegation of authority thresholds (<$50K: Acct Mgr, $50-250K: Controller, >$250K: CFO) | Controller | Per transaction | Preventive | Yes | A, V |
| JE-03 | Non-standard/manual journal entries are reviewed by the Controller | Controller | Per transaction | Detective | Yes | C, V |
| JE-04 | Auto-reversing entries are reviewed for proper reversal in subsequent period | Accounting Manager | Monthly | Detective | No | C, A |
| JE-05 | Journal entry access is restricted to authorized personnel | IT Security | Ongoing | Preventive | Yes | C |

### 2.2 Account Reconciliation Controls

| Control ID | Control Description | Control Owner | Frequency | Type | Key Control | Assertions |
|------------|---------------------|---------------|-----------|------|-------------|------------|
| REC-01 | All significant accounts are reconciled monthly | Account Owners | Monthly | Detective | Yes | E, C, V |
| REC-02 | Reconciliations are reviewed and approved by management | Accounting Manager | Monthly | Detective | Yes | E, C, V |
| REC-03 | Reconciling items over 30 days are investigated and documented | Account Owners | Monthly | Detective | Yes | C, V |
| REC-04 | Subledger balances are reconciled to general ledger | Account Owners | Monthly | Detective | Yes | C, V |

### 2.3 Close Process Controls

| Control ID | Control Description | Control Owner | Frequency | Type | Key Control | Assertions |
|------------|---------------------|---------------|-----------|------|-------------|------------|
| CLS-01 | Month-end close checklist is completed and reviewed | Controller | Monthly | Preventive | Yes | C |
| CLS-02 | Period is locked after close to prevent unauthorized entries | IT/Controller | Monthly | Preventive | Yes | C, A |
| CLS-03 | Variance/flux analysis is performed and reviewed by management | Controller | Monthly | Detective | Yes | C, V |
| CLS-04 | Financial statements are reviewed by CFO before distribution | CFO | Monthly | Detective | Yes | C, V, P |

### Assertions Key
- **C** = Completeness
- **E** = Existence
- **A** = Accuracy
- **V** = Valuation
- **O** = Obligations/Rights
- **P** = Presentation

---

## 3. Sample Selection

### 3.1 Sample Size Determination

Based on control frequency and risk assessment:

| Control Frequency | Sample Size | Basis |
|------------------|-------------|-------|
| Monthly | 2-3 | Per PCAOB guidance, moderate risk |
| Per transaction (high volume) | 25 | Statistical sampling |
| Per transaction (low volume) | All items | Full population if <40 |

### 3.2 Journal Entry Sample Selection

**Population:** 13 journal entries from February 2026 close (JE-001 through JE-013)

**Selection Methodology:** Stratified sampling based on approval threshold

| Stratum | Criteria | Population | Sample | Method |
|---------|----------|------------|--------|--------|
| 1 | Amount >$250K | 1 | 1 (100%) | Full coverage |
| 2 | Amount $50K-$250K | 1 | 1 (100%) | Full coverage |
| 3 | Amount <$50K | 11 | 5 (45%) | Random selection |
| **Total** | | **13** | **7** | |

**Selected Sample:**

| Sample # | JE # | Description | Amount | Approval Level |
|----------|------|-------------|--------|----------------|
| 1 | JE-013 | Intercompany Allocation | $285,000 | CFO |
| 2 | JE-007 | Professional Fees | $95,000 | Controller |
| 3 | JE-001 | Payroll Accrual | $47,250 | Accounting Manager |
| 4 | JE-004 | Depreciation | $19,792 | Accounting Manager |
| 5 | JE-008 | Bonus Accrual | $42,000 | Accounting Manager |
| 6 | JE-003 | Freight Accrual | $8,500 | Accounting Manager |
| 7 | JE-009 | Revenue Recognition | $24,000 | Accounting Manager |

### 3.3 Reconciliation Sample Selection

**Population:** 5 reconciliations from February 2026

**Selection:** Full population (100%) given moderate sample size

| Sample # | Rec ID | Account | Balance |
|----------|--------|---------|---------|
| 1 | REC-001 | Accounts Receivable | $1,045,000 |
| 2 | REC-002 | Accounts Payable | $745,000 |
| 3 | REC-003 | Inventory | $1,005,000 |
| 4 | REC-004 | Fixed Assets | $1,344,999 |
| 5 | REC-005 | Prepaid Expenses | $139,000 |

---

## 4. Test Procedures

### 4.1 JE-01: Supporting Documentation Test

**Objective:** Verify that all journal entries have adequate supporting documentation.

**Procedure:**
1. Obtain journal entry workpaper for selected sample
2. Verify presence of:
   - [ ] Calculation/basis for entry amount
   - [ ] Supporting schedule or source document
   - [ ] Account code and description
   - [ ] Period and posting date
   - [ ] Preparer identification
3. Trace amounts to supporting documentation
4. Document any exceptions

**Expected Evidence:** 
- [je-workpapers-202602.md](journal-entries/je-workpapers-202602.md)
- Calculation schedules
- Vendor invoices (for AP-related entries)

---

### 4.2 JE-02: Delegation of Authority Test

**Objective:** Verify that journal entries are approved per established thresholds.

**Procedure:**
1. Obtain journal entry amount
2. Determine required approval level per DOA matrix:
   - <$50K → Accounting Manager
   - $50K-$250K → Controller
   - >$250K → CFO
3. Verify approval evidence matches required level
4. Confirm approver has authority per DOA policy
5. Document any exceptions

**Expected Evidence:**
- [approval-acct-mgr-day1.html](approvals/approval-acct-mgr-day1.html)
- [approval-acct-mgr-day2.html](approvals/approval-acct-mgr-day2.html)
- [approval-controller-je007.html](approvals/approval-controller-je007.html)
- [approval-cfo-je013.html](approvals/approval-cfo-je013.html)

---

### 4.3 REC-01: Reconciliation Completeness Test

**Objective:** Verify that significant accounts are reconciled monthly.

**Procedure:**
1. Obtain list of significant accounts
2. Verify reconciliation exists for each account
3. Confirm reconciliation is dated within close period
4. Verify GL balance agrees to reconciliation
5. Verify subledger/support agrees to reconciliation
6. Document any exceptions

**Expected Evidence:**
- [reconciliation-workpapers-202602.md](reconciliations/reconciliation-workpapers-202602.md)
- Subledger reports (AR, AP, Inventory, FA)

---

### 4.4 CLS-03: Variance Analysis Test

**Objective:** Verify that variance/flux analysis is performed and reviewed.

**Procedure:**
1. Obtain variance analysis report
2. Verify analysis covers all material P&L line items
3. Verify variances exceeding threshold are explained
4. Confirm explanations are traced to supporting detail
5. Verify management review evidence
6. Document any exceptions

**Expected Evidence:**
- [variance-analysis-202602.md](variance-analysis-202602.md)
- Subledger detail (AP for professional fees, freight)

---

## 5. Testing Workpapers

### 5.1 JE-02 Test: Delegation of Authority — Results

**Test Date:** March 5, 2026  
**Tester:** Internal Audit  

| Sample | JE # | Amount | Required Approver | Actual Approver | Evidence | Result |
|--------|------|--------|-------------------|-----------------|----------|--------|
| 1 | JE-013 | $285,000 | CFO | Sarah Chen, CFO | approval-cfo-je013.html | **PASS** |
| 2 | JE-007 | $95,000 | Controller | Michael Rodriguez, Controller | approval-controller-je007.html | **PASS** |
| 3 | JE-001 | $47,250 | Accounting Manager | Jennifer Walsh, Acct Mgr | approval-acct-mgr-day1.html | **PASS** |
| 4 | JE-004 | $19,792 | Accounting Manager | Jennifer Walsh, Acct Mgr | approval-acct-mgr-day1.html | **PASS** |
| 5 | JE-008 | $42,000 | Accounting Manager | Jennifer Walsh, Acct Mgr | approval-acct-mgr-day2.html | **PASS** |
| 6 | JE-003 | $8,500 | Accounting Manager | Jennifer Walsh, Acct Mgr | approval-acct-mgr-day1.html | **PASS** |
| 7 | JE-009 | $24,000 | Accounting Manager | Jennifer Walsh, Acct Mgr | approval-acct-mgr-day2.html | **PASS** |

**Conclusion:** Control JE-02 is operating effectively. All sampled journal entries were approved by the appropriate authority level per the company's delegation of authority policy.

---

### 5.2 JE-01 Test: Supporting Documentation — Results

**Test Date:** March 5, 2026  
**Tester:** Internal Audit  

| Sample | JE # | Description | Calculation | Support Doc | Acct Code | Period | Preparer | Result |
|--------|------|-------------|-------------|-------------|-----------|--------|----------|--------|
| 1 | JE-013 | Intercompany | ✓ | ✓ Allocation methodology | ✓ | ✓ | ✓ | **PASS** |
| 2 | JE-007 | Prof Fees | ✓ | ✓ Invoice MC-2026-0215 | ✓ | ✓ | ✓ | **PASS** |
| 3 | JE-001 | Payroll | ✓ | ✓ Payroll register | ✓ | ✓ | ✓ | **PASS** |
| 4 | JE-004 | Depreciation | ✓ | ✓ FA Register | ✓ | ✓ | ✓ | **PASS** |
| 5 | JE-008 | Bonus | ✓ | ✓ Bonus plan | ✓ | ✓ | ✓ | **PASS** |
| 6 | JE-003 | Freight | ✓ | ✓ Shipment log | ✓ | ✓ | ✓ | **PASS** |
| 7 | JE-009 | Revenue | ✓ | ✓ Rev schedule | ✓ | ✓ | ✓ | **PASS** |

**Conclusion:** Control JE-01 is operating effectively. All sampled journal entries had adequate supporting documentation.

---

### 5.3 REC-01 Test: Reconciliation Completeness — Results

**Test Date:** March 5, 2026  
**Tester:** Internal Audit  

| Sample | Account | Rec Exists | GL Agrees | Subledger Agrees | Dated | Reviewer | Result |
|--------|---------|------------|-----------|------------------|-------|----------|--------|
| 1 | AR | ✓ | ✓ $1,045,000 | ✓ $1,045,000 | 03/02/26 | J. Walsh | **PASS** |
| 2 | AP | ✓ | ✓ $745,000 | ✓ $745,000 | 03/02/26 | J. Walsh | **PASS** |
| 3 | Inventory | ✓ | ✓ $1,005,000 | ✓ $1,005,000 | 03/03/26 | J. Walsh | **PASS** |
| 4 | Fixed Assets | ✓ | ✓ $1,344,999 | ✓ $1,344,999 | 03/03/26 | J. Walsh | **PASS** |
| 5 | Prepaids | ✓ | ✓ $139,000 | ✓ $139,000 | 03/03/26 | J. Walsh | **PASS** |

**Conclusion:** Control REC-01 is operating effectively. All significant accounts were reconciled with proper balances and management review.

---

### 5.4 CLS-03 Test: Variance Analysis — Results

**Test Date:** March 5, 2026  
**Tester:** Internal Audit  

| Test Attribute | Expected | Actual | Result |
|----------------|----------|--------|--------|
| Variance report exists | Yes | Yes - variance-analysis-202602.md | **PASS** |
| Covers material P&L lines | All material lines | Revenue, COGS, all OpEx categories | **PASS** |
| Threshold variances explained | >10% or >$10K | 4 material variances fully explained | **PASS** |
| Traced to subledger | Yes | Prof fees → AP, Freight → AP | **PASS** |
| Management review | Controller + CFO | Rodriguez + Chen signed | **PASS** |

**Detail: Material Variance Trace Testing**

| Variance | Amount | Explanation | Source Traced | Result |
|----------|--------|-------------|---------------|--------|
| Professional Fees +$100K | $100,000 | ERP project (McKinsey) | AP subledger - Invoice MC-2026-0215 | **PASS** |
| Marketing +$13K | $13,000 | Q1 campaign | AP subledger - Marketing Partners | **PASS** |
| Freight +$7K | $7,000 | Volume + rush order | AP subledger - FastFreight invoices | **PASS** |
| COGS +$101K | $101,500 | Volume + input cost increase | Inventory movement, vendor pricing | **PASS** |

**Conclusion:** Control CLS-03 is operating effectively. Variance analysis was comprehensive with adequate support.

---

## 6. Control Assessment Summary

### 6.1 Test Results Summary

| Control ID | Control Description | Sample Size | Exceptions | Result |
|------------|---------------------|-------------|------------|--------|
| JE-01 | Supporting documentation | 7 | 0 | **Effective** |
| JE-02 | Delegation of authority | 7 | 0 | **Effective** |
| REC-01 | Monthly reconciliation | 5 | 0 | **Effective** |
| CLS-03 | Variance analysis | 1 | 0 | **Effective** |

### 6.2 Overall Assessment

| Assessment Category | Rating |
|---------------------|--------|
| Design Effectiveness | **Effective** |
| Operating Effectiveness | **Effective** |
| Overall Control Environment | **Effective** |

### 6.3 Deficiency Summary

| Deficiency ID | Control | Description | Classification |
|---------------|---------|-------------|----------------|
| — | — | No deficiencies noted | — |

---

## 7. Evidence Index

### 7.1 Documents Tested

| Document | Location | Control Tested |
|----------|----------|----------------|
| Trial Balance - Feb 2026 | data/trial-balance-202602.md | REC-01, CLS-03 |
| JE Workpapers | journal-entries/je-workpapers-202602.md | JE-01, JE-02 |
| Approval - Acct Mgr Day 1 | approvals/approval-acct-mgr-day1.html | JE-02 |
| Approval - Acct Mgr Day 2 | approvals/approval-acct-mgr-day2.html | JE-02 |
| Approval - Controller | approvals/approval-controller-je007.html | JE-02 |
| Approval - CFO | approvals/approval-cfo-je013.html | JE-02 |
| Reconciliation Workpapers | reconciliations/reconciliation-workpapers-202602.md | REC-01 |
| Variance Analysis | variance-analysis-202602.md | CLS-03 |
| AP Subledger | data/subledger-ap-202602.md | CLS-03 |
| AR Subledger | data/subledger-ar-202602.md | REC-01 |
| Fixed Asset Register | data/subledger-fixed-assets-202602.md | REC-01 |
| Inventory Detail | data/subledger-inventory-202602.md | REC-01 |

### 7.2 Cross-Reference Matrix

| Evidence Document | JE-01 | JE-02 | REC-01 | CLS-03 |
|-------------------|-------|-------|--------|--------|
| JE Workpapers | ● | ● | | |
| Approval Emails | | ● | | |
| Reconciliation Workpapers | | | ● | |
| Variance Analysis | | | | ● |
| Subledgers | | | ● | ● |
| Trial Balance | | | ● | ● |

---

## 8. Conclusion and Sign-off

### Audit Conclusion

Based on the testing performed, the financial close and journal entry controls for Q1 2026 are **operating effectively**. No control deficiencies were identified.

### Recommendations

1. **Enhance documentation:** Consider adding timestamp metadata to approval emails for easier audit trail verification.
2. **Automate sampling:** Implement automated sample selection for routine testing periods.
3. **Continuous monitoring:** Consider implementing continuous control monitoring for high-volume transaction controls.

### Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Audit Performed By | Internal Audit Team | | 03/05/2026 |
| Reviewed By | Audit Manager | | 03/05/2026 |
| Approved By | Chief Audit Executive | | 03/06/2026 |

---

*This audit workpaper is prepared in accordance with PCAOB Auditing Standard No. 5 and company SOX 404 compliance procedures.*
