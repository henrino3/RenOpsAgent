# RenOps: Agentic Renewal Operations Platform
## Technical Architecture & System Design

*Version 1.0 - January 4, 2026*

---

## 1. Executive Summary

RenOps is an AI-powered agentic system designed to automate the end-to-end renewal operations workflow for Medical Captive MGUs, Stop-Loss Carriers, and TPAs. The system transforms manual, error-prone spreadsheet workflows into a deterministic, auditable, multi-agent pipeline.

### Core Value Proposition
- **35x workload reduction** during renewal season
- **Deterministic outputs** ("1+1=2 always") for compliance
- **Human-in-the-Loop (HiL)** controls at critical decision points
- **Multi-agent architecture** enabling integration with external systems

---

## 2. Problem Statement

### Current State (Andrew's Pain)
| Metric | Before | Now | Impact |
|--------|--------|-----|--------|
| Spreadsheet creation | 2x/week | 35x/week | 17.5x increase |
| Lines per spreadsheet | 200 | 2,500 | 12.5x increase |
| Proposals per season | ~30 | 150 | 5x increase |
| Time per proposal | 1.5 hrs | 1.5 hrs | No efficiency gain |
| **Total hours** | ~45 hrs | **225 hrs** | Unsustainable |

### Root Causes
1. **Manual document ingestion** - PDFs, emails, DocuSign processed by humans
2. **Inconsistent outputs** - "3 people = 3 different outputs"
3. **Cross-contamination** - Wrong dollar in wrong column on revision 14
4. **No version control** - "Muddied" when multiple people touch same file
5. **No broker self-service** - Every change requires manual regeneration

---

## 3. System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              RENOPS PLATFORM                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌───────────┐ │
│  │ INPUT AGENT  │───▶│ PARSER AGENT │───▶│  DOCUMENT    │───▶│  OUTPUT   │ │
│  │              │    │              │    │    AGENT     │    │   AGENT   │ │
│  └──────────────┘    └──────────────┘    └──────────────┘    └───────────┘ │
│         │                   │                   │                   │       │
│         │                   │                   │                   │       │
│         ▼                   ▼                   ▼                   ▼       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    CANONICAL DATA MODEL (CDM)                        │   │
│  │  ┌─────────────┬─────────────┬─────────────┬─────────────────────┐  │   │
│  │  │ Opportunity │ Proposal    │ StopLoss    │ DerivedMetrics      │  │   │
│  │  │ Option      │ Lasers      │ Terms       │ Disclosures         │  │   │
│  │  │ Rates       │ EffectiveDts│             │                     │  │   │
│  │  └─────────────┴─────────────┴─────────────┴─────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│         │                   │                   │                   │       │
│         ▼                   ▼                   ▼                   ▼       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                   VALIDATION MODEL/ENGINE (VME)                      │   │
│  │  • Checklist rules: 18-item validation                              │   │
│  │  • Range checks, math checks, cross-doc precedence                  │   │
│  │  • SPD > PBM formulary > Sales spreadsheets                         │   │
│  │  • Deterministic, unit-tested, versioned                            │   │
│  │  • Human-friendly diffs before assembly                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│         │                                                               │   │
│         ▼                                                               │   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      ORCHESTRATOR AGENT                              │   │
│  │  • State machine: Ingested → Parsed → Validated → Assembled →       │   │
│  │                   Approved → Distributed → Archived                  │   │
│  │  • Manages transitions, retries, timeouts, dead letter queue        │   │
│  │  • Metrics & observability                                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│         │                                                               │   │
│         ▼                                                               │   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    HUMAN-IN-THE-LOOP (HiL) LAYER                     │   │
│  │  • UI panels for yellow/red cases                                   │   │
│  │  • Override requires reason code                                    │   │
│  │  • Every override logged to audit trail                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Agent Specifications

### 4.1 Input Agent

**Purpose:** Watch input sources, ingest artifacts, store securely, emit events

**Capabilities:**
| Function | Description |
|----------|-------------|
| Source Auth | OAuth, IMAP, API keys for email/upload endpoints |
| File Intake | PDF, XLSX, DocuSign, web uploads |
| Virus Scan | ClamAV or equivalent before processing |
| PII Tagging | Identify and tag PHI/PII fields |
| Object Store | Write raw artifacts to S3-compatible storage |
| Event Emit | `proposal.ingested` event to message bus |

**Inputs:**
- Email attachments (IMAP/Gmail API)
- Web upload endpoint (authenticated)
- DocuSign webhooks
- SFTP drops (legacy integration)

**Outputs:**
- Raw artifact stored in object store
- Metadata record in CDM (opportunity_id, source, timestamp)
- Event: `proposal.ingested`

**Linking Logic:**
- Uses deterministic keys: `employer_name + renewal_year + captive_cell`
- Links to existing Opportunity or creates new one

---

### 4.2 Parser Agent

**Purpose:** Extract structured data from raw artifacts, populate CDM

**Capabilities:**
| Function | Description |
|----------|-------------|
| Carrier Detection | Identify document source/carrier |
| Template Mapping | Map to known document templates |
| OCR | Tesseract/Amazon Textract for scanned docs |
| Confidence Thresholds | Flag low-confidence extractions for HiL |
| CDM Output | Structured JSON matching canonical schema |
| Event Emit | `proposal.parsed` event |

**Document Types Supported:**
- Summary Plan Description (SPD)
- Stop-Loss Quote Sheets
- Census Files (CSV/XLSX)
- PBM Formulary Documents
- Rate Cards
- Laser Letters

**Extraction Method:**
```
1. Classify document type (ML classifier)
2. Route to type-specific parser
3. Extract fields to intermediate JSON
4. Confidence score per field
5. If confidence < threshold → flag for HiL
6. Map to CDM entities
7. Emit event
```

**No LLM Hallucination:**
- Extraction is template-based + regex + ML classification
- NOT generative - we extract what's there, not what we think should be there
- Low-confidence fields are flagged, not guessed

---

### 4.3 Document Agent

**Purpose:** Assemble proposals from CDM data using deterministic templates

**Capabilities:**
| Function | Description |
|----------|-------------|
| CDM Consumption | Read validated data from CDM |
| Template Engine | Jinja2/similar for doc generation |
| VMD Validation | Validate before document creation |
| Package++ Creation | Generate proposal package (multiple docs) |
| Version Control | Every generation creates immutable version |
| Content Hash | SHA-256 hash for integrity verification |

**Template System:**
```
Templates/
├── proposals/
│   ├── standard_renewal.jinja
│   ├── new_business.jinja
│   └── amendment.jinja
├── components/
│   ├── rate_table.jinja
│   ├── laser_schedule.jinja
│   └── disclosure_block.jinja
└── styles/
    └── carrier_branding.css
```

**Determinism Guarantee:**
- Same CDM input → Same document output
- All calculations done in validation layer
- Template only does presentation, not computation
- Every output is reproducible from CDM snapshot

---

### 4.4 Output Agent

**Purpose:** Dispatch finalized documents, manage distribution, audit trail

**Capabilities:**
| Function | Description |
|----------|-------------|
| Email Dispatch | Templated body, S/MIME or TLS |
| Portal Publish | Upload to broker portal |
| Append-Only Ledger | Audit log per send with hash + recipient |
| Retirement | Mark superseded options, prevent wrong-dollar errors |

**Dispatch Modes:**
1. **Direct Email** - Send to broker with PDF attachment
2. **Portal Link** - Send notification with secure link
3. **Hybrid** - Email summary + portal for full package

**Supersession Logic:**
```
When new proposal version created:
1. Mark all previous versions as "superseded"
2. Update portal to show only current version
3. Archive superseded versions (accessible but flagged)
4. Log supersession event with reason
```

**Audit Trail Schema:**
```json
{
  "event_id": "uuid",
  "timestamp": "ISO8601",
  "action": "dispatched|viewed|downloaded|superseded",
  "document_hash": "sha256",
  "recipient": "email@broker.com",
  "opportunity_id": "uuid",
  "version": 14,
  "user_id": "uuid",
  "ip_address": "x.x.x.x"
}
```

---

### 4.5 Orchestrator Agent

**Purpose:** Manage state machine, coordinate agents, handle failures

**State Machine:**
```
┌──────────┐    ┌────────┐    ┌───────────┐    ┌───────────┐
│ INGESTED │───▶│ PARSED │───▶│ VALIDATED │───▶│ ASSEMBLED │
└──────────┘    └────────┘    └───────────┘    └───────────┘
                                                      │
                                                      ▼
┌──────────┐    ┌─────────────┐    ┌──────────┐    ┌──────────┐
│ ARCHIVED │◀───│ DISTRIBUTED │◀───│ APPROVED │◀───│  HiL     │
└──────────┘    └─────────────┘    └──────────┘    └──────────┘
```

**State Definitions:**
| State | Description | Next States |
|-------|-------------|-------------|
| INGESTED | Raw artifact received | PARSED, ERROR |
| PARSED | Structured data extracted | VALIDATED, HiL_REVIEW |
| VALIDATED | Passed all VME checks | ASSEMBLED, HiL_REVIEW |
| ASSEMBLED | Document package created | APPROVED, HiL_REVIEW |
| APPROVED | Human approved (if required) | DISTRIBUTED |
| DISTRIBUTED | Sent to broker/portal | ARCHIVED |
| ARCHIVED | Retention complete, ready for deletion | - |
| ERROR | Processing failed | HiL_REVIEW, RETRY |

**Retry Logic:**
- Exponential backoff: 1s, 2s, 4s, 8s, max 5 retries
- After max retries → Dead Letter Queue → HiL alert

**Timeout Rules:**
- Parser: 60s per document
- Validation: 30s
- Document generation: 120s
- HiL approval: 48 hours → escalation

---

### 4.6 Validation Model/Engine (VME)

**Purpose:** Enforce business rules, ensure compliance, deterministic checks

**Rule Categories:**

**1. Required Fields**
```yaml
opportunity:
  - employer_name: required
  - effective_date: required, format: date
  - renewal_date: required, format: date
  - captive_cell: required if is_captive
  
proposal:
  - specific_deductible: required, range: [10000, 500000]
  - aggregate_attachment: required, range: [100000, 5000000]
  - premium: required, positive
```

**2. Range Checks**
```yaml
ranges:
  specific_deductible:
    min: 10000
    max: 500000
    warning_threshold: 25000  # Flag if unusually low
    
  aggregate_factor:
    min: 0.8
    max: 1.5
    typical: [1.0, 1.25]
```

**3. Math Checks**
```yaml
calculations:
  - name: premium_per_employee
    formula: total_premium / covered_lives
    tolerance: 0.01
    
  - name: aggregate_corridor
    formula: aggregate_attachment / (covered_lives * 12 * pepm_claims)
    expected_range: [1.15, 1.35]
```

**4. Cross-Document Precedence**
```yaml
precedence:
  # Higher number = higher authority
  1: sales_spreadsheet
  2: pbm_formulary
  3: summary_plan_description
  
  # When conflicts exist:
  # - Use higher precedence value
  # - Log conflict in diff report
  # - Show human-friendly comparison
```

**5. Season Window Sanity**
```yaml
season_rules:
  - effective_date must be within renewal_season (defined per client)
  - renewal_date must be >= effective_date
  - quote_valid_until must be <= effective_date
```

**Output:**
```json
{
  "status": "PASS|WARN|FAIL",
  "rule_results": [
    {"rule": "required_fields", "status": "PASS", "details": null},
    {"rule": "range_check_specific", "status": "WARN", "details": "25k deductible below typical"},
    {"rule": "math_check_premium", "status": "PASS", "details": null}
  ],
  "diffs": [
    {"field": "network_name", "source_a": "SPD", "value_a": "Aetna PPO", "source_b": "Sales", "value_b": "Aetna HMO"}
  ],
  "human_friendly_summary": "..."
}
```

---

## 5. Canonical Data Model (CDM)

### Entity Relationship Diagram

```
┌─────────────────┐       ┌─────────────────┐
│   OPPORTUNITY   │       │     OPTION      │
├─────────────────┤       ├─────────────────┤
│ id (PK)         │───┐   │ id (PK)         │
│ employer_name   │   │   │ opportunity_id  │──┐
│ effective_date  │   │   │ option_number   │  │
│ renewal_date    │   └──▶│ deductible_type │  │
│ captive_cell    │       │ specific_ded    │  │
│ broker_id       │       │ aggregate_att   │  │
│ status          │       │ premium         │  │
│ created_at      │       │ is_selected     │  │
└─────────────────┘       └─────────────────┘  │
                                               │
┌─────────────────┐       ┌─────────────────┐  │
│    PROPOSAL     │       │     LASER       │  │
├─────────────────┤       ├─────────────────┤  │
│ id (PK)         │       │ id (PK)         │  │
│ option_id (FK)  │◀──────│ option_id (FK)  │◀─┘
│ version         │       │ claimant_id     │
│ content_hash    │       │ laser_amount    │
│ generated_at    │       │ condition       │
│ generated_by    │       │ effective_date  │
│ status          │       │ expiry_date     │
└─────────────────┘       └─────────────────┘

┌─────────────────┐       ┌─────────────────┐
│     RATES       │       │  DISCLOSURE     │
├─────────────────┤       ├─────────────────┤
│ id (PK)         │       │ id (PK)         │
│ option_id (FK)  │       │ opportunity_id  │
│ rate_type       │       │ disclosure_type │
│ rate_value      │       │ text            │
│ effective_from  │       │ requires_ack    │
│ effective_to    │       │ ack_received    │
└─────────────────┘       └─────────────────┘

┌─────────────────┐
│ DERIVED_METRICS │
├─────────────────┤
│ id (PK)         │
│ opportunity_id  │
│ metric_name     │
│ metric_value    │
│ calculated_at   │
│ formula_version │
└─────────────────┘
```

### Key Principles
1. **All writes are versioned** - No destructive updates
2. **No Excel in critical path** - CDM is the source of truth
3. **Immutable proposals** - New version = new record
4. **Derived metrics calculated, not stored** - Formula versioned, recalculated on demand

---

## 6. Human-in-the-Loop (HiL) Layer

### When HiL is Required

| Trigger | Severity | Timeout | Escalation |
|---------|----------|---------|------------|
| Low confidence extraction | Yellow | 24h | Senior analyst |
| VME rule failure | Red | 4h | Manager |
| Cross-doc conflict | Yellow | 24h | Senior analyst |
| Override request | Red | 4h | Compliance officer |
| New carrier/template | Yellow | 48h | Technical team |

### HiL UI Components

**1. Review Queue**
- Filterable by severity, age, type
- Assignable to team members
- SLA countdown timers

**2. Diff Viewer**
- Side-by-side document comparison
- Highlighted conflicts
- Source attribution

**3. Override Panel**
- Requires reason code (dropdown + free text)
- Requires digital signature
- Creates audit record

**4. Approval Workflow**
- One-click approve/reject
- Bulk actions for similar cases
- Comments for downstream agents

### Override Reason Codes
```yaml
override_reasons:
  - CARRIER_CONFIRMED: "Carrier confirmed value verbally/email"
  - LEGACY_EXCEPTION: "Grandfathered exception from prior year"
  - DATA_ENTRY_ERROR: "Source document had typo, corrected"
  - BUSINESS_DECISION: "Management approved exception"
  - SYSTEM_ERROR: "Parser extraction error, manual correction"
```

---

## 7. Integration Architecture

### External Agent Connections

```
                    ┌─────────────────────────────────┐
                    │         EXTERNAL SYSTEMS         │
                    └─────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ CARRIER APIs  │    │  BROKER CRM   │    │  REINSURER    │
│ (Connexure,   │    │  (Salesforce, │    │  SYSTEMS      │
│  ESLoffice)   │    │   HubSpot)    │    │               │
└───────────────┘    └───────────────┘    └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                              ▼
                    ┌─────────────────────────────────┐
                    │      INTEGRATION GATEWAY        │
                    │   (API Gateway + Message Bus)   │
                    └─────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ Carrier Agent │    │  CRM Agent    │    │ Reinsurer     │
│               │    │               │    │ Agent         │
│ - Quote sync  │    │ - Opp sync    │    │ - Treaty sync │
│ - Policy push │    │ - Activity    │    │ - Capacity    │
│ - Claims pull │    │   logging     │    │   check       │
└───────────────┘    └───────────────┘    └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                              ▼
                    ┌─────────────────────────────────┐
                    │       RENOPS CORE AGENTS        │
                    └─────────────────────────────────┘
```

### API Contracts

**Inbound Webhook (from external systems):**
```json
POST /api/v1/ingest
{
  "source": "carrier_api|broker_crm|email",
  "source_id": "external_reference",
  "artifact_type": "quote|census|spd",
  "payload": "base64_encoded_or_url",
  "metadata": {
    "employer": "Acme Corp",
    "effective_date": "2026-01-01"
  }
}
```

**Outbound Event (to external systems):**
```json
{
  "event_type": "proposal.distributed",
  "timestamp": "2026-01-04T12:00:00Z",
  "opportunity_id": "uuid",
  "proposal_id": "uuid",
  "version": 3,
  "recipient": "broker@email.com",
  "document_url": "https://portal.renops.io/...",
  "metadata": {
    "selected_option": 2,
    "premium": 125000
  }
}
```

### Agent-to-Agent Communication Protocol

**Message Format:**
```json
{
  "message_id": "uuid",
  "correlation_id": "uuid",  // Links related messages
  "source_agent": "input_agent",
  "target_agent": "parser_agent",
  "event_type": "proposal.ingested",
  "timestamp": "ISO8601",
  "payload": {
    "artifact_id": "uuid",
    "opportunity_id": "uuid",
    "artifact_location": "s3://bucket/path"
  },
  "metadata": {
    "retry_count": 0,
    "priority": "normal|high|urgent"
  }
}
```

**Event Types:**
| Event | Source | Consumers |
|-------|--------|-----------|
| `proposal.ingested` | Input Agent | Parser Agent, Orchestrator |
| `proposal.parsed` | Parser Agent | Validation Engine, Orchestrator |
| `proposal.validated` | VME | Document Agent, Orchestrator |
| `proposal.assembled` | Document Agent | Output Agent, Orchestrator |
| `proposal.distributed` | Output Agent | CRM Agent, Orchestrator |
| `hil.required` | Any Agent | HiL Service, Orchestrator |
| `hil.resolved` | HiL Service | Orchestrator |

---

## 8. Broker Portal

### Features

**1. Opportunity Dashboard**
- List of active renewals
- Status indicators (draft, pending, ready)
- Days until effective date countdown

**2. Option Comparison View**
- Side-by-side option comparison
- Key metrics highlighted
- Variance from prior year

**3. Selection Workflow**
```
┌─────────────────────────────────────────────────────────┐
│  SELECT YOUR OPTION                                      │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐            │
│  │ Option 1  │  │ Option 2  │  │ Option 3  │            │
│  │           │  │           │  │           │            │
│  │ $25K Spec │  │ $50K Spec │  │ $75K Spec │            │
│  │ $125K Agg │  │ $125K Agg │  │ $125K Agg │            │
│  │           │  │           │  │           │            │
│  │ $152,000  │  │ $128,000  │  │ $115,000  │            │
│  │           │  │           │  │           │            │
│  │ [SELECT]  │  │ [SELECT]  │  │ [SELECT]  │            │
│  └───────────┘  └───────────┘  └───────────┘            │
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Once selected:                                   │    │
│  │ • PDF generated automatically                   │    │
│  │ • Delivered to your email + client's email      │    │
│  │ • Legacy copy retained for 45 days              │    │
│  │ • Other options archived                        │    │
│  └─────────────────────────────────────────────────┘    │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

**4. Document Download**
- Individual PDFs
- Full package ZIP
- Print-optimized view

**5. Change Request**
- Request modifications
- Automatic routing to ops team
- Revision tracking

---

## 9. Compliance & Security

### HIPAA Compliance

| Requirement | Implementation |
|-------------|----------------|
| Access Controls | RBAC, MFA required |
| Encryption at Rest | AES-256 |
| Encryption in Transit | TLS 1.3 |
| Audit Logging | Immutable, timestamped |
| Minimum Necessary | Role-based data access |
| BAA | Required with all vendors |

### SOC 2 Type II Controls

| Trust Principle | Controls |
|-----------------|----------|
| Security | Firewall, IDS, vulnerability scanning |
| Availability | 99.9% SLA, multi-AZ deployment |
| Processing Integrity | Input validation, checksums |
| Confidentiality | Encryption, access controls |
| Privacy | Data minimization, retention policies |

### Data Retention & Deletion

```yaml
retention_policy:
  proposals:
    active: until_renewal_complete
    archived: 45_days_post_distribution
    deletion: automatic_after_45_days
    
  audit_logs:
    retention: 7_years
    deletion: manual_only
    
  pii_fields:
    anonymization: at_45_day_mark
    hard_delete: at_90_day_mark
```

---

## 10. Technology Stack

### Recommended Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Agents** | Python + FastAPI | ML ecosystem, async support |
| **Message Bus** | Apache Kafka / AWS SQS | Durability, ordering |
| **Database** | PostgreSQL | ACID, JSON support, mature |
| **Object Store** | S3-compatible | Documents, artifacts |
| **Document Gen** | WeasyPrint / Puppeteer | PDF from HTML/CSS |
| **OCR** | Amazon Textract / Tesseract | Accuracy, cost tradeoff |
| **Frontend** | Next.js | SSR, React ecosystem |
| **Auth** | Auth0 / Clerk | SSO, MFA out of box |
| **Infra** | AWS / GCP | HIPAA BAA available |
| **Monitoring** | Datadog / OpenTelemetry | Distributed tracing |

### Deployment Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    PRODUCTION VPC                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │                 PUBLIC SUBNET                     │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │   │
│  │  │   ALB    │  │   WAF    │  │CloudFront│       │   │
│  │  └──────────┘  └──────────┘  └──────────┘       │   │
│  └──────────────────────────────────────────────────┘   │
│                         │                                │
│  ┌──────────────────────────────────────────────────┐   │
│  │                PRIVATE SUBNET                     │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │   │
│  │  │ ECS/EKS  │  │  Kafka   │  │   RDS    │       │   │
│  │  │ (Agents) │  │          │  │(Postgres)│       │   │
│  │  └──────────┘  └──────────┘  └──────────┘       │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │   │
│  │  │   S3     │  │  Redis   │  │ElasticSrch│      │   │
│  │  │(Objects) │  │ (Cache)  │  │ (Logs)   │       │   │
│  │  └──────────┘  └──────────┘  └──────────┘       │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 11. Metrics & Observability

### Key Performance Indicators (KPIs)

| Metric | Target | Measurement |
|--------|--------|-------------|
| Document ingestion time | < 30s | P95 latency |
| Parse accuracy | > 99% | Manual QA sample |
| Validation pass rate | > 90% first-pass | Before HiL |
| Document generation time | < 60s | P95 latency |
| Broker portal load time | < 2s | P95 latency |
| End-to-end cycle time | < 24h | Ingestion to distribution |
| HiL resolution time | < 4h | P95 for red cases |

### Dashboards

**1. Operations Dashboard**
- Pipeline health
- Queue depths
- Error rates
- SLA compliance

**2. Agent Dashboard**
- Per-agent throughput
- Latency percentiles
- Error breakdown
- Retry rates

**3. Business Dashboard**
- Proposals processed
- Revenue processed
- Broker satisfaction
- Time savings vs. manual

---

## 12. Implementation Notes

### MVP Scope (V0)
Focus: Document ingestion + checklist validation + gap report

**In Scope:**
- Input Agent (email + upload)
- Parser Agent (3-5 common document types)
- Basic VME (required fields + range checks)
- Simple HiL queue (web UI)
- Gap report generation (not full proposal)

**Out of Scope for MVP:**
- Full proposal generation
- Broker portal
- Carrier integrations
- Complex VME rules

### V1 Additions
- Document Agent (proposal generation)
- Version control
- Full VME rule set
- Audit logging

### V2 Additions
- Broker portal
- Option selection workflow
- Auto-delivery
- PDF generation

### V3 Additions
- External agent integrations
- CRM sync
- Carrier API connections
- Advanced analytics

---

*End of Technical Specification*
