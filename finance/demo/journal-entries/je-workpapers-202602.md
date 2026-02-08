# Journal Entry Workpapers — February 2026

**Company:** Acme Manufacturing Corp  
**Period:** February 2026  
**Prepared by:** Accounting Team  
**Close Date:** March 5, 2026  

---

## JE-001: Payroll Accrual

**Entry Type:** Payroll  
**Amount:** $47,250  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| Component | Calculation | Amount |
|-----------|-------------|--------|
| Salaries (3 days) | ($219,000 monthly ÷ 20 days) × 3 | $32,850 |
| Benefits (pro-rata) | $31,500 × 3/20 | $4,725 |
| Payroll Taxes | $17,250 × 3/20 | $2,588 |
| Bonus Accrual (incremental) | Per plan terms | $7,087 |
| **Total** | | **$47,250** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6000 | Salaries & Wages | $15,300 | | G&A | 3 days accrual |
| 2 | 6010 | Salaries - Sales | $7,800 | | Sales | 3 days accrual |
| 3 | 6020 | Salaries - R&D | $9,750 | | R&D | 3 days accrual |
| 4 | 6100 | Employee Benefits | $4,725 | | G&A | Pro-rata benefits |
| 5 | 6110 | Payroll Taxes | $2,588 | | G&A | Employer taxes |
| 6 | 6000 | Bonus Expense | $7,087 | | G&A | Q1 incremental |
| 7 | 2100 | Accrued Payroll | | $32,850 | | Salary accrual |
| 8 | 2110 | Accrued Benefits | | $4,725 | | Benefits accrual |
| 9 | 2120 | Accrued Payroll Taxes | | $2,588 | | Tax accrual |
| 10 | 2100 | Accrued Bonus | | $7,087 | | Bonus accrual |
| | | **Total** | **$47,250** | **$47,250** | | |

**Auto-Reverse:** Yes - March 1, 2026  
**Supporting Documentation:** Payroll register, benefits summary, bonus plan  

---

## JE-002: AP Accrual - Goods Received

**Entry Type:** AP Accrual  
**Amount:** $38,500  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| PO # | Vendor | Description | Received Date | Amount |
|------|--------|-------------|---------------|--------|
| PO-2026-0095 | Sterling Components | Steel sheets | 02/26/2026 | $18,500 |
| PO-2026-0098 | Apex Raw Materials | Aluminum | 02/27/2026 | $12,000 |
| PO-2026-0101 | Industrial Supply | MRO supplies | 02/28/2026 | $8,000 |
| | | **Total** | | **$38,500** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 1200 | Inventory - Raw Materials | $30,500 | | Operations | GRNI accrual |
| 2 | 6900 | Office Supplies | $8,000 | | G&A | MRO accrual |
| 3 | 2000 | Accounts Payable | | $38,500 | | GRNI liability |
| | | **Total** | **$38,500** | **$38,500** | | |

**Auto-Reverse:** Yes - March 1, 2026  
**Supporting Documentation:** PO receipts, receiving reports  

---

## JE-003: Freight Expense Accrual

**Entry Type:** AP Accrual  
**Amount:** $8,500  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| Shipment | Carrier | Description | Est. Amount |
|----------|---------|-------------|-------------|
| SHP-2026-0892 | FastFreight | Inbound - in transit 2/28 | $4,200 |
| SHP-2026-0895 | Pacific Shipping | Outbound - delivered 2/27 | $3,100 |
| Various | Multiple | Small parcel estimates | $1,200 |
| | | **Total** | **$8,500** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6920 | Freight & Shipping | $8,500 | | Operations | Feb freight accrual |
| 2 | 2200 | Accrued Expenses | | $8,500 | | Freight liability |
| | | **Total** | **$8,500** | **$8,500** | | |

**Auto-Reverse:** Yes - March 1, 2026  
**Supporting Documentation:** Shipment log, carrier estimates  

---

## JE-004: Depreciation - All Assets

**Entry Type:** Fixed Assets  
**Amount:** $19,792  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation (from Fixed Asset Register)

| Asset Class | Monthly Depreciation |
|-------------|---------------------|
| Machinery | $9,570 |
| Vehicles | $4,307 |
| Furniture | $1,569 |
| Computer Equipment | $4,917 |
| **Total** | **$20,363** |

*Note: $571 timing adjustment applied to match prior month methodology*

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6500 | Depreciation Expense | $19,792 | | Various | Feb depreciation |
| 2 | 1450 | Accum Depr - Machinery | | $10,417 | | Machinery |
| 3 | 1460 | Accum Depr - Vehicles | | $4,750 | | Vehicles |
| 4 | 1470 | Accum Depr - Furniture | | $1,042 | | Furniture |
| 5 | 1480 | Accum Depr - Computer | | $3,583 | | Computer equip |
| | | **Total** | **$19,792** | **$19,792** | | |

**Auto-Reverse:** No  
**Supporting Documentation:** Fixed asset register, depreciation schedule  

---

## JE-005: Prepaid Amortization

**Entry Type:** Prepaid  
**Amount:** $17,000  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| Prepaid Item | Annual Amount | Monthly Amort | Remaining Balance |
|--------------|---------------|---------------|-------------------|
| Insurance - General Liability | $72,000 | $6,000 | $42,000 |
| Software Licenses | $36,000 | $3,000 | $33,000 |
| Prepaid Rent | $96,000 | $8,000 | $64,000 |
| **Total** | | **$17,000** | **$139,000** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6400 | Insurance Expense | $6,000 | | G&A | Monthly amort |
| 2 | 6800 | Software & Subscriptions | $3,000 | | IT | Monthly amort |
| 3 | 6200 | Rent Expense | $8,000 | | G&A | Monthly amort |
| 4 | 1300 | Prepaid Insurance | | $6,000 | | Amortization |
| 5 | 1310 | Prepaid Software | | $3,000 | | Amortization |
| 6 | 1320 | Prepaid Rent | | $8,000 | | Amortization |
| | | **Total** | **$17,000** | **$17,000** | | |

**Auto-Reverse:** No  
**Supporting Documentation:** Prepaid amortization schedule  

---

## JE-006: Amortization - Patents

**Entry Type:** Intangibles  
**Amount:** $2,500  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| Intangible Asset | Cost | Useful Life | Monthly Amort |
|------------------|------|-------------|---------------|
| Patents | $150,000 | 60 months | $2,500 |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6510 | Amortization Expense | $2,500 | | R&D | Patent amort |
| 2 | 1510 | Accum Amort - Patents | | $2,500 | | Monthly amort |
| | | **Total** | **$2,500** | **$2,500** | | |

**Auto-Reverse:** No  
**Supporting Documentation:** Intangible asset register  

---

## JE-007: Professional Fees Accrual

**Entry Type:** Non-recurring Manual  
**Amount:** $95,000  
**Threshold:** $50K-$250K → **Controller Approval Required**  
**Status:** ✓ Approved by Controller  

### Calculation

| Vendor | Project | Feb Services | Amount |
|--------|---------|--------------|--------|
| McKinsey & Company | ERP Implementation Phase 1 | Discovery & Planning | $95,000 |

**Project Details:**
- Total Contract Value: $450,000
- Project Duration: 6 months (Feb - Jul 2026)
- Board Approval: January 15, 2026
- SOW Reference: MC-SOW-2026-001

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6300 | Professional Fees | $95,000 | | G&A | McKinsey ERP Phase 1 |
| 2 | 2000 | Accounts Payable | | $95,000 | | McKinsey Feb invoice |
| | | **Total** | **$95,000** | **$95,000** | | |

**Auto-Reverse:** No  
**Supporting Documentation:** Contract, SOW, invoice MC-2026-0215, Board approval  

---

## JE-008: Bonus Accrual

**Entry Type:** Payroll  
**Amount:** $42,000  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| Bonus Pool | Q1 Target | Monthly Accrual | Feb (Month 2) |
|------------|-----------|-----------------|---------------|
| Management | $75,000 | $25,000 | $25,000 |
| Staff | $51,000 | $17,000 | $17,000 |
| **Total** | **$126,000** | **$42,000** | **$42,000** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6000 | Salaries & Wages | $25,000 | | G&A | Mgmt bonus accrual |
| 2 | 6000 | Salaries & Wages | $17,000 | | Various | Staff bonus accrual |
| 3 | 2100 | Accrued Payroll | | $42,000 | | Q1 bonus liability |
| | | **Total** | **$42,000** | **$42,000** | | |

**Auto-Reverse:** No (true-up at quarter end)  
**Supporting Documentation:** Bonus plan, performance metrics  

---

## JE-009: Revenue Recognition - Deferred

**Entry Type:** Revenue  
**Amount:** $24,000  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| Customer | Contract | Deferred Balance | Feb Recognition |
|----------|----------|------------------|-----------------|
| TechFlow Industries | Annual Support | $45,000 | $12,000 |
| Meridian Systems | Software License | $30,000 | $7,500 |
| Atlas Manufacturing | Maintenance | $14,500 | $4,500 |
| **Total** | | | **$24,000** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 2300 | Deferred Revenue | $24,000 | | | Feb recognition |
| 2 | 4200 | Service Revenue | | $24,000 | Services | Support/maintenance |
| | | **Total** | **$24,000** | **$24,000** | | |

**Auto-Reverse:** No  
**Supporting Documentation:** Revenue schedule, customer contracts  

---

## JE-010: Utilities Accrual

**Entry Type:** AP Accrual  
**Amount:** $4,200  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6210 | Utilities | $4,200 | | G&A | Feb estimate |
| 2 | 2200 | Accrued Expenses | | $4,200 | | Utilities accrual |
| | | **Total** | **$4,200** | **$4,200** | | |

**Auto-Reverse:** Yes - March 1, 2026  

---

## JE-011: Marketing Campaign Accrual

**Entry Type:** AP Accrual  
**Amount:** $12,000  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6700 | Marketing & Advertising | $12,000 | | Marketing | Digital campaign |
| 2 | 2000 | Accounts Payable | | $12,000 | | Marketing Partners |
| | | **Total** | **$12,000** | **$12,000** | | |

**Auto-Reverse:** No  
**Supporting Documentation:** Campaign report, vendor agreement  

---

## JE-012: Miscellaneous Accruals

**Entry Type:** AP Accrual  
**Amount:** $3,500  
**Threshold:** <$50K → Accounting Manager  
**Status:** ✓ Approved  

### Calculation

| Item | Amount |
|------|--------|
| Legal retainer (Feb portion) | $1,500 |
| Software subscriptions | $1,200 |
| Other minor accruals | $800 |
| **Total** | **$3,500** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6310 | Legal Fees | $1,500 | | Legal | Retainer accrual |
| 2 | 6800 | Software & Subscriptions | $1,200 | | IT | Subscription accrual |
| 3 | 7200 | Miscellaneous Expense | $800 | | G&A | Misc accrual |
| 4 | 2200 | Accrued Expenses | | $3,500 | | Misc liability |
| | | **Total** | **$3,500** | **$3,500** | | |

**Auto-Reverse:** Yes - March 1, 2026  

---

## JE-013: Intercompany Allocation

**Entry Type:** Intercompany  
**Amount:** $285,000  
**Threshold:** >$250K → **CFO Approval Required**  
**Status:** ✓ Approved by CFO  

### Calculation

| Allocation Type | Basis | Amount |
|-----------------|-------|--------|
| Corporate overhead | Revenue % | $125,000 |
| Shared IT services | Headcount | $85,000 |
| Centralized procurement | Spend % | $45,000 |
| Legal/compliance | Fixed | $30,000 |
| **Total** | | **$285,000** |

### Journal Entry

| Line | Account Code | Account Name | Debit | Credit | Department | Memo |
|------|-------------|--------------|-------|--------|------------|------|
| 1 | 6000 | Salaries & Wages | $65,000 | | G&A | Corp OH allocation |
| 2 | 6300 | Professional Fees | $60,000 | | G&A | Corp services |
| 3 | 6800 | Software & Subscriptions | $85,000 | | IT | Shared IT |
| 4 | 5200 | COGS - Overhead | $45,000 | | Operations | Procurement |
| 5 | 6310 | Legal Fees | $30,000 | | Legal | Compliance |
| 6 | 2500 | Intercompany Payable | | $285,000 | | Parent allocation |
| | | **Total** | **$285,000** | **$285,000** | | |

**Auto-Reverse:** No  
**Supporting Documentation:** Allocation methodology, transfer pricing documentation  

---

## Summary of Journal Entries

| JE # | Description | Amount | Approver | Status |
|------|-------------|--------|----------|--------|
| JE-001 | Payroll Accrual | $47,250 | Accounting Manager | ✓ |
| JE-002 | AP Accrual - GRNI | $38,500 | Accounting Manager | ✓ |
| JE-003 | Freight Accrual | $8,500 | Accounting Manager | ✓ |
| JE-004 | Depreciation | $19,792 | Accounting Manager | ✓ |
| JE-005 | Prepaid Amortization | $17,000 | Accounting Manager | ✓ |
| JE-006 | Patent Amortization | $2,500 | Accounting Manager | ✓ |
| JE-007 | Professional Fees | $95,000 | **Controller** | ✓ |
| JE-008 | Bonus Accrual | $42,000 | Accounting Manager | ✓ |
| JE-009 | Revenue Recognition | $24,000 | Accounting Manager | ✓ |
| JE-010 | Utilities Accrual | $4,200 | Accounting Manager | ✓ |
| JE-011 | Marketing Accrual | $12,000 | Accounting Manager | ✓ |
| JE-012 | Misc Accruals | $3,500 | Accounting Manager | ✓ |
| JE-013 | Intercompany | $285,000 | **CFO** | ✓ |
| **Total** | | **$599,242** | | |
