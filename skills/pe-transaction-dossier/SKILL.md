---
name: pe-transaction-dossier
description: >
  Produces private equity-style transaction dossiers, deal tombstones, relationship
  maps, partner profiles, and comprehensive investment histories. Formats output
  as PE firms present deals to LPs, investment committees, and counterparties.
  Activates for any deal history, transaction dossier, relationship map, capital
  source analysis, or investor profile task.
---

# Private Equity Transaction Dossier Skill

## WHEN TO ACTIVATE
Activate when the user asks for ANY of:
- Transaction dossier or deal sheet
- Deal tombstone (one-page deal summary)
- Relationship map (partners, investors, counterparties)
- Investment history or portfolio overview
- Capital source / investor register
- Partner or co-investor profile
- Term sheet summary
- Fund performance summary (MOIC, IRR, DPI)
- LP report or investor update
- Board presentation deal section

---

## CORE FORMATS

### 1. DEAL TOMBSTONE (1 page)
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TRANSACTION NAME / COMPANY NAME
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TRANSACTION TYPE:  [Acquisition / Exit / Merger / Investment / Recapitalization]
CLOSE DATE:        [Month Year]
TRANSACTION VALUE: $[Amount]
EQUITY:            $[Amount]  ([%] of total)
DEBT:              $[Amount]  ([%] of total — lender: [name])
OUR ROLE:          [Lead Investor / Co-Investor / Advisor / Operator]
OWNERSHIP PRE:     [%]
OWNERSHIP POST:    [%] → exited at [%]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMPANY OVERVIEW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Sector:     [Industry]
Geography:  [State / Region]
Revenue:    $[Amount] at time of [acquisition / investment / exit]
EBITDA:     $[Amount]
Employees:  [Number]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TRANSACTION RATIONALE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[2–3 sentences: why this deal, what was the thesis]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OUTCOME / STATUS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Status:    [Exited / Current Hold / Distressed / In Litigation]
Return:    [MOIC: X.Xx | IRR: X% | Proceeds: $X]
Exit to:   [Acquirer name, if exited]
Notes:     [Any material items]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 2. FULL TRANSACTION DOSSIER (multi-page)
Sections:
1. **Executive Summary** — one-page tombstone
2. **Investment Thesis** — why the deal was done
3. **Company Overview** — business description, history, market position
4. **Transaction Structure** — equity/debt split, ownership, governance
5. **Key Parties** — buyer, seller, lenders, advisors
6. **Financial Summary** — revenue, EBITDA, balance sheet at close
7. **Value Creation Actions** — what was done post-close
8. **Exit / Outcome** — exit event, returns, buyer, status
9. **Key Risks / Issues** — honest assessment
10. **Documents on File** — what source documents exist

### 3. RELATIONSHIP MAP FORMAT
```
[Principal Name]
│
├── [Entity 1] — [Role] — [% ownership] — [Key transaction: $X, Year]
│   ├── [Sub-entity] — [Description]
│   └── [Partner/Counterparty] — [Relationship type]
│
├── [Entity 2] — [Role] — [Key transaction]
│
├── PARTNERS
│   ├── [Partner Name] — [Entity, role, % interest, status]
│   └── [Partner Name] — [Entity, role, % interest, status]
│
├── INVESTORS / LENDERS
│   ├── [Lender/Investor] — [Amount, type, status]
│   └── [Lender/Investor] — [Amount, type, status]
│
├── CUSTOMERS (KEY)
│   ├── [Customer] — [Revenue, relationship period, status]
│   └── [Customer] — [Revenue, relationship period, status]
│
└── ADVISORS
    ├── [Law Firm / CPA / Bank] — [Role]
    └── [Law Firm / CPA / Bank] — [Role]
```

### 4. PARTNER PROFILE FORMAT
```
NAME: [Full name]
RELATIONSHIP: [Partner / Co-Investor / Counterparty / Advisor / Adverse]
ENTITIES SHARED: [List of joint entities]
DEAL HISTORY:
  - [Deal name]: [RB role] / [Partner role] / [$amount] / [Outcome]
  - [Deal name]: [Same]
CURRENT STATUS: [Active partner / Settled / Adverse / Unknown]
SETTLEMENT AGREEMENTS: [Yes — obtain / No / Unknown]
CONTACT: [Phone / Email if known]
KEY RISKS: [Any flags — adverse, undisclosed interests, disputes]
NOTES: [Any additional context]
```

### 5. PORTFOLIO OVERVIEW TABLE
```
| Company | Sector | Role | Entry | Exit/Status | Entry $ | Return | Notes |
|---|---|---|---|---|---|---|---|
| [Name] | [Sector] | [Lead/Co] | [Year] | [Exited/Hold] | $[M] | [MOIC] | [Note] |
```

---

## DATA EXTRACTION PROTOCOL

When building a dossier from source documents:

1. **Read all available source files** — balance sheets, OIC packages, entity formation docs, bank records
2. **Extract the transaction spine:** What changed hands? Who paid whom? How much? When?
3. **Build the entity chain:** Track ownership from ultimate parent to operating subsidiary
4. **Identify all parties:** Name every person, entity, lender, advisor, and counterparty
5. **Flag all unknowns with [CONFIRM]:** Never invent figures — flag every gap
6. **Date everything:** Every fact must have a date or date range
7. **Quantify everything:** No vague language — "$X" not "a significant amount"
8. **Source every fact:** Note where each data point came from (balance sheet, bank statement, entity filing, interview)

---

## PE TERMINOLOGY REFERENCE

| Term | Definition |
|---|---|
| MOIC | Multiple on Invested Capital — total proceeds / total invested |
| IRR | Internal Rate of Return — annualized return accounting for timing |
| DPI | Distributions to Paid-In — cash returned / capital invested |
| TVPI | Total Value to Paid-In — (unrealized + realized) / invested |
| Entry | The date and price at which the investment was made |
| Exit | The date and price at which the investment was sold |
| GP | General Partner — the fund manager/operator |
| LP | Limited Partner — the capital investor |
| Vintage | The year a fund or investment was made |
| Tombstone | A one-page deal summary, often published publicly |
| Basis | The amount paid for an investment (cost basis) |
| Recapitalization | Refinancing an existing investment, often returning capital |
| Carve-out | Separation of a business unit from a larger entity |
| Roll-up | Acquisition strategy of consolidating fragmented industry |
| Waterfall | Distribution structure governing who gets paid and when |
| Promote | GP's carried interest above the preferred return |
| Preferred Return | Minimum return LPs must receive before GP participates |

---

## QUALITY CHECKLIST

- [ ] Every dollar amount has a source citation or [CONFIRM] flag
- [ ] Every party is identified by full legal name
- [ ] Dates are specific (month/year minimum)
- [ ] Ownership percentages are stated for each entity
- [ ] Exit events have buyer name and consideration
- [ ] All unknown items are flagged [CONFIRM FROM SOURCE]
- [ ] Risks and adverse relationships are documented, not hidden
- [ ] Documents on file are listed
