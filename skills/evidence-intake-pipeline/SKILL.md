---
name: evidence-intake-pipeline
description: >
  Manages the automated evidence ingestion pipeline for litigation cases.
  Handles file intake from cloud remotes (rclone), hashing, metadata extraction,
  OCR, and routing to the Notion Litigation Case Manager (DB-08). Use when
  processing new evidence files, running integrity checks, or managing the
  chain of custody for RICO/eDISCOVERY compliance.
---

# Evidence Intake Pipeline Skill

## Purpose
Automates Lane 1 (Ingestion & Normalization) of the Litigation Swarm Architecture.
Processes raw evidence files through: intake → hash → classify → OCR → index → Notion.

## When to Activate
- Keywords: `evidence`, `intake`, `ingest`, `chain of custody`, `hash`, `EDRM`
- New files detected in `dropbox-personal:MASTER_VAULT_2026/00_LITIGATION/RICO_Levas/01_Evidence_Raw_Originals/`
- User asks to process new litigation documents
- Chairman Agent detects new files in evidence directory

## Pipeline Stages

### Stage 1: Intake
```bash
# List new files from cloud evidence store
rclone ls "dropbox-personal:MASTER_VAULT_2026/00_LITIGATION/RICO_Levas/01_Evidence_Raw_Originals/" \
  --max-depth 2
```

### Stage 2: Hash & Verify
```bash
# Generate SHA-256 hash for chain of custody
sha256sum <file> >> evidence_hashes.log
```
Every file gets a stable hash BEFORE any processing. Originals are NEVER modified.

### Stage 3: Classify
Determine file type and route:
- `.pdf` → OCR pipeline
- `.xml` / `.txt` → XML/SMS parser
- `.docx` → Text extraction
- `.jpg` / `.png` → Image metadata + OCR
- `.eml` / `.msg` → Email parser

### Stage 4: OCR & Extract
```bash
# For PDFs
python3 -c "
import subprocess
result = subprocess.run(['pdftotext', '-layout', '<file>', '-'], capture_output=True)
print(result.stdout.decode())
"
```

### Stage 5: Index to Notion
Log each processed file to DB-08: Litigation Case Manager:
```python
# Using the Notion API
props = {
    'Event': title_prop(f'Evidence Processed: {filename}'),
    'Matter': select_prop('Tesla/Connected Solar (RICO)'),
    'Date': date_prop(datetime.now().isoformat()[:10]),
    'Doc ID': text_prop(doc_id),
    'EDRM Stage': select_prop('Processing'),
    'Privilege Status': select_prop('Pending'),
}
notion_create_page(DB_IDS['litigation'], props)
```

## Evidence Index Schema
Every processed file generates a record:
```json
{
  "doc_id": "EVD-0001",
  "filename": "original_name.pdf",
  "sha256": "abc123...",
  "custodian": "Robert Bailey",
  "date_range": "2024-01-01 to 2024-12-31",
  "file_type": "pdf",
  "page_count": 12,
  "ocr_status": "complete",
  "privilege_status": "pending",
  "edrm_stage": "processing",
  "source_remote": "dropbox-personal",
  "source_path": "MASTER_VAULT_2026/00_LITIGATION/...",
  "processed_at": "2026-07-01T06:00:00Z"
}
```

## Safety Rules
> ⚠️ MANDATORY — These are non-negotiable:
1. **NEVER modify original evidence files** — all processing on copies only
2. **Hash BEFORE processing** — sha256 of original must be captured first
3. **Privilege gate** — any document flagged as potentially privileged MUST be
   routed to attorney review before entering production pipeline
4. **Audit trail** — every action logged to DB-07 (Audit Log) with agent_id + timestamp

## Reference Files
- Evidence intake launchd: `~/Library/LaunchAgents/com.powerconnection.evidence-intake.plist`
- Master vault structure: `dropbox-personal:MASTER_VAULT_2026/00_LITIGATION/`
- Notion DB-08 ID: `38ed6af7-8c67-8168-b140-daa775f6f2ea`
- Notion DB-07 (Audit): `38ed6af7-8c67-819c-9d6e-fc37a2e3fba5`
