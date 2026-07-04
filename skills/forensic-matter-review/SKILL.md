---
name: forensic-matter-review
description: >-
  Structures and maintains a forensic financial review and civil RICO litigation
  package from verbal disclosures and document drops. Covers entity intake,
  directory provisioning, entity map maintenance, open-items tracking, chapter
  document generation, NDA tracking, conflict detection, and RICO litigation
  structuring. Activate whenever the user discloses an entity, person, or
  relationship in a legal/forensic context, or pastes a business structure
  narrative, contact directory, or RICO/litigation structure document.
---

# Forensic Matter Review

## Overview

This skill codifies the full forensic financial review and civil RICO litigation
structuring workflow. It converts raw disclosures — verbal statements, business
structure narratives, contact directories, and RICO dump documents — into a
structured, attorney-work-product review package maintained across sessions.

**Activate this skill when the user:**
- Discloses an entity, person, relationship, or date in a legal/forensic context
- Pastes a business structure narrative, entity overview table, or org chart
- Pastes a contact directory with names, phones, emails, or NDA status
- Pastes a RICO theory, predicate acts matrix, or litigation structure document
- Says "add X to the review," "log this," "record this entity," or similar

## Dependencies

No external skills required. All operations are local filesystem + agent
reasoning. Helper script uses Python stdlib only.

## Matter Configuration

On first activation for a new session, read the active matter config:

```bash
cat ~/.gemini/config/skills/forensic-matter-review/matter.conf
```

The config file contains:
```
BASE_DIR=/Users/robertbailey/Docs/baileyco-financial-review
MATTER_NAME=BaileyCo / Connected Solar Matter
ENTITY_MAP=00-index/ENTITY_MAP.md
TRACKER=00-index/OPEN_ITEMS_TRACKER.md
RICO_CHAPTER=00-index/RICO_COMPLAINT_CHAPTER.md
CONTACT_DIR=00-index/CONTACT_DIRECTORY_CHAPTER.md
CONFLICT_LOG=00-index/CONFLICT_LOG.md
```

If the config file does not exist, ask the user for the matter base directory
before proceeding. Write the config file once provided.

## Quick Start

```bash
# Provision a new entity directory
uv run ~/.gemini/config/skills/forensic-matter-review/scripts/forensic_review.py \
  provision-entity \
  --base-dir ~/Docs/baileyco-financial-review \
  --code tgb --name "TGB Crosswell" --type Partnership \
  --subfolders "entity-docs-formation,operating-agreements,k1-distributions,tax-returns,financial-statements,merger-into-newquest,rb-exit-consideration,rb-departure-records,rb-equity-25pct" \
  --output /tmp/provision_tgb.json

# Search the matter for any term
uv run ~/.gemini/config/skills/forensic-matter-review/scripts/forensic_review.py \
  search-matter \
  --base-dir ~/Docs/baileyco-financial-review \
  --terms "Spearman,Powell,Hardwick,Vikta" \
  --output /tmp/search_results.json

# Generate NDA status report
uv run ~/.gemini/config/skills/forensic-matter-review/scripts/forensic_review.py \
  nda-report \
  --contact-dir-file ~/Docs/baileyco-financial-review/00-index/CONTACT_DIRECTORY_CHAPTER.md \
  --output /tmp/nda_report.json
```

## The Five Workflow Layers

Execute these layers **in order** on every new input. Never skip a layer.

---

### Layer 1 — INTAKE & PARSE

Read the input and extract a structured list of:

| Extract | Examples |
|---|---|
| **Entities** | LLCs, LPs, corporations, DBAs, JVs |
| **Persons** | Names, roles, titles, email addresses, phones |
| **Relationships** | Partner %, ownership, JV %, employer/employee |
| **Dates** | Formation dates, engagement dates, predicate act dates |
| **NDA status** | Signed / sent / needs / complete / verify |
| **Data quality issues** | Placeholder dates, impossible date pairs, duplicates |

Flag immediately:
- Placeholder date pairs (e.g., `07/15/22 → 12/15/22` on many rows)
- Impossible dates (start after end)
- Epoch dates (`01/01/70` → treat as null)
- Duplicate names with spelling variants

---

### Layer 2 — ENTITY REGISTRATION

For each new entity or person extracted in Layer 1:

**Step 2a — Assign entity code** per the convention in
`references/entity_code_convention.md`. Check ENTITY_MAP.md for collisions
before assigning.

**Step 2b — Check for conflicts** with existing ENTITY_MAP.md entries:
- If the entity already exists with different data → **CONFLICT DETECTED**
- Auto-correct to the new/more specific information
- Run `conflict-log` subcommand to record the resolution
- Emit a prominent conflict alert block in your response:

```
⚠️ CONFLICT RESOLVED
Entity: [entity name]
Field: [field that changed]
Old value: [previous value]
New value: [corrected value]
Source: [source document]
```

**Step 2c — Append row to ENTITY_MAP.md** using this format:

```markdown
| `code` | Entity Full Name | Type | `folder/` | Notes including all key facts |
```

---

### Layer 3 — DIRECTORY PROVISIONING

For each new entity registered in Layer 2, provision its folder tree:

```bash
uv run ~/.gemini/config/skills/forensic-matter-review/scripts/forensic_review.py \
  provision-entity \
  --base-dir <BASE_DIR> \
  --code <CODE> --name "<NAME>" --type <TYPE> \
  --subfolders "<comma-separated subfolder list>" \
  --output /tmp/provision_<code>.json
```

Standard subfolder sets by entity type:

| Type | Standard Subfolders |
|---|---|
| LLC / LP / Corp | `entity-docs-formation,operating-agreement,tax-returns,financial-statements,bank-statements,k1-distributions` |
| Individual | `entity-docs,contact-info,agreements,correspondence` |
| JV | `entity-docs,jv-agreement,financials,nda` |
| Licensee / Dealer | `entity-docs,license-agreement,nda,correspondence` |
| Law Firm | `engagement-letter,invoices,correspondence,filed-documents` |
| Evidence Item | `originals,chain-of-custody,analysis` |

Add matter-specific subfolders as needed based on the entity's role in the
litigation (e.g., `rb-exit-consideration/`, `trade-secret-misappropriation/`,
`interference-records/`).

---

### Layer 4 — OPEN ITEMS TRACKER

For every document gap, unconfirmed fact, or pending action identified:

**Step 4a — Assign priority** per `references/priority_tier_guide.md`.

**Step 4b — Append to OPEN_ITEMS_TRACKER.md:**

```markdown
| [ID] | [🔴🔴/🔴/🟠/🟡] | [Item description — specific, actionable] | [Target source] | `[folder/path/]` | [IMMEDIATE/ASAP/60 days/90 days] | OPEN |
```

ID convention: `[ENTITY-CODE]-[NUMBER]` (e.g., `TGB-02`, `ACAD-01`, `RICO-C1`).

Mandatory open items for every newly registered entity:
- Formation documents (🔴🔴 for entities with equity claims)
- Operating agreement (🔴🔴 if establishes RB's equity or role)
- Tax returns / K-1s (🔴 always)
- Any NDA where status is unknown or not returned (🔴🔴 if with adverse party)

---

### Layer 5 — CHAPTER & STRUCTURE DOCUMENTS

**Trigger chapter generation when:**
- An entity cluster has ≥3 related entities OR ≥5 named relationships
- Input is a complete business structure narrative
- Input is a contact directory (→ CONTACT_DIRECTORY_CHAPTER.md)
- Input contains RICO/litigation structure (→ RICO_COMPLAINT_CHAPTER.md)

**Initialize a new chapter:**

```bash
uv run ~/.gemini/config/skills/forensic-matter-review/scripts/forensic_review.py \
  chapter-init \
  --name "<Subject Name>" \
  --type <entity|rico|contact-directory|timeline> \
  --output ~/Docs/<matter>/00-index/<NAME>_CHAPTER.md
```

Then populate the skeleton with content from the intake.

**RICO chapter auto-update rule:**
When any new actor, count, evidence item, or predicate act date is disclosed
in ANY input (even if the input is primarily a contact directory or business
narrative), automatically append it to the RICO_COMPLAINT_CHAPTER.md under
the appropriate section. Do not wait for explicit instruction.

**Every chapter document must include:**
```markdown
## Attorney Work Product — Internal Use Only
## Source: [source description] · [date]
## Owner: @Robert Bailey
```

---

## Neutral Language Standards

Read `references/neutral_language_guide.md` before writing any chapter or
tracker content. Key rules:

- ✅ "Predicate Act" — ❌ "crime"
- ✅ "Adverse Party" — ❌ "criminal," "fraudster"
- ✅ "Related-Party Activity" — ❌ "self-dealing"
- ✅ "Liquidity Event" — ❌ "cash out"
- ✅ "Potential Claim" / "Legal Matter" — ❌ "lawsuit" (until filed)
- ✅ "Establish" / "Corroborate" — ❌ "prove"
- Always: "Attorney Work Product — Internal Use Only — Do Not Distribute"

---

## Priority Tier Rules (Quick Reference)

Read `references/priority_tier_guide.md` for full rules.

| Tier | Symbol | Auto-trigger |
|---|---|---|
| Critical | 🔴🔴 | Equity docs · NDA with adverse party · Predicate act inflection docs · Formation docs for RICO entities |
| High | 🔴 | Predicate act corroboration · Litigation count support · Missing tax docs · "Robbie to sign" NDA |
| Medium | 🟠 | Corporate history gaps · Secondary relationships |
| Low | 🟡 | Public-record confirmations · Secondary financial records |

---

## Common Mistakes

1. **Skipping Layer 2 conflict check** — always check the existing entity map
   before writing a new entry. The same person often appears under different
   roles (e.g., "Mike Powell" as JV partner, Silver Spear EC, and Breakwater
   severance recipient — all the same person until confirmed otherwise).

2. **Using absolute folder names in tracker** — always use relative paths from
   the matter base directory (e.g., `55-tgb-crosswell/operating-agreements/`
   not the full absolute path).

3. **Skipping the RICO auto-update** — even if the user pastes a contact
   directory, check whether any person in it appears in the RICO spine
   (§III.B/C/D) and auto-append any new data to RICO_COMPLAINT_CHAPTER.md.

---

## Utility Scripts

See `scripts/forensic_review.py`. Run with:
```bash
uv run ~/.gemini/config/skills/forensic-matter-review/scripts/forensic_review.py --help
```

Subcommands: `provision-entity` · `search-matter` · `nda-report` ·
`conflict-log` · `chapter-init` · `dedup-scan`

---

## v2 Roadmap

- **notion-sync subcommand:** Pull entity data from Notion entity wikis
  (e.g., NetZero Leasing LLC wiki) into the local entity map automatically,
  using the Notion MCP server already installed in this environment.
