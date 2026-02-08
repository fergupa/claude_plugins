# Financial Close Demo — February 2026

**Company:** Acme Manufacturing Corp  
**Demo Period:** February 2026  
**Created:** February 4, 2026  

---

## Overview

This demo showcases a complete end-to-end financial close process using the Finance Plugin. It includes realistic sample data, journal entries with approval workflows, reconciliations, variance analysis with subledger drill-down, and SOX 404 audit procedures.

## Demo Structure

```
finance/demo/
├── README.md                           ← You are here
├── TASKS.md                            ← Month-end close task list
├── variance-analysis-202602.md         ← Flux analysis report
│
├── data/                               ← Source data
│   ├── trial-balance-202601.md         ← January trial balance
│   ├── trial-balance-202602.md         ← February trial balance
│   ├── subledger-ar-202602.md          ← AR aging by customer
│   ├── subledger-ap-202602.md          ← AP aging by vendor
│   ├── subledger-inventory-202602.md   ← Inventory detail
│   └── subledger-fixed-assets-202602.md← Fixed asset register
│
├── journal-entries/                    ← JE workpapers
│   └── je-workpapers-202602.md         ← All 13 journal entries
│
├── approvals/                          ← Approval evidence (HTML emails)
│   ├── approval-acct-mgr-day1.html     ← Acct Mgr approves <$50K entries
│   ├── approval-acct-mgr-day2.html     ← Acct Mgr approves Day 2 entries
│   ├── approval-controller-je007.html  ← Controller approves $95K entry
│   └── approval-cfo-je013.html         ← CFO approves $285K entry
│
├── reconciliations/                    ← Account reconciliations
│   └── reconciliation-workpapers-202602.md
│
└── audit/                              ← SOX testing
    └── sox-testing-q1-2026.md          ← Audit plan & workpapers
```

---

## Demo Walkthrough

### Step 1: Review Source Data

Start with the trial balances to understand the company's financial position:

1. **[Trial Balance - January 2026](data/trial-balance-202601.md)** — Beginning of period
2. **[Trial Balance - February 2026](data/trial-balance-202602.md)** — End of period with variances

Review subledgers that reconcile to the trial balance:
- **[AR Aging](data/subledger-ar-202602.md)** — 10 customers, $1,045,000 total
- **[AP Aging](data/subledger-ap-202602.md)** — 15 vendors, $745,000 total
- **[Inventory](data/subledger-inventory-202602.md)** — RM, WIP, FG detail
- **[Fixed Assets](data/subledger-fixed-assets-202602.md)** — Asset register with depreciation

### Step 2: Execute Close Process

Review the task list and journal entries:

1. **[TASKS.md](TASKS.md)** — Month-end close checklist with 13 journal entries
2. **[Journal Entry Workpapers](journal-entries/je-workpapers-202602.md)** — Detailed JE documentation

**Key Journal Entries:**

| JE # | Description | Amount | Approval Level |
|------|-------------|--------|----------------|
| JE-001 | Payroll Accrual | $47,250 | Accounting Manager |
| JE-007 | Professional Fees (ERP) | $95,000 | **Controller** |
| JE-013 | Intercompany Allocation | $285,000 | **CFO** |

### Step 3: Review Approvals

Open the HTML approval emails to see delegation of authority in action:

1. **[Accounting Manager - Day 1](approvals/approval-acct-mgr-day1.html)** — Approves 6 entries <$50K
2. **[Accounting Manager - Day 2](approvals/approval-acct-mgr-day2.html)** — Approves 5 more entries
3. **[Controller Approval](approvals/approval-controller-je007.html)** — Approves $95K professional fees
4. **[CFO Approval](approvals/approval-cfo-je013.html)** — Approves $285K intercompany

### Step 4: Complete Reconciliations

Review the [Reconciliation Workpapers](reconciliations/reconciliation-workpapers-202602.md):

- AR reconciles to subledger: $1,045,000 ✓
- AP reconciles to subledger: $745,000 ✓
- Inventory reconciles: $1,005,000 ✓
- Fixed Assets reconcile: $1,344,999 NBV ✓
- Prepaids reconcile: $139,000 ✓

### Step 5: Analyze Variances

Review [Variance Analysis](variance-analysis-202602.md) for February vs January:

**Key Variances Explained:**

| Variance | Amount | Explanation |
|----------|--------|-------------|
| Professional Fees | +$100,000 | McKinsey ERP project (see AP subledger) |
| Marketing | +$13,000 | Q1 product launch campaign |
| Freight | +$7,000 | Volume + TechFlow rush order |
| Revenue | +$262,500 | Hardware & software sales growth |

The variance analysis traces material variances to specific vendor invoices in the AP subledger.

### Step 6: Execute SOX Testing

Review [SOX Testing Workpapers](audit/sox-testing-q1-2026.md):

**Controls Tested:**

| Control | Sample | Result |
|---------|--------|--------|
| JE-01: Supporting documentation | 7 JEs | **Effective** |
| JE-02: Delegation of authority | 7 JEs | **Effective** |
| REC-01: Monthly reconciliation | 5 accounts | **Effective** |
| CLS-03: Variance analysis | 1 period | **Effective** |

All controls passed with no deficiencies.

---

## Key Demonstration Points

### 1. Delegation of Authority

The demo shows three approval levels in action:

| Threshold | Approver | Example |
|-----------|----------|---------|
| <$50K | Accounting Manager | JE-001 through JE-006 |
| $50K-$250K | Controller | JE-007 ($95K) |
| >$250K | CFO | JE-013 ($285K) |

### 2. Subledger-to-GL Reconciliation

All subledgers reconcile exactly to trial balance accounts:

| Account | GL Balance | Subledger | Difference |
|---------|------------|-----------|------------|
| AR (1100) | $1,045,000 | $1,045,000 | $0 |
| AP (2000) | $745,000 | $745,000 | $0 |
| Inventory | $1,005,000 | $1,005,000 | $0 |

### 3. Variance Drill-Down

Material variances are traced to specific transactions:

> **Professional Fees +$100,000**
> - McKinsey & Company: $95,000 (Invoice MC-2026-0215)
> - ERP Implementation Phase 1 — Discovery & Planning
> - Board-approved January 15, 2026
> - See: [AP Subledger](data/subledger-ap-202602.md)

### 4. Audit Trail

Complete documentation chain:
1. Task assignment → TASKS.md
2. Journal entry → JE workpapers
3. Approval → HTML email
4. Posting → Trial balance
5. Reconciliation → Workpapers
6. Variance analysis → Subledger trace
7. Audit → SOX testing workpapers

---

## Using This Demo

### With Claude Code Desktop

1. Open the `finance/demo/` folder in Claude Code Desktop
2. Ask Claude to walk through the close process
3. Request specific analyses (e.g., "Explain the professional fees variance")
4. Ask Claude to create additional entries or documentation

### Example Prompts

- "Walk me through the February 2026 close process"
- "Why did professional fees increase by $100,000?"
- "Show me the approval workflow for journal entries over $250K"
- "Run variance analysis on COGS"
- "Prepare a SOX testing workpaper for the revenue recognition control"

---

## Extending the Demo

### Add More Periods

Copy the February structure for additional months:
- Update trial balance figures
- Create new subledger snapshots
- Generate new JE workpapers

### Add New Controls

Extend the SOX testing to cover:
- Revenue recognition controls
- Procure-to-pay controls
- IT general controls

### Add More Complexity

- Multi-entity consolidation
- Foreign currency transactions
- Lease accounting (ASC 842)
- Credit loss reserves (ASC 326)

---

## Related Plugin Components

This demo uses capabilities from:

- **[/journal-entry](../commands/journal-entry.md)** — JE preparation workflow
- **[/reconciliation](../commands/reconciliation.md)** — Account reconciliation
- **[/variance-analysis](../commands/variance-analysis.md)** — Flux analysis
- **[/sox-testing](../commands/sox-testing.md)** — Audit procedures
- **[journal-entry-prep skill](../skills/journal-entry-prep/)** — JE best practices
- **[close-management skill](../skills/close-management/)** — Close checklist
- **[variance-analysis skill](../skills/variance-analysis/)** — Analysis methodology
- **[audit-support skill](../skills/audit-support/)** — SOX 404 framework
