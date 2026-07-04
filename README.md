# Agent Skills — Power Connection AI

[![skills.sh](https://skills.sh/b/powerconnection-ai/agent-skills)](https://skills.sh/powerconnection-ai/agent-skills)

A collection of specialized AI agent skills built for legal, financial, energy, and executive workflows. Built by [Robert Bailey](https://powerconnection.ai) and the Power Connection AI team.

## Install a skill

```bash
npx skills add powerconnection-ai/agent-skills/<skill-name>
```

## Available Skills

### ⚖️ Legal & Litigation

| Skill | Description |
|---|---|
| `litigation-swarm-orchestrator` | End-to-end litigation pipeline: ingest → normalize → review → analyze → draft → package. EDRM/Sedona-compliant with mandatory citation format. |
| `evidence-intake-pipeline` | EDRM-compliant evidence ingestion with SHA-256 chain of custody, rclone multi-cloud intake, OCR, and Notion case manager sync. |
| `forensic-matter-review` | Deep forensic review of legal documents with structured fact extraction, contradiction detection, and impeachment candidate identification. |

### 💰 Finance & Tax

| Skill | Description |
|---|---|
| `pe-transaction-dossier` | Private equity-style transaction dossiers, deal tombstones, relationship maps, and investment histories in LP/IC presentation format. |
| `qof-forensic-tax-team` | Multi-disciplinary expert team for QOF/QOZ funds: forensic accounting, IRS audit prep, Forms 8996/8997/1065, controversy counsel. |

### ⚡ Energy & Deals

| Skill | Description |
|---|---|
| `energy-deal-packager` | Full deal packaging: ERCOT proforma, lender packages, deal memos, capital raise decks for energy projects. |
| `ercot-market-intelligence` | ERCOT battery dispatch, 4CP exposure, RTC+B pricing, nodal analysis, and interconnection queue intelligence. |

### 📣 Executive & Marketing

| Skill | Description |
|---|---|
| `expert-pr-social` | World-class PR, LinkedIn, X/Twitter, press releases, op-eds, and founder brand content using PE narrative framing. |
| `expert-prd` | Product Requirements Documents, roadmaps, and feature specs in the style of Stripe, Linear, Notion, and Figma PMs. |

### 🛠️ DevOps & Utilities

| Skill | Description |
|---|---|
| `disk-dedup-agent` | Cross-device deduplication using SHA-256 + ssdeep fuzzy matching across 15 rclone remotes. Weekly schedule with launchd. |

---

## Format

All skills follow the [skills.sh](https://skills.sh) standard: a `SKILL.md` file with YAML frontmatter (`name`, `description`) and markdown instructions.

## Security

These skills run with agent-level permissions. Review before installing. Report issues to [security.vercel.com](https://security.vercel.com).

## License

MIT — free to use, fork, and adapt.
