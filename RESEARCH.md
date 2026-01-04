# RenOps Market Research
## Medical Captive & Stop-Loss Renewal Automation - Competitive Landscape

*Research compiled: January 4, 2026*

---

## Executive Summary

The self-funded health insurance market is experiencing explosive growth, with **67% of U.S. covered workers** now enrolled in self-funded plans (up from 44% in 1999). This growth, combined with increasing operational complexity for program managers, MGUs, and TPAs, creates a significant opportunity for automation solutions targeting the renewal workflow.

Andrew's problem (medical captive MGU struggling with 35x increase in spreadsheet workload during renewal season) is not unique - it represents a systemic industry pain point with limited specialized solutions.

---

## Market Size & Dynamics

### Self-Funded Health Insurance Market (2025)

| Metric | Value |
|--------|-------|
| Workers in self-funded plans | **67%** of all covered workers (record high) |
| Large firms (200+ employees) | ~80% use self-funded plans |
| Small firms (10-49 employees) | 44% now in self/level-funded plans |
| Growth (2013-2023) | +16M in self-funded, -14M in fully insured |
| Projected by 2030 | Up to 75% of U.S. workers |

### Stop-Loss Insurance Trends

| Metric | Value |
|--------|-------|
| 2025 Premium Increase | 8.8% - 10% single-year increase |
| Primary cost driver | Catastrophic claims (cancer, specialty pharmacy) |
| Market shift | SMBs increasingly adopting via level-funding and captives |

### Key Growth Drivers
1. **Cost Control** - Employers pay for actual claims, not inflated premiums
2. **Data Transparency** - Access to claims data for targeted interventions  
3. **Flexibility** - ERISA preemption avoids state mandates
4. **Group Medical Captives** - Making self-funding viable for SMBs

---

## Competitive Landscape

### Direct Competitors (Stop-Loss / Medical Captive Software)

#### 1. **Connexure** (Market Leader)
- **HQ:** Atlanta, GA (3200 Windy Hill Road SE)
- **Founded by:** David Young
- **Position:** "Market leader in providing software solutions to the employer stop loss marketplace"
- **Products:**
  - **ESLoffice** - Underwriting & administration for carriers/MGUs
  - **BenefitConnect** - Stop-loss quoting for brokers/TPAs
  - **Claimpoint** - Claims submission for faster reimbursement
- **Target Customers:** Carriers, MGUs, Brokers, TPAs
- **Key Value Prop:** Integrated workflow, SOC II audited, cloud-based, single source of truth
- **Testimonial themes:**
  - "Before Connexure we had single points of failure with claims filing"
  - "E&O risk is our primary concern when quoting stop loss. Getting quotes directly from carrier system reduces risk"
  - "One stop shop - new business, underwriting, policy issuance, claims, renewal - whole history of a case"

**Analysis:** Primary competitor. Established, but focused on larger carriers/MGUs. Appears to be traditional enterprise software, not AI-native. Opportunity to differentiate with AI-powered document ingestion and proposal generation.

#### 2. **Prodigy Stop Loss Solutions**
- Focus: Stop-loss and underwriting, captive integration, level funding
- Less info available on software capabilities

#### 3. **Claros Analytics**
- Focus: Self-funded plan design and analysis
- Users: Benefits consultants, advisors, TPAs, plan sponsors
- More analytics/modeling focused than workflow automation

#### 4. **VCA Software**
- Focus: Captive insurance software (broader than medical)
- Claims management, litigation reduction
- "Automation and time-saving tools"

#### 5. **ClearFile Solutions**
- Focus: Captive insurance licensure & compliance
- Automated workflows, deadline tracking
- Different segment (regulatory compliance vs. operations)

---

### Adjacent Competitors (Employee Benefits / Broker Software)

#### **BenefitPoint (Vertafore)**
- Uses AI to read/process Summary of Benefits and Coverage (SBC) documents
- Auto-maps data to save broker time
- First in industry with AI automation for benefits

#### **ThreeFlow**
- Modernizes entire placement process: quoting, analysis, presentation
- For brokers and carriers
- Focus on efficiency in benefits placement

#### **Rippling**
- Unified HR platform for brokers
- Centralizes benefits, IT, finance
- Guided enrollment, single employee benefits hub

#### **AgencyBloc (AMS+ / Quote+)**
- Health insurance policy renewal software
- Integrated automation for customer service
- Transition from proposal to enrollment

#### **PlanSource**
- Self-service guided renewal
- Custom workflows for enrollment and admin

#### **Zywave (BrokerageBuilder)**
- Sales efficiency for employee benefits brokers
- Workflow automation

#### **Benelinx**
- Agency management system + CRM
- Modernization for insurance agencies

---

### RFP / Proposal Automation (AI-Powered)

| Company | Focus | Relevance |
|---------|-------|-----------|
| **Plansight** | AI RFP software for insurance brokers/carriers | High - direct insurance focus |
| **Ushur** | Quoting & RFP intake automation (healthcare/insurance) | High - census processing |
| **QorusDocs** | AI proposals for healthcare insurance | Medium - more generic RFP |
| **Inventive AI** | General AI RFP software | Low - not insurance-specific |
| **RocketDocs** | Private AI for RFP automation | Low - enterprise general |
| **Rohirrim** | AI-driven RFP proposals | Low - not insurance-specific |

---

### MGA/MGU Software (Adjacent)

| Company | Key Features |
|---------|--------------|
| **Majesco P&C CoreConnect** | AI-powered for MGAs/MGUs |
| **BindHQ** | API-based agency management, single-screen |
| **Insly** | Insurance software products for MGAs |
| **Send Technology** | Composable platform for MGAs, renewals/endorsements |
| **Vertafore** | E&S platform for MGAs/MGUs/Wholesalers |
| **TUW (Rival IT)** | MGA management - accounting, quoting, policy issuance |

---

## Gap Analysis: Andrew's Problem vs. Existing Solutions

### What Andrew Needs

| Requirement | Existing Solutions | Gap? |
|-------------|-------------------|------|
| Document ingestion from email (PDFs, DocuSign) | BenefitPoint has AI for SBCs; Ushur has intake automation | Partial - not specific to medical captive workflows |
| 18-item checklist validation | No specific solution found | **YES** |
| Gap identification + auto-request to brokers | ThreeFlow does some workflow | **YES** - no deterministic validation |
| Deterministic proposal generation | Generic RFP tools exist | **YES** - "1+1=2 always" not addressed |
| Version control with clean branching | Nothing found | **YES** |
| Broker portal with option selection | Connexure BenefitConnect for quoting | Partial |
| One-click PDF + auto-delivery | Generic doc gen exists | **YES** - not integrated |
| HIPAA/SOC2 compliant | Connexure is SOC II | Covered by incumbents |
| 45-day data deletion | Not highlighted by any | **YES** |

### Key Gaps to Exploit
1. **Document Ingestion + Validation** - AI that understands medical captive-specific documents
2. **Deterministic Output** - Not probabilistic LLM output, but rules-based generation
3. **Version Control for Proposals** - Clean baseline, tracked iterations
4. **Broker Self-Service Portal** - Let brokers select options, auto-generate PDFs
5. **End-to-End Workflow** - From email receipt to signed contract to legacy copy

---

## Technology Considerations

### Document Processing / IDP
- AI can read PDFs, DocuSign, SBCs
- BenefitPoint's approach: AI reads document -> maps to data fields
- Key: Deterministic extraction, not generative "interpretation"

### Proposal Generation
- Template-based generation with variable insertion
- Must be auditable, consistent, rule-driven
- Not LLM generation (compliance risk)

### Portal / UX
- Broker-facing web portal
- Option comparison and selection
- One-click actions (select, generate PDF, send)

### Compliance
- HIPAA: PHI handling, encryption, access controls
- SOC2: Security practices
- 45-day data deletion: Configurable retention policies
- Audit trail: Every action logged

---

## Business Model Insights

### How Competitors Monetize

| Model | Examples |
|-------|----------|
| Per-seat SaaS | Connexure (likely), BenefitPoint |
| Per-transaction | Possible for quoting platforms |
| Tiered by volume | Common for TPA/broker platforms |
| Premium for AI features | Emerging trend |

### Pricing Signals
- Enterprise stop-loss software: $50K-$200K+ annual
- SMB-focused tools: $500-$5,000/month
- Per-quote pricing: $5-$25/quote for automated systems

---

## Timing Considerations

### Renewal Season
- Medical captive renewals peak: **August-December**
- Andrew's comment: "August/September = total chaos"
- Best time to engage: **Sept-Nov** (before next season) or **Jan-Feb** (post-season debrief)
- Andrew's timeline: Ready by **Sept 2026**

### Market Timing
- Self-funded market growing rapidly
- SMBs increasingly adopting captives/level-funding
- AI adoption in insurance accelerating
- Legacy players (Connexure) may be slow to add AI

---

## Strategic Recommendations

### 1. Product Positioning
- **Not** another generic RFP tool
- **Not** trying to replace Connexure's full suite
- **Position as:** "AI-powered renewal operations layer for medical captive MGUs"
- Focus on the workflow gap: ingestion -> validation -> proposal -> delivery

### 2. Initial Target Segment
- Medical captive MGUs/program managers (Andrew's segment)
- 10-50 person operations (not Fortune 500, not tiny)
- High volume renewals (30+ entities/year)
- Currently using Excel/email/manual processes

### 3. MVP Scope
**V0:** Document ingestion + checklist validation + gap report
**V1:** Add proposal generation from templates
**V2:** Add broker portal with option selection
**V3:** Add auto-delivery + legacy storage

### 4. Differentiation
- Deterministic, not generative (compliance-friendly)
- Medical captive-specific workflows
- Speed to value (setup in days, not months)
- Modern UX vs. legacy enterprise software

### 5. Go-to-Market
- Land Andrew as design partner / first customer
- Use his workflow to build product
- Expand to similar MGUs via referral
- Partner with stop-loss carriers/reinsurers for distribution

---

## Appendix: Sources

1. Google Search: medical captive insurance renewal software automation
2. Google Search: stop loss insurance renewal workflow software TPA
3. Google Search: employee benefits renewal automation software broker
4. Google Search: MGU MGA insurance proposal generation software automation
5. Google Search: self funded health insurance market size growth 2025
6. Google Search: insurance RFP proposal automation AI startups
7. Connexure.co website analysis
8. KFF Employer Health Benefits Survey 2025
9. U.S. Department of Labor Annual Report on Self-Insured Group Health Plans 2025
10. Peterson-KFF Health System Tracker

---

## Key Takeaways

1. **Market Timing is Right** - 67% of workers in self-funded plans, growing rapidly
2. **Gap Exists** - No AI-native solution specifically for medical captive renewal workflows
3. **Connexure is the Incumbent** - But appears to be traditional software, not AI-first
4. **Andrew's Problem is Common** - Spreadsheet chaos during renewal season is universal
5. **Compliance is Table Stakes** - HIPAA, SOC2, data deletion are non-negotiable
6. **Deterministic > Generative** - For proposal generation, rules beat LLMs

---

*End of Research Document*
