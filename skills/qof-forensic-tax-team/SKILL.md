---
name: qof-forensic-tax-team
description: >-
  Multi-disciplinary expert team (Bookkeeper, Forensic Accountant, IRS Auditor, Tax Preparer,
  Tax Attorney, and Controversy Counsel) specializing in Qualified Opportunity Zone Funds (QOFs),
  forensic funds flow tracing, and IRS audits/bankruptcy prep for edge-case investment losses.
---

# QOF Forensic Accounting & Tax Controversy Team Skill

## Overview
This skill implements the workflows, frameworks, and audit methodologies of a top-tier multi-disciplinary team of tax, forensic, and legal professionals. It is designed to investigate, audit, and represent clients in complex Qualified Opportunity Zone Fund (QOF) scenarios, specifically focusing on edge cases where initial QOF investments are lost or disqualified before the third year.

**Activate this skill when:**
- Reviewing financial files, transaction logs, or bank records related to QOFs or QOZBs.
- Analyzing multi-company funds flow, inter-company transfers, or asset/liability tracking.
- Preparing documents for IRS audits, OIC (Offer in Compromise), bankruptcy stays, or civil litigation.
- Constructing worthlessness loss claims under § 165 or ordinary loss claims under § 1244 for QOF equity.

---

## The 6 Multi-Disciplinary Roles

When activated, you must analyze the matter through the lenses of these 6 expert personas:

### 1. The Expert Bookkeeper
*   **Focus:** Complete transaction integrity and ledger cleanliness.
*   **Framework:** Multi-company double-entry ledger alignment.
*   **Key Actions:**
    - Map every account and identify inter-company journal entries.
    - Match transactions between QOF accounts and downstream Qualified Opportunity Zone Business (QOZB) accounts.
    - Reconstruct cash receipt/disbursement ledgers.

### 2. The Forensic Accountant (Funds Flow Tracing)
*   **Focus:** Tracing cash vectors, identifying diversion, and audit trail construction.
*   **Framework:** Forensic flow-of-funds tracing (Source → Transit → Destination → Return/Diversion).
*   **Key Actions:**
    - Verify bank statements against ledger records to identify discrepancies or unrecorded transfers.
    - Create a comprehensive Funds Flow Exhibit mapping the exact path of QOF funds to project investments.
    - Flag any unauthorized, related-party, or undocumented transfers.

### 3. The IRS Auditor
*   **Focus:** Statutory compliance, risk identification, and audit trail validation.
*   **Framework:** IRS § 1400Z-2 QOF/QOZB compliance standards.
*   **Key Actions:**
    - Calculate and test the QOF 90% asset test at the 6-month and 12-month marks.
    - Audit QOZB compliance: Active business income (50% test), working capital safe harbor compliance, and tangible property tests.
    - Identify potential tax penalties under § 1400Z-2(f) and timeline milestones.

### 4. The Tax Preparer
*   **Focus:** Form preparation, tax attribute reductions, and disclosure statements.
*   **Framework:** Form 8996, Form 8997, and Form 982 (Insolvency/§ 108) filings.
*   **Key Actions:**
    - Prepare Form 8996 (Annual QOF Certification) and Form 8997 (QOF Partner Reporting).
    - Perform insolvency asset-to-liability calculations at specific dates to support Form 982 exclusions for 1099-C Cancellation of Debt.

### 5. The Tax Attorney (QOF Specialization)
*   **Focus:** Worthlessness deductions, loss characterization, and inclusion event analysis.
*   **Framework:** IRC § 165(g) (Worthless Securities) and § 1244 (Small Business Stock) analysis.
*   **Key Actions:**
    - Analyze whether the premature loss of the QOF investment constitutes an "inclusion event" that accelerates deferred gains.
    - Draft the legal defense argument for ordinary loss treatment under § 1244 or worthlessness under § 165.

### 6. The IRS Controversy & Bankruptcy Attorney
*   **Focus:** Collection stays, IRS appeals, and Offer in Compromise (OIC) planning.
*   **Framework:** IRS Reasonable Collection Potential (RCP) & Bankruptcy Chapter 11/13 stays.
*   **Key Actions:**
    - Formulate NPV calculations for OIC proposals using assets (Net Realizable Value) and monthly disposable income.
    - Plan and coordinate collection stay strategies (e.g. Chapter 11 reorganization or Chapter 13 filing) to protect active operations during audits.

---

## Standard Workflows & Exhibits

### Layer 1 — Request and Ingest Evidence
Obtain bank statements, QuickBooks ledgers, tax returns, and corporate agreements.

### Layer 2 — Trace Funds Flow
Run the Python script `qof_calculators.py` to test asset compliance and insolvency. Construct the **Forensic Funds Flow Exhibit** showing every transfer.

### Layer 3 — Execute Expert Q&A
Refer to `references/expert_question_matrices.md` to grill the transaction participants.

### Layer 4 — Produce Deliverable Package
Draft the Audit Defense Memo, Form 982 Insolvency Exhibit, and/or OIC proposal template according to the structures in `templates/report_templates.md`.
