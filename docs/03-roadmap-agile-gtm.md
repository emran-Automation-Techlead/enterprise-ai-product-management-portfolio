# OpsPilot AI — Roadmap, Agile Delivery & Go-To-Market

**Author:** Mohammed Imran Ali · Illustrative planning document

---

## 1. Six-Month Roadmap

```mermaid
gantt
    title OpsPilot AI — 6-Month Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Discovery
    Customer discovery & ServiceNow data audit      :d1, 2027-01-05, 3w
    section MVP
    Core ingestion + classification pipeline        :m1, after d1, 4w
    Human-in-the-loop approval queue                :m2, after d1, 4w
    section AI Ticket Intelligence
    Aged-ticket risk scoring                         :t1, after m1, 3w
    Confidence-based routing                         :t2, after m1, 3w
    section RAG Assistant
    KB ingestion + ChromaDB indexing                 :r1, after t1, 3w
    RAG-grounded resolution suggestions              :r2, after r1, 3w
    section Agentic Automation
    Tool-calling agent for low-risk actions          :a1, after r2, 4w
    Admin-configurable automation allowlist          :a2, after r2, 3w
    section Analytics & Enterprise Readiness
    Management analytics dashboard                   :e1, after a1, 3w
    SSO/RBAC + audit log hardening                    :e2, after a1, 3w
    GA readiness review                               :e3, after e2, 1w
```

### Now / Next / Later

**Now (Weeks 1–7 — Discovery + MVP)**
- Customer discovery interviews with 3–5 Service Desk leaders
- ServiceNow API/data audit and field-mapping design
- Core ticket ingestion pipeline + classification model v1
- Human-in-the-loop approval queue (foundational UX)

**Next (Weeks 8–17 — Intelligence + RAG)**
- Aged-ticket risk scoring and SLA-breach prediction
- KB ingestion and RAG-grounded knowledge assistant
- Incident summarization for Tier 2/3 handoff

**Later (Weeks 18–26 — Agentic Automation + Enterprise Readiness)**
- Tool-calling agents for allowlisted low-risk actions (e.g., password reset ticket closure after verification)
- Management analytics dashboard
- SSO/RBAC, audit log hardening, GA readiness review

### RICE Prioritization (illustrative scoring, 1–10 scale except Effort in person-weeks)

| Feature | Reach | Impact | Confidence | Effort (wks) | RICE Score |
|---|---|---|---|---|---|
| AI ticket classification | 9 | 8 | 8 | 4 | 144 |
| Human-in-the-loop approval queue | 9 | 9 | 9 | 4 | 182 |
| Aged-ticket risk scoring | 7 | 8 | 7 | 3 | 131 |
| RAG knowledge assistant | 8 | 9 | 7 | 6 | 84 |
| Incident summarization | 6 | 6 | 7 | 3 | 84 |
| Agentic low-risk automation | 5 | 9 | 5 | 7 | 32 |
| Management analytics dashboard | 7 | 7 | 8 | 3 | 131 |
| SSO/RBAC + audit hardening | 6 | 8 | 9 | 3 | 144 |

*(RICE = Reach × Impact × Confidence ÷ Effort; used here to sanity-check the Now/Next/Later groupings above, not as a rigid ranking.)*

## 2. Product Backlog (sample, Jira-style)

| Key | Summary | Type | Priority | Story Points |
|---|---|---|---|---|
| OPS-101 | Build ServiceNow webhook ingestion service | Story | High | 8 |
| OPS-102 | Train/evaluate ticket classification model v1 | Story | High | 13 |
| OPS-103 | Build human-in-the-loop approval queue UI | Story | High | 13 |
| OPS-104 | Implement confidence-threshold routing logic | Story | High | 5 |
| OPS-105 | Design aged-ticket risk scoring algorithm | Story | High | 8 |
| OPS-106 | Ingest KB content into ChromaDB | Story | Medium | 8 |
| OPS-107 | Build RAG retrieval + citation UI | Story | High | 13 |
| OPS-108 | Build incident summarization prompt + eval harness | Story | Medium | 8 |
| OPS-109 | Build admin automation-allowlist console | Story | Medium | 5 |
| OPS-110 | Build management analytics dashboard v1 | Story | Medium | 13 |
| OPS-111 | SSO/SAML integration | Story | High | 8 |
| OPS-112 | Immutable audit log service | Story | High | 8 |
| OPS-113 | Prompt/model regression test harness | Task | Medium | 5 |
| OPS-114 | Token cost monitoring dashboard | Task | Low | 3 |

## 3. Sample Sprint Plan (2-week sprints, MVP phase)

| Sprint | Goal | Key stories |
|---|---|---|
| Sprint 1 | Ingestion pipeline online | OPS-101, data-mapping spike |
| Sprint 2 | Classification model v1 in staging | OPS-102 |
| Sprint 3 | Approval queue UX functional | OPS-103, OPS-104 |
| Sprint 4 | MVP integration test + internal demo | Bug-fix buffer, demo prep |

## 4. Release Plan

| Release | Contents | Target |
|---|---|---|
| v0.1 (Internal Alpha) | Ingestion, classification, approval queue | End of Week 7 |
| v0.2 (Design Partner Beta) | + Aged-ticket intelligence, RAG assistant | End of Week 17 |
| v1.0 (GA) | + Agentic automation (allowlisted), analytics dashboard, SSO/audit hardening | End of Week 26 |

## 5. Risk Register

| Risk | Owner | Status | Mitigation |
|---|---|---|---|
| ServiceNow customer instance customizations break field mapping | Eng Lead | Monitoring | Configurable mapping layer + discovery-phase audit |
| Classification accuracy below adoption threshold (<85%) | Product/ML | Monitoring | Phase rollout by category; human review gate until proven |
| LLM provider cost overruns at scale | Product/Eng | Monitoring | Token budget alerts, prompt-length optimization, caching |
| Compliance review blocks procurement | Product/Sales | Open | Lead discovery conversations with governance/audit story |
| Agent adoption resistance | Product/CS | Open | Agent advisory group during beta; feedback loop visibility |

## 6. Acceptance Checklist (per release)

- [ ] All in-scope user stories meet acceptance criteria and pass QA
- [ ] Classification accuracy benchmark met on held-out eval set
- [ ] Security review passed (secrets handling, encryption, RBAC)
- [ ] Audit log completeness verified against FR-9/NFR-10
- [ ] Rollback procedure tested for every newly automated category
- [ ] Design partner / internal stakeholder sign-off obtained

---

## 7. Go-To-Market Strategy

### Launch Strategy
Lead with one design-partner account in a regulated vertical (healthcare or financial services, matching the author's domain background) to produce a credible, audited case study before broader launch. Position governance and auditability as the headline differentiator, not a checkbox.

### Customer Adoption Plan
1. Discovery + ServiceNow/Jira data audit (2–3 weeks)
2. Shadow-mode pilot — AI suggests, humans decide, no automation yet (4 weeks) — builds trust and collects accuracy data with zero operational risk
3. Phased automation enablement, category by category, starting with the highest-confidence, lowest-risk categories (e.g., password reset, standard access requests)
4. Quarterly business review cadence tied to the ROI dashboard

### Internal Stakeholder Engagement
- Service Desk agents: involved from week one via the feedback mechanism (FR-13); positioned as "AI handles the repetitive 40%, you handle the interesting 60%"
- Team leads: given override-rate transparency and category-level control from day one, so they are never surprised by an automated action
- Compliance/security: given the audit log and governance model before go-live, not after an incident

### Rollout Plan
Category-by-category enablement (Now/Next/Later roadmap above), each gated by the acceptance checklist and a minimum 2-week shadow period before any automation is switched on for that category.

### Feedback Strategy
In-product one-click accept/edit/reject on every AI suggestion (FR-13) feeds a weekly review cycle; override-reason clustering (US-13) surfaces systemic gaps rather than one-off complaints; quarterly design-partner retro informs the next two-quarter roadmap.
