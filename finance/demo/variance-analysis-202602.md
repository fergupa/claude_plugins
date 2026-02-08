# Variance Analysis Report — February 2026

**Company:** Acme Manufacturing Corp  
**Period:** February 2026 vs January 2026  
**Prepared by:** Michael Rodriguez, Controller  
**Date:** March 4, 2026  

---

## Executive Summary

February 2026 showed strong revenue growth of **$262,500 (18.4%)** compared to January, driven by increased hardware and software sales. However, operating expenses increased by **$173,000 (95.1%)** due primarily to a significant professional fees engagement. Net income impact requires investigation of key variance drivers.

### Key Findings

| Metric | January | February | Variance | % | Status |
|--------|---------|----------|----------|---|--------|
| Total Revenue | $1,425,000 | $1,687,500 | $262,500 | 18.4% | ✓ Favorable |
| Cost of Goods Sold | $437,500 | $539,000 | $101,500 | 23.2% | ⚠ Investigate |
| Gross Profit | $987,500 | $1,148,500 | $161,000 | 16.3% | ✓ Favorable |
| Operating Expenses | $182,000 | $355,000 | $173,000 | 95.1% | ⚠ Investigate |
| Operating Income | $805,500 | $793,500 | ($12,000) | (1.5%) | ⚠ Unfavorable |

---

## Revenue Analysis

### Revenue by Stream

| Revenue Stream | January | February | Variance | % Change | Driver |
|----------------|---------|----------|----------|----------|--------|
| Product - Hardware | $875,000 | $1,025,000 | $150,000 | 17.1% | Volume |
| Product - Software | $325,000 | $412,500 | $87,500 | 26.9% | Volume + Mix |
| Service Revenue | $185,000 | $205,000 | $20,000 | 10.8% | Recognition |
| Other Revenue | $40,000 | $45,000 | $5,000 | 12.5% | Misc |
| **Total Revenue** | **$1,425,000** | **$1,687,500** | **$262,500** | **18.4%** | |

### Revenue Variance Decomposition

```
Total Revenue Increase: $262,500

├── Hardware Revenue: +$150,000 (57% of increase)
│   ├── Volume Effect: +$125,000 (14% more units sold)
│   └── Mix Effect: +$25,000 (higher-margin X500 models)
│
├── Software Revenue: +$87,500 (33% of increase)
│   ├── Volume Effect: +$52,500 (15 more licenses)
│   └── Price/Mix Effect: +$35,000 (Pro licenses vs Basic)
│
├── Service Revenue: +$20,000 (8% of increase)
│   └── Deferred Revenue Recognition: +$20,000 (per schedule)
│
└── Other Revenue: +$5,000 (2% of increase)
    └── Miscellaneous income
```

### Revenue Commentary

**Favorable variance of $262,500 (18.4%)**

1. **Hardware Revenue (+$150,000):** Strong demand for Industrial Controller X500 from TechFlow Industries and Meridian Systems. Two large orders totaling $185,000 shipped in February vs single $35,000 order rolled to March. See AR subledger for customer detail.

2. **Software Revenue (+$87,500):** Increase driven by Pro license upgrades. 48 Pro licenses ($685 each) vs January's 35 Pro licenses. Basic licenses remained flat at 125 units.

3. **Service Revenue (+$20,000):** Per ASC 606 revenue schedule, $24,000 recognized from deferred revenue (net of $4,000 new deferrals). TechFlow and Meridian annual support contracts driving recognition.

---

## Cost of Goods Sold Analysis

### COGS by Component

| Component | January | February | Variance | % Change |
|-----------|---------|----------|----------|----------|
| Materials | $312,500 | $385,000 | $72,500 | 23.2% |
| Labor | $87,500 | $108,500 | $21,000 | 24.0% |
| Overhead | $37,500 | $45,500 | $8,000 | 21.3% |
| **Total COGS** | **$437,500** | **$539,000** | **$101,500** | **23.2%** |

### COGS Variance Decomposition

```
Total COGS Increase: $101,500

├── Volume Effect: +$80,400 (proportional to 18.4% revenue increase)
│   └── Expected COGS at same margin: $517,900
│
└── Rate/Efficiency Variance: +$21,100 (unfavorable)
    ├── Material cost increase: +$12,000 (supply chain)
    ├── Labor overtime: +$6,500 (rush orders)
    └── Overhead absorption: +$2,600 (new equipment)
```

### COGS Commentary

**Unfavorable variance of $101,500 (23.2%)** — however, this is largely volume-driven.

1. **Materials (+$72,500):** Proportional increase with revenue, plus $12,000 unfavorable variance due to:
   - Steel pricing increase (8% from January)
   - Electronic components shortage surcharge ($4,500)

2. **Labor (+$21,000):** Volume-related increase plus $6,500 overtime for:
   - TechFlow rush order (see freight analysis)
   - Month-end production push to meet February ship dates

3. **Overhead (+$8,000):** Volume-driven with slight unfavorable absorption from new server equipment depreciation (COMP-005).

### Gross Margin Analysis

| Metric | January | February | Change |
|--------|---------|----------|--------|
| Gross Profit | $987,500 | $1,148,500 | +$161,000 |
| Gross Margin % | 69.3% | 68.0% | (1.3 pts) |

**Gross margin compression of 1.3 percentage points** due to input cost increases. Management action: Renegotiating steel contract in Q2.

---

## Operating Expense Analysis

### OpEx by Category

| Category | January | February | Variance | % Change | Threshold |
|----------|---------|----------|----------|----------|-----------|
| Professional Fees | $45,000 | $145,000 | **$100,000** | 222.2% | ⚠ Material |
| Marketing & Advertising | $22,000 | $35,000 | $13,000 | 59.1% | ⚠ Investigate |
| Freight & Shipping | $15,500 | $22,500 | $7,000 | 45.2% | ⚠ Investigate |
| Travel & Entertainment | $8,500 | $12,500 | $4,000 | 47.1% | Review |
| Salaries & Wages (OpEx) | $205,000 | $219,000 | $14,000 | 6.8% | ✓ Normal |
| Other OpEx | $68,000 | $75,292 | $7,292 | 10.7% | ✓ Normal |
| **Total OpEx** | **$182,000** | **$355,000** | **$173,000** | **95.1%** | |

*Note: Salaries shown include all departments (G&A, Sales, R&D)*

---

## Material Variance Detail

### 1. Professional Fees — +$100,000 (222.2%)

**Classification:** Non-recurring, Board-approved project expense

**Root Cause Analysis:**

| Vendor | January | February | Variance | Invoice # |
|--------|---------|----------|----------|-----------|
| McKinsey & Company | $0 | $95,000 | +$95,000 | MC-2026-0215 |
| Deloitte Consulting | $45,000 | $48,000 | +$3,000 | DL-2026-0228 |
| Other | $0 | $2,000 | +$2,000 | Various |
| **Total** | **$45,000** | **$145,000** | **$100,000** | |

**AP Subledger Evidence:**

From [subledger-ap-202602.md](data/subledger-ap-202602.md):

> **McKinsey & Company — Invoice MC-2026-0215**
> - Date: February 15, 2026
> - Amount: $95,000
> - Description: ERP Implementation Phase 1 — Discovery & Planning
> - Project: ERP system upgrade (Board-approved January 15, 2026)
> - Total contract: $450,000 over 6 months

> **Deloitte Consulting — Invoice DL-2026-0228**
> - Date: February 28, 2026
> - Amount: $48,000
> - Description: Process Optimization Assessment

**Conclusion:** The $100,000 increase is fully explained by:
1. **McKinsey ERP Project ($95,000)** — New strategic initiative, first of six monthly invoices
2. **Deloitte Assessment ($3,000 incremental)** — One-time engagement

**Management Assessment:** Variance is **expected and budgeted**. No corrective action required.

---

### 2. Marketing & Advertising — +$13,000 (59.1%)

**Classification:** Planned campaign increase

**Root Cause Analysis:**

| Activity | January | February | Variance |
|----------|---------|----------|----------|
| Digital Marketing Campaign | $12,000 | $22,000 | +$10,000 |
| Trade Show Prep | $5,000 | $8,000 | +$3,000 |
| Brand/Collateral | $5,000 | $5,000 | $0 |
| **Total** | **$22,000** | **$35,000** | **$13,000** |

**AP Subledger Evidence:**

From [subledger-ap-202602.md](data/subledger-ap-202602.md):

> **Marketing Partners LLC**
> - Current payable: $32,500
> - February services: $12,000 accrual (JE-011)
> - Digital campaign for Q1 product launch

**Conclusion:** Increase driven by:
1. **Q1 Product Launch Campaign** — Planned spend increase for Industrial Controller X500 promotion
2. **Trade Show Preparation** — Setup costs for March industry conference

**Management Assessment:** Aligned with marketing plan. ROI tracking in progress.

---

### 3. Freight & Shipping — +$7,000 (45.2%)

**Classification:** Volume-driven with rate component

**Root Cause Analysis:**

| Driver | Amount | Explanation |
|--------|--------|-------------|
| Volume increase | +$2,800 | 18% more shipments with 18% revenue growth |
| Rush shipment premium | +$3,500 | TechFlow priority order expedite fee |
| Fuel surcharge increase | +$700 | 8% rate increase effective Feb 1 |
| **Total Variance** | **+$7,000** | |

**AP Subledger Evidence:**

From [subledger-ap-202602.md](data/subledger-ap-202602.md):

> **FastFreight Logistics invoices:**
> - FF-2026-0205: $12,500 (inbound raw materials)
> - FF-2026-0218: $8,500 (outbound finished goods)
> - FF-2026-0225: $11,500 (rush shipment — TechFlow order)
>
> **Pacific Shipping Corp invoices:**
> - PS-2026-0210: $15,000 (international shipment)
> - PS-2026-0220: $12,000 (container shipping)

**Rush Order Detail:**
- Customer: TechFlow Industries
- Order value: $85,000
- Expedite fee: $3,500
- Customer absorbed: $0 (per contract terms)
- Internal absorption: $3,500

**Conclusion:** Variance is primarily volume-driven with a one-time rush fee component.

**Management Assessment:** Review expedite fee pass-through policy with Sales team.

---

### 4. Travel & Entertainment — +$4,000 (47.1%)

**Classification:** Business activity increase

**Root Cause Analysis:**

| Activity | January | February | Variance |
|----------|---------|----------|----------|
| Customer visits | $4,500 | $7,000 | +$2,500 |
| Internal meetings | $2,000 | $3,500 | +$1,500 |
| Entertainment | $2,000 | $2,000 | $0 |
| **Total** | **$8,500** | **$12,500** | **$4,000** |

**Conclusion:** Increased customer visits to support higher sales activity.

---

## Variance Waterfall Analysis

```
January Operating Income:                    $805,500
                                            ─────────

REVENUE CHANGES
├── Hardware revenue increase               +$150,000
├── Software revenue increase                +$87,500
├── Service revenue increase                 +$20,000
└── Other revenue increase                    +$5,000
                                            ─────────
Subtotal Revenue Change                     +$262,500

COGS CHANGES
├── Materials increase                       -$72,500
├── Labor increase                           -$21,000
└── Overhead increase                         -$8,000
                                            ─────────
Subtotal COGS Change                        -$101,500

GROSS PROFIT CHANGE                         +$161,000

OPEX CHANGES
├── Professional fees (ERP project)         -$100,000  ← Key driver
├── Marketing (planned campaign)             -$13,000
├── Freight (volume + rush)                   -$7,000
├── T&E (customer visits)                     -$4,000
├── Salaries (normal increase)               -$14,000
└── Other operating expenses                  -$7,292
                                            ─────────
Subtotal OpEx Change                        -$173,000

OTHER INCOME/EXPENSE
├── Interest expense                            -$250
└── Bank fees                                   -$300
                                            ─────────
Subtotal Other Change                           -$550

                                            ─────────
February Operating Income:                   $793,500
                                            =========

NET CHANGE:                                  -$12,000
```

---

## Balance Sheet Variances

### Key Balance Sheet Changes

| Account | January | February | Change | Driver |
|---------|---------|----------|--------|--------|
| Accounts Receivable | $892,500 | $1,045,000 | +$152,500 | Higher revenue |
| Inventory | $900,000 | $1,005,000 | +$105,000 | Build for Q2 |
| Accounts Payable | $645,000 | $745,000 | +$100,000 | McKinsey invoice |
| Accrued Expenses | $125,000 | $142,500 | +$17,500 | JE accruals |

### Working Capital Analysis

| Metric | January | February | Change |
|--------|---------|----------|--------|
| AR Days (DSO) | 38 | 42 | +4 days |
| Inventory Days | 62 | 56 | -6 days |
| AP Days | 44 | 41 | -3 days |

**DSO increase** due to large TechFlow and Meridian invoices issued late February. Collections expected early March.

---

## Summary of Variance Explanations

| Variance | Amount | Explained | Status |
|----------|--------|-----------|--------|
| Professional Fees | +$100,000 | 100% | ✓ ERP project, Board-approved |
| Marketing | +$13,000 | 100% | ✓ Planned Q1 campaign |
| Freight | +$7,000 | 100% | ✓ Volume + rush order |
| T&E | +$4,000 | 100% | ✓ Customer visits |
| COGS (rate) | +$21,100 | 100% | ⚠ Monitor input costs |
| **Unexplained** | **$0** | | |

---

## Action Items

| Item | Owner | Due Date | Status |
|------|-------|----------|--------|
| Review steel contract for Q2 renegotiation | Procurement | 03/15/2026 | Open |
| Evaluate expedite fee pass-through policy | Sales Ops | 03/10/2026 | Open |
| Track ERP project milestones vs budget | Controller | Monthly | Ongoing |
| Monitor AR collections (TechFlow, Meridian) | AR Manager | 03/15/2026 | Open |

---

## Approvals

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Prepared by | Staff Accountant | | 03/04/2026 |
| Reviewed by | Michael Rodriguez, Controller | | 03/04/2026 |
| Approved by | Sarah Chen, CFO | | 03/04/2026 |

---

*This variance analysis supports the February 2026 month-end close and will be included in the monthly management reporting package.*
