---
name: energy-deal-packager
description: >-
  Unified deal-packaging workflow for the Kaufman/Rockwall cold storage + battery
  + solar project and Power Connection.AI energy deals. Combines ERCOT financial
  model (proforma, sensitivity), PE transaction dossier (lender memo, tombstone,
  relationship map), QOF tax structuring, and Power Connection platform context
  into a single, investor/lender-ready package. Activate when user says "package
  the deal", "prepare for lenders", "capital raise package", "investor deck for
  the battery project", "ERCOT proforma", or "deal memo". Automatically
  co-activates ercot-market-intelligence, ercot-energy-project-financial-model,
  pe-transaction-dossier, qof-forensic-tax-team, and power-connection-platform.
triggers:
  - package the deal
  - deal package
  - lender package
  - capital raise package
  - investor deck battery
  - ERCOT proforma
  - deal memo
  - energy deal memo
  - Kaufman Rockwall deal
  - battery solar package
  - energy project financing
  - CES deal package
  - connected energy deal
  - energy capital raise
  - lender memo energy
  - battery storage financing
  - solar battery investor
  - QOF energy
  - QOZ energy project
---

# Energy Deal Packager

## Overview

This skill orchestrates the full deal-packaging workflow for energy projects,
starting with the **Kaufman/Rockwall Flagship Asset** and extending to all
Power Connection.AI deal flow. It combines quantitative ERCOT financial modeling
with institutional-grade PE narrative and QOF tax structuring.

**Flagship Asset:**
- **Location:** Kaufman/Rockwall County, Texas (ERCOT Houston Hub + NHH node)
- **Asset:** 35,000 sq ft VFD cold storage + 3MW/3MWh LFP battery + solar
- **Structure:** QOZ/QOF eligible
- **Platform:** connectedenergy.ai (operations), powerconnection.ai (deal sourcing)

---

## Package Components

### Component 1: ERCOT Revenue Proforma

Activates: `ercot-market-intelligence` + `ercot-energy-project-financial-model`

**Output: `ercot_proforma_{date}.xlsx` / `.md`**

| Revenue Stream | Model Inputs | Output |
|---------------|-------------|--------|
| Real-Time Energy Arbitrage | RTC+B co-optimization, nodal prices | $/MWh spreads, annual MWh |
| Ancillary Services | RRS/ECRS/NSRS capacity bids | $/MW-hr by product |
| 4CP Peak Avoidance | Monthly Coincident Peak load reduction | $/kW avoided demand charge |
| Scarcity Revenue (ASDC) | ORDC shadow price events | Probability-weighted $/event |
| VFD CLR Dispatch Credit | Cold storage VFD as Controllable Load | CLR registration revenue |

**Sensitivity Scenarios (Required):**
- Base: Historical 2023-2024 ERCOT nodal prices
- Upside: High scarcity / 2021-type event probability weighted
- Downside: Flat/oversupplied market, no scarcity events

---

### Component 2: Project Financial Model

Activates: `ercot-energy-project-financial-model`

**Output: `financial_model_{date}.xlsx`**

| Section | Contents |
|---------|----------|
| Capital Stack | Equity, senior debt, subordinated debt, QOF equity |
| Development Budget | Equipment, installation, interconnection, soft costs |
| Operating Budget | O&M, insurance, monitoring, QSE fees |
| Tax Analysis | ITC (30% base + adders), MACRS, QOZ deferral/exclusion |
| Returns | IRR, equity multiple, DSCR, payback period |
| Exit Scenarios | Sale to utility, platform roll-up, recapitalization |

---

### Component 3: PE-Style Transaction Dossier

Activates: `pe-transaction-dossier`

**Output: `deal_dossier_{asset_name}_{date}.md`**

```
DEAL TOMBSTONE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Asset:          Kaufman/Rockwall Cold Storage + Energy Storage
Type:           Hybrid Load + Generation | QOZ/QOF Eligible
Capacity:       3MW / 3MWh LFP Battery | VFD Cold Storage CLR
Market:         ERCOT (Houston Hub, NHH node)
Sponsor:        Power Connection AI / connectedenergy.ai
Operator:       Robert "Robbie" Bailey, Founder
Capital Target: [TBD based on capital stack model]
QOF Structure:  Yes — Kaufman County QOZ tract
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Dossier Sections:**
1. Executive Summary (3 paragraphs, LP/IC-ready)
2. Market Thesis (ERCOT opportunity, energy transition context)
3. Asset Description (technical specs, interconnection status)
4. Revenue Model (proforma summary, scenario table)
5. Capital Stack (sources and uses, returns by tranche)
6. Sponsor Track Record (Robert Bailey operating history)
7. Risk Factors + Mitigants
8. QOF Tax Benefits Analysis (IRS qualification criteria, deferral schedule)
9. Relationship Map (lenders, equity partners, advisors, operators)
10. Next Steps + Contact

---

### Component 4: QOF Tax Structuring Brief

Activates: `qof-forensic-tax-team`

**Output: `qof_tax_brief_{date}.md`**

| Item | Analysis Required |
|------|-----------------|
| QOZ Tract Qualification | Confirm Kaufman County census tract(s) |
| QOF Entity Structure | LLC vs. Corporation QOF; timing requirements |
| 180-Day Investment Rule | Capital gains → QOF → 180-day clock |
| Step-Up Basis (10-year) | 10% exclusion at year 5, additional at year 7 |
| Permanent Exclusion | Post-2026 tax reform implications |
| ITC Interaction | QOF + 30% ITC + MACRS stacking analysis |
| Recapture Risk | QOF compliance requirements, ongoing tests |
| Forensic Funds Flow | Trace capital from gains event → QOF → asset |

---

### Component 5: Power Connection Platform Context

Activates: `power-connection-platform`

**Output: Deal sourcing + platform framing narrative**

- How this asset was sourced through powerconnection.ai deal flow
- Broker/supplier/customer matching context
- Platform deal pipeline position (term sheet stage, due diligence, closing)
- Recurring deal template for similar assets

---

## Workflow Sequence

```
1. INPUT GATHERING
   ├── Asset specs (location, capacity, technology)
   ├── Capital target + preferred structure (debt/equity/QOF mix)
   ├── Target counterparties (lenders, equity investors, strategic partners)
   └── Timeline (close date, operational date)

2. QUANTITATIVE RUN (Parallel)
   ├── ERCOT Revenue Proforma → 3 scenarios
   ├── Financial Model → IRR/DSCR/returns by tranche
   └── QOF Tax Analysis → net benefit to equity investors

3. NARRATIVE CONSTRUCTION
   ├── Deal tombstone (1 page)
   ├── Executive summary (3 paragraphs)
   ├── Full dossier (10 sections)
   └── Relationship map + contact sheet

4. PACKAGE ASSEMBLY
   ├── PDF export ready (formatted)
   ├── Data room index (Dropbox structure)
   └── Follow-up email template per counterparty type

5. QA CHECK (citation_verifier equivalent)
   └── Every financial figure traced to model assumption
       Every market claim cited to ERCOT data source
```

---

## Output File Structure

```
deal_packages/{asset_name}_{YYYY-MM}/
├── 01_Deal_Dossier.pdf
├── 02_ERCOT_Proforma.xlsx
├── 03_Financial_Model.xlsx
├── 04_QOF_Tax_Brief.pdf
├── 05_Relationship_Map.pdf
├── 06_Data_Room_Index.md
└── 07_Follow_Up_Templates/
    ├── lender_intro.md
    ├── equity_investor.md
    └── strategic_partner.md
```

**Vault Location:** `dropbox-personal:MASTER_VAULT_2026/01_COMPANIES/PowerConnection/deals/`

---

## Security & Compliance

- All financial model assumptions explicitly documented (no hidden inputs)
- QOF tax analysis flagged as: "Consult qualified tax counsel before reliance"
- Capital structure recommendations flagged as: "Not securities advice — refer to registered BD"
- Provenance log: every figure → source → date retrieved
