---
name: disk-dedup-agent
description: >
  Cross-device duplicate file finder for Mac + external drives (SSD, rclone remotes).
  Uses size-bucketing → partial MD5 → full MD5 to efficiently find exact duplicates
  across hundreds of thousands of files without stalling on .app bundles or node_modules.
  Generates report-only output by default. Safe deletion via interactive Trash workflow.
  Generates HTML dashboards, posts results to Notion, and appends to run_audit.jsonl.
  Activate when user says: "find duplicates", "dedup", "duplicate files",
  "clean up SSD", "find copies", "wasted space", or "remove duplicate files".
---

# Disk Dedup Agent Skill

## Quick Commands

```bash
# Run full scan now
make -C ~/.gemini/antigravity/scratch/dedup_reports run

# View results
make -C ~/.gemini/antigravity/scratch/dedup_reports latest
make -C ~/.gemini/antigravity/scratch/dedup_reports report    # HTML in browser
make -C ~/.gemini/antigravity/scratch/dedup_reports cross

# Safe interactive deletion
make -C ~/.gemini/antigravity/scratch/dedup_reports delete

# Schedule weekly
make -C ~/.gemini/antigravity/scratch/dedup_reports install-schedule
```

## Architecture

```
Phase 1  os.scandir() index (size + path)          ~30s / 500k files
Phase 2  Size-bucket — skip unique sizes            instant, cuts 90%+
Phase 3  Partial MD5 (64KB read per candidate)      fast I/O
Phase 4  Full MD5 on survivors only                 minimal reads
Phase 5  Write 3 report files + audit log           instant
```

## Complete File Map

| File | Path | Purpose |
|------|------|---------|
| Scanner | `dedup_reports/dedup_v4.py` | Core engine |
| Agent | `dedup_reports/dedup_agent.py` | Orchestrator wrapper, JSON output |
| Deleter | `dedup_reports/dedup_delete.sh` | Safe interactive Trash-based deletion |
| HTML | `dedup_reports/dedup_report_html.py` | Dark-mode HTML dashboard generator |
| Notifier | `dedup_reports/dedup_notify.py` | Post results to Notion |
| Launcher | `dedup_reports/launch_dedup.sh` | Auto-detect volumes + run |
| Makefile | `dedup_reports/Makefile` | All commands |
| Schedule | `~/Library/LaunchAgents/com.robertbailey.dedup.plist` | Weekly launchd |
| Skill | `~/.gemini/config/skills/disk-dedup-agent/SKILL.md` | This file |
| README | `dedup_reports/README.md` | Full docs |

All paths relative to: `~/.gemini/antigravity/scratch/`

## Default Scan Scope

**Mac (always included):**
- `~/Documents`, `~/Downloads`, `~/projects`, `~/docs`
- `~/Desktop` — excluded by default (289 GB); pass `--include-desktop` to override

**External (auto-detected):**
- `/Volumes/Extreme SSD` and any other mounted `/Volumes/*`
- Excludes: Preboot, Recovery, VM, Hardware, Macintosh HD

**Always skipped:**
- `node_modules`, `.git`, `.next`, `.venv`, `__pycache__`, `.npm`, `.yarn`
- `.app` bundles, `Cache/Caches`, `DerivedData`, `.Trash`, `.gemini/antigravity/brain`

## CLI Options

```bash
python3 dedup_v4.py                    # auto-detect all volumes
python3 dedup_v4.py --mac-only         # Mac only
python3 dedup_v4.py --include-desktop  # add ~/Desktop
python3 dedup_v4.py --dirs /path       # pass custom directories

python3 dedup_agent.py --json --audit  # JSON output + audit log

python3 dedup_report_html.py --open    # generate + open in browser

python3 dedup_notify.py --dry-run      # preview Notion payload
python3 dedup_notify.py                # post to Notion (needs NOTION_API_KEY)
```

## Safety Rules (Non-Negotiable)

1. **No auto-deletion** — scanner is always report-only
2. **Trash only** — `dedup_delete.sh` uses Finder Trash, never `rm`
3. **Protected paths** never touched:
   - `MASTER_VAULT`, `00_LITIGATION`, `RICO_Levas`
   - `01_Evidence_Raw_Originals`, `Evidence_Raw`
   - `.gemini/antigravity/brain`
4. **Audit trail** — all deletions logged to `deletion_log_*.txt` + `run_audit.jsonl`
5. **EDRM-safe** — consistent with litigation evidence handling rules

## Output Reports

| Report | Generated |
|--------|----------|
| `summary_TIMESTAMP.txt` | Always |
| `duplicates_TIMESTAMP.txt` | Always |
| `cross_device_TIMESTAMP.txt` | When external drive found |
| `dedup_report_TIMESTAMP.html` | Run `make report` |
| `deletion_log_TIMESTAMP.txt` | Only when files trashed |

## Agent Integration

```python
# Chairman Agent can call:
import subprocess, json

result = subprocess.run(
    ["python3", "/Users/robertbailey/.gemini/antigravity/scratch/dedup_reports/dedup_agent.py",
     "--json", "--audit"],
    capture_output=True, text=True
)
data = json.loads(result.stdout)
# data = {"total_files":522602, "duplicate_groups":..., "wasted_space":..., ...}
```

## Schedule

- **Installed**: `~/Library/LaunchAgents/com.robertbailey.dedup.plist`
- **Runs**: Every Sunday at 2:00 AM
- **Log**: `~/.gemini/antigravity/scratch/dedup_reports/dedup_cron.log`
- **Manage**: `make install-schedule` / `make uninstall-schedule` / `make status`
