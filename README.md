# RenOps Agent

**Agentic Renewal Operations Platform for Medical Captive MGUs**

[![Architecture Diagram](https://img.shields.io/badge/View-Architecture%20Diagram-blue)](https://henrino3.github.io/RenOpsAgent/)

---

## Overview

RenOps is an AI-powered multi-agent system designed to automate end-to-end renewal operations for Medical Captive MGUs, Stop-Loss Carriers, and TPAs.

### The Problem

| Metric | Before | Now |
|--------|--------|-----|
| Spreadsheet creation | 2x/week | 35x/week |
| Proposals per season | ~30 | 150 |
| Total hours | ~45 hrs | **225 hrs** |

**Root causes:**
- Manual document ingestion from email/PDFs
- Inconsistent outputs ("3 people = 3 different outputs")
- Cross-contamination errors on revision 14
- No version control
- No broker self-service

### The Solution

A multi-agent architecture that transforms manual workflows into deterministic, auditable pipelines:

```
Input Agent → Parser Agent → Document Agent → Output Agent
                    ↓
           Canonical Data Model (CDM)
                    ↓
         Validation Model/Engine (VME)
                    ↓
            Orchestrator Agent
                    ↓
          Human-in-the-Loop (HiL)
```

---

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture Diagram](https://henrino3.github.io/RenOpsAgent/) | Interactive visual diagram |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Full technical specification |
| [ROADMAP.md](./ROADMAP.md) | Product roadmap & timeline |
| [RESEARCH.md](./RESEARCH.md) | Market research & competitive analysis |

---

## Key Features

### Multi-Agent System
- **Input Agent** - Email/upload ingestion, PII tagging, virus scan
- **Parser Agent** - ML + rules extraction, confidence scoring
- **Document Agent** - Deterministic template-based generation
- **Output Agent** - Dispatch, audit trail, supersession logic
- **Orchestrator Agent** - State machine, retries, dead letter queue

### Canonical Data Model
- Opportunity, Option, Proposal, Laser, Rates, Disclosures
- All writes versioned
- No Excel in critical path
- Immutable proposals

### Validation Engine
- 18-item checklist validation
- Range checks, math checks
- Cross-document precedence (SPD > PBM > Sales)
- Deterministic, unit-tested rules

### Human-in-the-Loop
- Yellow/Red case escalation
- Override with reason codes
- Full audit trail

---

## Roadmap

| Phase | Timeline | Deliverables |
|-------|----------|--------------|
| V0: MVP | Jan-Feb 2026 | Ingestion + validation + gap report |
| V1: Core | Mar-May 2026 | Full CDM + document generation |
| V2: Portal | Jun-Aug 2026 | Broker portal + pilot |
| V3: Scale | Sep-Nov 2026 | Integrations + GA launch |

**GA Target: October 31, 2026**

---

## Market Context

- **67%** of US workers in self-funded plans (record high)
- **35x** increase in renewal workload for MGUs
- Gap in market: No AI-native solution for medical captive workflows
- Main incumbent: Connexure (traditional enterprise software)

---

## Tech Stack (Recommended)

| Layer | Technology |
|-------|------------|
| Agents | Python + FastAPI |
| Message Bus | Kafka / AWS SQS |
| Database | PostgreSQL |
| Object Store | S3-compatible |
| Document Gen | WeasyPrint / Puppeteer |
| Frontend | Next.js |
| Auth | Auth0 / Clerk |

---

## License

Proprietary - Soteria AI

---

*Built with 🔮 by Ada*
