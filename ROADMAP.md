# RenOps Product Roadmap
## Medical Captive Renewal Operations Platform

*Version 1.0 - January 4, 2026*

---

## Strategic Timeline

```
2026 Q1          Q2              Q3              Q4              2027 Q1
  │               │               │               │               │
  ▼               ▼               ▼               ▼               ▼
┌───────┐     ┌───────┐      ┌───────┐      ┌───────┐      ┌───────┐
│  V0   │────▶│  V1   │─────▶│  V2   │─────▶│  V3   │─────▶│  V4   │
│ MVP   │     │ Core  │      │Portal │      │Scale  │      │ Next  │
└───────┘     └───────┘      └───────┘      └───────┘      └───────┘
   │              │               │               │               │
   │              │               │               │               │
 Alpha         Beta          Pilot w/        GA Launch       Enterprise
 Build        Testing        Andrew          (Oct '26)        Features
```

---

## Phase 0: MVP Foundation (Jan - Feb 2026)

### Goal
Prove the core value proposition: AI-powered document ingestion that accurately extracts data and validates against business rules.

### Deliverables

| Deliverable | Description | Owner | Due |
|-------------|-------------|-------|-----|
| Input Agent v0 | Email ingestion + web upload | Eng | Jan 31 |
| Parser Agent v0 | 3 document types (SPD, Quote Sheet, Census) | Eng | Feb 15 |
| VME v0 | Required fields + range checks | Eng | Feb 21 |
| HiL Queue v0 | Basic web UI for review | Eng | Feb 28 |
| Gap Report | PDF showing missing/invalid data | Eng | Feb 28 |

### Success Criteria
- [ ] Parse 3 document types with >95% field accuracy
- [ ] Process 10 sample documents end-to-end
- [ ] Generate gap report in <2 minutes
- [ ] HiL queue functional for flagged items

### Tech Stack Decisions
- [ ] Select cloud provider (AWS vs GCP)
- [ ] Select message bus (Kafka vs SQS)
- [ ] Select document OCR (Textract vs Tesseract)
- [ ] Database: PostgreSQL (decided)

### Team Required
- 1 Full-stack Engineer (Lead)
- 1 ML/Document Processing Engineer
- 0.5 Product Manager

---

## Phase 1: Core Engine (Mar - May 2026)

### Goal
Build the complete document processing pipeline with deterministic proposal generation.

### Deliverables

| Deliverable | Description | Owner | Due |
|-------------|-------------|-------|-----|
| Parser Agent v1 | All 6 document types | Eng | Mar 15 |
| CDM v1 | Full canonical data model | Eng | Mar 31 |
| VME v1 | 18-item checklist, math checks, precedence | Eng | Apr 15 |
| Document Agent v0 | Template-based proposal generation | Eng | Apr 30 |
| Orchestrator v0 | State machine, event routing | Eng | May 15 |
| Version Control | Immutable versions, content hashing | Eng | May 31 |

### New Document Types
1. Summary Plan Description (SPD) - already in v0
2. Stop-Loss Quote Sheet - already in v0
3. Census File - already in v0
4. PBM Formulary Documents - NEW
5. Rate Cards - NEW
6. Laser Letters - NEW

### VME Rules to Implement
```
Phase 1 Rules:
├── Required Fields (18 items)
├── Range Checks
│   ├── Specific deductible: $10K - $500K
│   ├── Aggregate attachment: $100K - $5M
│   └── Premium: positive, reasonable per-employee
├── Math Checks
│   ├── Premium per employee calculation
│   ├── Aggregate corridor validation
│   └── Laser amount totals
├── Cross-Document Precedence
│   ├── SPD > PBM > Sales spreadsheet
│   └── Conflict detection and logging
└── Season Window Validation
```

### Success Criteria
- [ ] Parse all 6 document types with >98% accuracy
- [ ] VME catches 100% of known error patterns
- [ ] Generate proposal from CDM in <60 seconds
- [ ] Version history accessible for any proposal
- [ ] Process 50+ documents in beta testing

### Team Required
- 2 Full-stack Engineers
- 1 ML/Document Processing Engineer
- 1 Product Manager

---

## Phase 2: Broker Portal (Jun - Aug 2026)

### Goal
Enable broker self-service for option selection and automatic delivery.

### Deliverables

| Deliverable | Description | Owner | Due |
|-------------|-------------|-------|-----|
| Output Agent v0 | Email dispatch, PDF generation | Eng | Jun 15 |
| Broker Portal v0 | Auth, dashboard, option view | Eng | Jul 15 |
| Selection Workflow | One-click select, auto-generate | Eng | Jul 31 |
| Auto-Delivery | Email + portal distribution | Eng | Aug 15 |
| Legacy Storage | 45-day retention, auto-delete | Eng | Aug 31 |

### Portal Features

**Phase 2a (Jun-Jul):**
- Secure login (SSO support)
- Opportunity dashboard
- Option comparison view
- Document download (PDF)

**Phase 2b (Aug):**
- Selection workflow
- One-click PDF generation
- Auto-email to broker + client
- Supersession logic (archive non-selected)

### Andrew Pilot

**Target:** Andrew's medical captive MGU

**Pilot Scope:**
- 5-10 renewal opportunities
- Full end-to-end workflow
- Weekly feedback sessions
- Bug fixes prioritized

**Pilot Timeline:**
| Week | Activity |
|------|----------|
| Aug 1-7 | Environment setup, training |
| Aug 8-14 | First 2 opportunities |
| Aug 15-21 | Process 3-5 more opportunities |
| Aug 22-31 | Full production use, feedback |

### Success Criteria
- [ ] Broker can select option in <5 clicks
- [ ] PDF generated in <30 seconds
- [ ] Delivery confirmed within 1 minute
- [ ] Andrew processes 10 renewals through system
- [ ] Time savings >50% vs. manual process

### Team Required
- 2 Full-stack Engineers
- 1 Frontend Engineer
- 1 Product Manager
- 0.5 Designer

---

## Phase 3: Scale & Integration (Sep - Nov 2026)

### Goal
Prepare for GA launch, integrate with external systems, handle increased volume.

### Deliverables

| Deliverable | Description | Owner | Due |
|-------------|-------------|-------|-----|
| Integration Gateway | API gateway for external systems | Eng | Sep 15 |
| CRM Agent | Salesforce/HubSpot sync | Eng | Sep 30 |
| Carrier Agent v0 | Basic carrier API integration | Eng | Oct 15 |
| Performance Tuning | Handle 100+ concurrent renewals | Eng | Oct 31 |
| SOC 2 Prep | Controls documentation, audit prep | Ops | Nov 15 |
| GA Launch | Public availability | All | Oct 31 |

### Integration Priorities

**Tier 1 (Sep-Oct):**
1. Salesforce CRM sync
2. Email (Gmail/O365) native integration
3. DocuSign webhook integration

**Tier 2 (Nov+):**
1. Connexure API (if available)
2. Carrier quote APIs
3. Reinsurer systems

### GA Launch Checklist
- [ ] SOC 2 Type I complete
- [ ] HIPAA BAA in place
- [ ] 99.9% uptime SLA defined
- [ ] Support documentation
- [ ] Pricing finalized
- [ ] 3+ pilot customers validated
- [ ] Sales collateral ready

### Success Criteria
- [ ] Process 100+ renewals in October
- [ ] <1% error rate requiring manual intervention
- [ ] CRM sync working for 2+ customers
- [ ] SOC 2 Type I report issued
- [ ] 3 paying customers

### Team Required
- 3 Full-stack Engineers
- 1 DevOps/Infrastructure Engineer
- 1 Product Manager
- 0.5 Customer Success

---

## Phase 4: Enterprise Features (2027 Q1)

### Goal
Enterprise-ready features for larger MGUs and carriers.

### Planned Features

**Multi-Tenancy:**
- Isolated data per customer
- Custom branding
- Role-based access per organization

**Advanced Analytics:**
- Renewal trends dashboard
- Broker performance metrics
- Claims data integration

**Carrier Integrations:**
- Direct quote submission
- Real-time pricing
- Policy binding

**Compliance:**
- SOC 2 Type II
- HITRUST certification path
- Advanced audit reporting

---

## Resource Plan

### Headcount by Phase

| Role | V0 | V1 | V2 | V3 | V4 |
|------|----|----|----|----|-----|
| Full-stack Eng | 1 | 2 | 2 | 3 | 4 |
| ML Eng | 1 | 1 | 0.5 | 0.5 | 1 |
| Frontend Eng | 0 | 0 | 1 | 1 | 1 |
| DevOps | 0 | 0.5 | 0.5 | 1 | 1 |
| Product | 0.5 | 1 | 1 | 1 | 1 |
| Design | 0 | 0.5 | 0.5 | 0.5 | 0.5 |
| Customer Success | 0 | 0 | 0 | 0.5 | 1 |
| **Total** | **2.5** | **5** | **5.5** | **7.5** | **9.5** |

### Budget Estimate (First Year)

| Category | Q1 | Q2 | Q3 | Q4 | Total |
|----------|-----|-----|-----|-----|-------|
| Engineering | $75K | $150K | $165K | $200K | $590K |
| Infrastructure | $5K | $10K | $20K | $30K | $65K |
| Tools/Services | $5K | $10K | $15K | $20K | $50K |
| Compliance | $0 | $10K | $30K | $20K | $60K |
| Sales/Marketing | $0 | $10K | $25K | $50K | $85K |
| **Total** | **$85K** | **$190K** | **$255K** | **$320K** | **$850K** |

---

## Risk Register

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Document parser accuracy too low | High | Medium | More training data, hybrid AI+rules |
| Andrew pilot delayed | High | Low | Early engagement, backup pilot customer |
| SOC 2 audit findings | Medium | Medium | Early controls implementation |
| Carrier API access denied | Medium | High | Build standalone value first |
| Renewal season timing miss | High | Low | Aggressive V2 timeline, buffer weeks |
| Team hiring delays | Medium | Medium | Contract resources as backup |

---

## Key Milestones

| Date | Milestone | Significance |
|------|-----------|--------------|
| Feb 28, 2026 | MVP Complete | Proof of concept |
| May 31, 2026 | Core Engine Complete | Foundation ready |
| Aug 15, 2026 | Andrew Pilot Starts | First real customer |
| Aug 31, 2026 | Portal Launch | Self-service enabled |
| Oct 31, 2026 | GA Launch | Publicly available |
| Nov 30, 2026 | SOC 2 Type I | Enterprise ready |

---

## Decision Log

| Date | Decision | Rationale | Owner |
|------|----------|-----------|-------|
| Jan 4, 2026 | Target Andrew as first customer | Known problem, willing to pilot | Product |
| Jan 4, 2026 | Deterministic > Generative for proposals | Compliance, consistency | Tech |
| Jan 4, 2026 | PostgreSQL for CDM | ACID, JSON, mature | Tech |
| TBD | Cloud provider selection | Cost, HIPAA, features | Tech |
| TBD | Pricing model | Per-seat vs per-transaction | Product |

---

## Open Questions

1. **Pricing Model:** Per-seat, per-proposal, or tiered SaaS?
2. **Carrier Partnerships:** Pursue early or wait for traction?
3. **White-Label:** Offer white-label to TPAs/carriers?
4. **Geographic Scope:** US-only or international from start?
5. **Build vs Buy:** Use third-party OCR or build custom?

---

## Appendix: Sprint Planning (V0)

### Sprint 1 (Jan 6-19)
- [ ] Project setup (repo, CI/CD, environments)
- [ ] Input Agent: Email polling basic
- [ ] CDM: Core tables, migrations

### Sprint 2 (Jan 20 - Feb 2)
- [ ] Input Agent: File upload endpoint
- [ ] Parser Agent: PDF text extraction
- [ ] Parser Agent: Census file parsing

### Sprint 3 (Feb 3-16)
- [ ] Parser Agent: SPD parsing
- [ ] Parser Agent: Quote sheet parsing
- [ ] VME: Required fields validation

### Sprint 4 (Feb 17-28)
- [ ] VME: Range checks
- [ ] HiL Queue: Basic UI
- [ ] Gap Report: PDF generation
- [ ] Integration testing
- [ ] Documentation

---

*End of Roadmap Document*
