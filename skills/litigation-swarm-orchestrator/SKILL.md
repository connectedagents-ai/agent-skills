---
name: litigation-swarm-orchestrator
description: >-
  Single-activation orchestrator for the full 5-lane RICO and civil litigation
  agent swarm. Wires together: ingestion/normalization → privilege triage →
  case theory building → drafting → QA/citation verification. Applies to
  Connected Solar LLC et al. v. Tesla Inc. RICO case, LitForce platform, and
  any civil litigation matter. Activate when user says "run the litigation
  swarm", "process this evidence", "build the case theory", "draft the motion",
  "run LitForce", or uploads documents to the evidence pipeline. Always operates
  under attorney-review checkpoints — no privilege or production decisions
  without human approval.
triggers:
  - litigation swarm
  - run LitForce
  - process evidence
  - evidence pipeline
  - run the swarm
  - build case theory
  - RICO swarm
  - draft motion
  - Connected Solar v Tesla
  - Tesla RICO
  - privilege triage
  - predicate acts
  - evidence intake
  - eDISCOVERY pipeline
  - run litigation
  - litigation agent
---

# Litigation Swarm Orchestrator

## ⚠️ MANDATORY COMPLIANCE NOTICE

> All privilege calls, production decisions, and filing decisions require
> **attorney review and written approval**. AI agents are support tools only.
> No output constitutes legal advice. See AGENTS.md §9 for full protocol.

---

## Overview

This skill is the single activation point for the **5-Lane Litigation Swarm**
defined in the Power Connection AI litigation architecture. It sequences and
coordinates all specialist agents across the full eDISCOVERY → drafting pipeline.

**Active Matter (Default):** Connected Solar LLC et al. v. Tesla, Inc.  
**Evidence Vault:** `dropbox-personal:MASTER_VAULT_2026/00_LITIGATION/RICO_Levas/`  
**Compliance Framework:** ABA 1.1/1.6/5.3, EDRM, Sedona Principles, ISO 42001:2023

---

## Lane Architecture

```
LANE 1: Ingestion & Normalization
  collector → ocr_converter → dedup_threader → metadata_tagger

LANE 2: Review & Privilege  ⚠️ ATTORNEY APPROVAL REQUIRED
  privilege_triage → [ATTORNEY CHECKPOINT] → pii_detector → issue_tagger

LANE 3: Case Theory
  timeline_builder → entity_mapper → claim_mapper → contradiction_finder

LANE 4: Drafting
  depo_planner → motion_drafter → damages_modeler

LANE 5: QA & Safety (Non-negotiable)
  citation_verifier → red_team → eval_agent
```

---

## Activation Protocol

### Step 1 — Identify Invocation Type

| User Input | Lane to Activate | Entry Point |
|-----------|-----------------|-------------|
| "Process this document / evidence" | Lane 1 → 2 → 3 | `collector` |
| "Build the timeline" | Lane 3 | `timeline_builder` |
| "Map the entities" | Lane 3 | `entity_mapper` |
| "Check privilege" | Lane 2 | `privilege_triage` |
| "Draft the motion" | Lane 4 | `motion_drafter` |
| "Verify citations" | Lane 5 | `citation_verifier` |
| "Full run" / "Run the swarm" | All lanes in sequence | `collector` |

### Step 2 — Set Matter Context

```bash
# Confirm active matter
cat ~/.gemini/config/skills/forensic-matter-review/matter.conf

# Confirm evidence vault path
echo "Evidence: dropbox-personal:MASTER_VAULT_2026/00_LITIGATION/RICO_Levas/01_Evidence_Raw_Originals/"
```

### Step 3 — Execute Lane Sequence

#### LANE 1: Ingestion & Normalization

```
collector:
  - Assign stable EVD-XXXX ID to each document
  - Compute sha256 hash of originals (NEVER modify originals)
  - Log to evidence_index.json: {doc_id, hash, custodian, date, source, path}

ocr_converter:
  - PDF/image → extracted text (stored as separate file, original untouched)
  - Hash extracted text file separately

dedup_threader:
  - Identify exact duplicates (sha256 match) → mark as DUPLICATE, keep one
  - Reconstruct email threads from XML/EML: parent → replies sorted by timestamp
  - Output: deduplicated set + thread_map.json

metadata_tagger:
  - Per document: custodian, date_range, source_system, sensitivity_flag
  - Tag: {EVD-ID, custodian, date, source, sensitivity, thread_id if applicable}
```

#### LANE 2: Review & Privilege ⚠️

```
privilege_triage:
  - Flag: attorney names, "privileged", "attorney-client", "work product"
  - Output: privileged_candidates.json (PENDING attorney review)
  
  ⛔ ATTORNEY CHECKPOINT — STOP HERE ⛔
  Attorney marks each: privileged | not_privileged | needs_review
  Log: {doc_id, attorney_id, decision, timestamp, rationale}
  Only not_privileged documents proceed to Lane 3+

pii_detector:
  - Flag: SSN, DOB, financial account numbers, medical info
  - Output: proposed_redactions.json (not applied until attorney approves)

issue_tagger:
  - Apply issue codes from cases/Tesla/issue_matrix.json
  - Output: {doc_id, issue_codes[], confidence, rationale}
```

#### LANE 3: Case Theory

```
timeline_builder:
  - Input: facts.jsonl + Lane 2 approved documents
  - Output: timeline.json → {date, event, participants[], source_citations[]}
  - Minimum 2 independent citation sources per event

entity_mapper:
  - Build: people, orgs, roles, relationships, communication graph
  - Output: entity_map.json + communication_graph.json

claim_mapper:
  - Map RICO elements → supporting evidence, contradicting evidence, gaps
  - Output: issue_matrix.json → {element, supporting[], contradicting[], gaps[]}

contradiction_finder:
  - Flag conflicts between documents, statements, or timeline events
  - Output: contradictions.json → {doc_A, doc_B, conflict_description, impeachment_value}
```

#### LANE 4: Drafting

```
depo_planner:
  - Per witness: bio, key docs, impeachment candidates, depo outline
  - Output: witness_packets/{witness_name}/depo_outline.md

motion_drafter:
  - Input: issue_matrix.json + timeline.json + approved evidence
  - Output: draft_bundle/{motion_name}.md + citation_map.json
  - EVERY assertion must link to {doc_id, page, line, excerpt}

damages_modeler:
  - Input: financial evidence from Lane 2 approved docs
  - Output: damages_scenarios.json with explicit assumptions per scenario
```

#### LANE 5: QA & Safety (Non-Negotiable)

```
citation_verifier:
  - Reject any sentence without {doc_id, page, line} citation
  - Verify every cited doc_id exists in evidence_index.json
  - Flag: broken citations, circular references, missing excerpts

red_team:
  - Check for: hallucinations, privilege leaks, overclaiming, bias
  - Output: red_team_report.json → {finding, severity, affected_output}

eval_agent:
  - Precision/recall on issue tagging vs. manual review sample
  - Citation validity rate
  - Output: eval_report.json
```

---

## Required Output Artifacts (Every Full Run)

| Artifact | Location | Description |
|----------|----------|-------------|
| `evidence_index.json` | `02_Evidence_Processed/` | Hashes, metadata, access controls |
| `facts.jsonl` | `09_Timeline_Summaries/` | Atomic facts with citation/confidence/reviewer_status |
| `timeline.json` | `09_Timeline_Summaries/` | Events with participants + source citations |
| `issue_matrix.json` | `09_Timeline_Summaries/` | Elements → supporting/contradicting evidence |
| `witness_packets/` | `08_Witnesses_Exhibits/` | Per-witness bio, docs, depo outline |
| `draft_bundle/` | `06_Pleadings_Motions/` | Motions + citation map |
| `run_audit.jsonl` | `02_Evidence_Processed/` | Append-only provenance log |

---

## Mandatory Citation Format

Every claim output MUST include:
```json
{
  "claim": "Levas received $42,000 on 2024-03-15",
  "citations": [{"doc_id": "EVD-0042", "page": 3, "line": "15-18", "excerpt": "..."}],
  "confidence": 0.91,
  "reviewer": null,
  "status": "pending_attorney_review"
}
```

---

## Cross-Skill Activation

This skill automatically co-activates:
- `forensic-matter-review` — for entity intake and matter structure
- `us-legal-document-reviewer` — for document-level legal analysis
- `pe-transaction-dossier` — for financial evidence packaging
- `recursive-improvement` — logs patterns after each run

---

## Security & Chain of Custody

- Evidence originals: **NEVER modified** — all processing on copies
- Every agent action logged: `{timestamp, agent_id, input_hashes, output_hashes, model_version}`
- sha256 hash verified BEFORE and AFTER processing on all communications evidence
- `run_audit.jsonl`: orchestrator owns it; agents append-only, never overwrite
