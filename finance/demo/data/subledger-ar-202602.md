# Accounts Receivable Aging — February 2026

**Company:** Acme Manufacturing Corp  
**As of:** February 28, 2026  
**Prepared by:** AR Team  
**GL Account:** 1100 - Accounts Receivable  

## Summary

| Aging Bucket | Amount | % of Total |
|--------------|--------|------------|
| Current (0-30 days) | $628,500 | 60.1% |
| 31-60 days | $245,000 | 23.4% |
| 61-90 days | $112,500 | 10.8% |
| Over 90 days | $59,000 | 5.6% |
| **Total AR** | **$1,045,000** | **100.0%** |

**GL Balance (1100):** $1,045,000  
**Subledger Total:** $1,045,000  
**Difference:** $0 ✓  

---

## Customer Detail

| Customer ID | Customer Name | Current | 31-60 | 61-90 | Over 90 | Total | Credit Limit | Notes |
|-------------|---------------|---------|-------|-------|---------|-------|--------------|-------|
| C001 | TechFlow Industries | $185,000 | $45,000 | $0 | $0 | $230,000 | $300,000 | Good standing |
| C002 | Meridian Systems | $125,000 | $62,500 | $0 | $0 | $187,500 | $250,000 | Good standing |
| C003 | Quantum Dynamics | $78,500 | $35,000 | $42,500 | $0 | $156,000 | $200,000 | Partial dispute on 61-90 |
| C004 | Atlas Manufacturing | $65,000 | $28,500 | $0 | $0 | $93,500 | $150,000 | Good standing |
| C005 | Pinnacle Corp | $52,000 | $24,000 | $18,000 | $12,000 | $106,000 | $125,000 | Payment plan in place |
| C006 | Vertex Solutions | $48,000 | $22,500 | $0 | $0 | $70,500 | $100,000 | Good standing |
| C007 | Orion Enterprises | $35,000 | $15,000 | $25,000 | $22,000 | $97,000 | $120,000 | Collections - escalated |
| C008 | Nexus Technologies | $22,000 | $8,500 | $15,000 | $18,000 | $63,500 | $80,000 | Dispute - quality issue |
| C009 | Summit Industries | $12,000 | $4,000 | $12,000 | $7,000 | $35,000 | $50,000 | Small customer - slow pay |
| C010 | Horizon Group | $6,000 | $0 | $0 | $0 | $6,000 | $25,000 | New customer |
| | **TOTAL** | **$628,500** | **$245,000** | **$112,500** | **$59,000** | **$1,045,000** | | |

---

## Allowance for Doubtful Accounts Analysis

| Category | Amount | Reserve % | Reserve Amount |
|----------|--------|-----------|----------------|
| Current | $628,500 | 0.5% | $3,143 |
| 31-60 days | $245,000 | 2.0% | $4,900 |
| 61-90 days | $112,500 | 10.0% | $11,250 |
| Over 90 days | $59,000 | 12.2% | $7,207 |
| **Total** | **$1,045,000** | | **$26,500** |

**GL Balance (1150):** $26,500  
**Calculated Reserve:** $26,500  
**Difference:** $0 ✓  

---

## Invoice Detail — Over 90 Days

| Customer | Invoice # | Invoice Date | Due Date | Amount | Days Outstanding | Status |
|----------|-----------|--------------|----------|--------|------------------|--------|
| Pinnacle Corp | INV-2024-1892 | 10/15/2025 | 11/14/2025 | $12,000 | 106 | Payment plan - $3K/month |
| Orion Enterprises | INV-2024-1756 | 09/28/2025 | 10/28/2025 | $22,000 | 123 | Collections agency |
| Nexus Technologies | INV-2024-1845 | 10/05/2025 | 11/04/2025 | $18,000 | 116 | Quality dispute - legal review |
| Summit Industries | INV-2024-1801 | 10/01/2025 | 10/31/2025 | $7,000 | 120 | Final demand sent |
| **Total Over 90** | | | | **$59,000** | | |

---

## Collection Actions Required

| Customer | Amount | Action | Owner | Due Date |
|----------|--------|--------|-------|----------|
| Orion Enterprises | $22,000 | Collections agency follow-up | AR Manager | 3/5/2026 |
| Nexus Technologies | $18,000 | Legal review of dispute | Legal | 3/10/2026 |
| Pinnacle Corp | $12,000 | Monitor payment plan | AR Specialist | Monthly |
| Summit Industries | $7,000 | Final demand - write-off review | Controller | 3/15/2026 |

---

## Month-Over-Month Comparison

| Metric | January 2026 | February 2026 | Change |
|--------|--------------|---------------|--------|
| Total AR | $892,500 | $1,045,000 | $152,500 |
| Current % | 62.5% | 60.1% | (2.4%) |
| Over 90 days | $48,000 | $59,000 | $11,000 |
| DSO | 38 days | 42 days | 4 days |

---

## Reconciliation Sign-off

| Step | Status | Completed By | Date |
|------|--------|--------------|------|
| Subledger agrees to GL | ☐ | | |
| Aging buckets verified | ☐ | | |
| Reserve calculation reviewed | ☐ | | |
| Collection actions documented | ☐ | | |
| Manager review | ☐ | | |
