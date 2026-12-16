# OpsPilot AI — Product Requirements Document (PRD)

**Author:** Mohammed Imran Ali · **Version:** 1.0 · **Status:** Draft for portfolio / interview use — illustrative, not a shipped spec

---

## 1. Executive Summary

OpsPilot AI automates the repetitive, high-volume layer of enterprise IT Service Desk work — ticket classification, aged-ticket triage, knowledge lookup, incident summarization, and resolution recommendation — while keeping a human in the loop for every action that changes a ticket's state or communicates with an employee. It integrates with ServiceNow and Jira Service Management as the system of record, uses a RAG pipeline over the organization's own knowledge base and historical tickets to ground its answers, and logs every AI decision for audit and continuous improvement.

This PRD defines the MVP scope, functional and non-functional requirements, user stories, and the assumptions, dependencies, and risks that bound the first two releases.

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | System shall ingest new tickets from ServiceNow/Jira Service Management via REST API or webhook in near-real time |
| FR-2 | System shall classify each ticket into the organization's existing category taxonomy with a confidence score |
| FR-3 | System shall flag tickets below a configurable confidence threshold for human classification review |
| FR-4 | System shall identify and surface tickets at risk of SLA breach, ranked by predicted breach time |
| FR-5 | System shall retrieve relevant KB articles and similar historical tickets via RAG for any open ticket |
| FR-6 | System shall generate a draft incident summary for Tier 2/3 handoff, citing its source tickets/articles |
| FR-7 | System shall generate a ranked list of candidate resolutions with supporting evidence links |
| FR-8 | System shall never auto-close, auto-send, or auto-escalate a ticket without an explicit human approval step, except for actions an admin has explicitly allowlisted |
| FR-9 | System shall log every AI suggestion, the human decision on it (accepted/edited/rejected), and a timestamp, immutably |
| FR-10 | System shall expose a management analytics dashboard (MTTR, FCR, SLA compliance, AI acceptance rate, backlog trend) |
| FR-11 | System shall support role-based access control aligned to the organization's existing ServiceNow/Jira roles |
| FR-12 | System shall allow administrators to configure which ticket categories and actions are eligible for AI assistance |
| FR-13 | System shall provide a feedback mechanism for agents to correct AI classifications and resolutions, feeding model/prompt improvement |
| FR-14 | System shall support bulk re-indexing of the knowledge base on a schedule and on demand |

## 3. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-1 | P95 latency for ticket classification shall not exceed 3 seconds |
| NFR-2 | P95 latency for RAG-based answer retrieval shall not exceed 6 seconds |
| NFR-3 | System shall maintain 99.5% uptime during business hours of supported regions |
| NFR-4 | All data in transit and at rest shall be encrypted (TLS 1.2+, AES-256) |
| NFR-5 | System shall support data residency constraints (e.g., EU data not leaving EU region) for regulated customers |
| NFR-6 | System shall not retain employee PII in LLM provider logs beyond the contractual zero-retention terms negotiated |
| NFR-7 | System shall scale to 50,000 tickets/month per tenant without manual intervention |
| NFR-8 | All AI-assisted actions shall be reversible or require human confirmation before being irreversible |
| NFR-9 | System shall support both Amazon Bedrock and OpenAI-compatible model backends without application-layer changes |
| NFR-10 | Audit logs shall be retained for a minimum of 7 years to satisfy healthcare/financial-services compliance windows |

## 4. MVP Scope

**In scope for MVP:**
- ServiceNow integration (Jira Service Management as fast-follow)
- AI ticket classification + confidence scoring
- Aged-ticket intelligence dashboard
- RAG knowledge assistant (read-only recommendations, no auto-send)
- Human-in-the-loop approval queue
- Core audit log
- Basic management analytics dashboard

**Explicitly out of scope for MVP:**
- Fully autonomous ticket resolution (no human approval)
- Voice/phone channel support
- Multi-language ticket support beyond English
- Jira Service Management integration (targeted for Phase 2)

## 5. User Stories

*(25+ stories across agent, manager, and admin personas; acceptance criteria abbreviated for portfolio readability — full Gherkin-style criteria available on request.)*

### Service Desk Agent (Daniel)

1. **As an agent**, I want incoming tickets auto-classified with a confidence score, **so that** I don't have to manually assign category and priority on every ticket.
   *AC: Classification and confidence score appear within 3s of ticket creation; agent can override with one click.*
2. **As an agent**, I want to see similar resolved tickets alongside a new ticket, **so that** I can resolve it faster without searching multiple systems.
   *AC: At least 3 ranked similar tickets shown with similarity score and resolution summary.*
3. **As an agent**, I want AI-suggested KB articles with the specific passage highlighted, **so that** I can verify the suggestion before acting on it.
   *AC: Suggested article includes a cited excerpt and a link to the full article.*
4. **As an agent**, I want to accept, edit, or reject an AI-suggested resolution with one click, **so that** my feedback is fast to give and improves future suggestions.
   *AC: Decision is logged with timestamp and optional free-text reason.*
5. **As an agent**, I want a plain-language incident summary generated for tickets I'm escalating, **so that** Tier 2/3 doesn't have to re-read the whole thread.
   *AC: Summary under 150 words, includes timeline, attempted fixes, and current state.*
6. **As an agent**, I want to know when the AI is not confident, **so that** I know to apply my own judgment instead of trusting the suggestion.
   *AC: Confidence below threshold is visually flagged and suggestion is hidden by default behind a disclosure.*
7. **As an agent**, I want my corrections to classification to be remembered for similar future tickets, **so that** I don't correct the same mistake repeatedly.
   *AC: Correction is logged to the feedback dataset within 1 minute and visible in the next model refresh cycle.*
8. **As an agent**, I want a single pane showing ticket, AI suggestions, and KB context together, **so that** I don't have to tab between ServiceNow, Confluence, and Slack.
   *AC: All three panels render in under 2 seconds on ticket open.*

### Service Desk Team Lead / Manager (Priya)

9. **As a team lead**, I want a live view of tickets at risk of SLA breach ranked by urgency, **so that** I can redirect agents before breaches happen, not after.
   *AC: Dashboard refreshes every 5 minutes; breach risk uses time-to-breach plus historical resolution velocity for that category.*
10. **As a team lead**, I want to see AI acceptance rate by category, **so that** I know where to trust automation more and where it still needs tuning.
    *AC: Acceptance rate broken down by category, updated daily, with trend over the last 90 days.*
11. **As a team lead**, I want to configure which ticket categories are eligible for AI-assisted actions, **so that** I control rollout risk category by category.
    *AC: Admin toggle per category, changes take effect within 5 minutes without a deployment.*
12. **As a team lead**, I want weekly automated summary reports of AI impact on MTTR and FCR, **so that** I can report to my own leadership without building the report by hand.
    *AC: Report auto-generated every Monday, exportable as PDF, includes week-over-week delta.*
13. **As a team lead**, I want to see which agents are overriding AI suggestions most often and why, **so that** I can identify training needs or genuine model gaps.
    *AC: Override reasons aggregated and categorized (tagging or free-text clustering).*
14. **As a team lead**, I want to simulate the impact of enabling AI on a new category before turning it on, **so that** I can estimate risk and benefit ahead of time.
    *AC: Simulation uses the last 90 days of historical tickets in that category to project expected classification accuracy.*
15. **As a team lead**, I want an escalation path when the AI's suggestion is flagged as potentially unsafe (e.g., security-sensitive request), **so that** those tickets always reach a human immediately.
    *AC: Security/compliance-tagged categories are hard-excluded from auto-anything regardless of confidence.*

### IT Operations / CIO Delegate (Anita)

16. **As an operations leader**, I want an executive dashboard of MTTR, FCR, SLA compliance, and cost per ticket, **so that** I can track ROI without pulling data manually.
    *AC: Dashboard loads in under 3 seconds and supports date-range filtering.*
17. **As an operations leader**, I want full audit logs of every AI decision and the human response to it, **so that** I can satisfy compliance and internal audit requirements.
    *AC: Logs are immutable, timestamped, exportable, and retained per NFR-10.*
18. **As an operations leader**, I want to see projected ROI based on actual ticket-volume and agent-cost data, **so that** I can justify continued investment to my own leadership.
    *AC: ROI calculator pulls live ticket volume and uses configurable agent cost-per-hour assumptions.*
19. **As an operations leader**, I want assurance that no customer or employee PII is retained by third-party model providers beyond contractual terms, **so that** I can clear data privacy review.
    *AC: Data processing addendum and retention terms documented and linked from the admin console.*
20. **As an operations leader**, I want to restrict the system to approved model providers/regions, **so that** I comply with data residency requirements.
    *AC: Region/provider restriction configurable at the tenant level; enforced at the API gateway layer.*
21. **As an operations leader**, I want a rollback plan if AI-assisted automation underperforms a category, **so that** I'm never locked into a bad default.
    *AC: Category can be disabled instantly, reverting to pre-automation workflow with no data loss.*

### Platform / Admin

22. **As an admin**, I want to re-index the knowledge base on a schedule and on demand, **so that** RAG answers reflect the latest KB content.
    *AC: Re-index job completes within SLA for KBs up to 50,000 articles; manual trigger available.*
23. **As an admin**, I want to manage API keys and model provider credentials securely, **so that** secrets are never exposed in logs or the UI.
    *AC: Secrets stored in AWS Secrets Manager / equivalent, never rendered in plaintext after initial entry.*
24. **As an admin**, I want role-based access aligned to our existing ServiceNow roles, **so that** I don't have to maintain a parallel permission system.
    *AC: SSO/SAML integration maps existing roles to OpsPilot AI permission tiers on first login.*
25. **As an admin**, I want usage and cost monitoring per model call, **so that** I can manage token spend proactively.
    *AC: Per-tenant token cost dashboard, with configurable budget alerts.*
26. **As an admin**, I want to test prompt/model changes against a held-out set of historical tickets before deploying, **so that** I catch regressions before they reach agents.
    *AC: Evaluation harness reports accuracy/latency delta versus the current production configuration.*

## 6. Dependencies

- ServiceNow/Jira Service Management API access and webhook support (customer-side configuration)
- AWS account with Bedrock model access (or OpenAI API account) provisioned
- Existing KB content in a crawlable/exportable format (Confluence, SharePoint, ServiceNow KB)
- Customer SSO/SAML provider for RBAC integration

## 7. Assumptions

- Customers have an existing ITSM taxonomy that OpsPilot AI classifies into, rather than needing to design one from scratch
- Ticket volume and historical data (12+ months) are available for model evaluation and the ROI simulator
- Customers are willing to start with a human-in-the-loop model before considering any autonomous action

## 8. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Low initial classification accuracy erodes agent trust | Medium | High | Start with high-confidence-only suggestions; expand scope as accuracy is proven |
| Hallucinated resolution recommendations | Medium | High | RAG grounding + mandatory citation + human approval gate |
| Integration fragility with customer's ServiceNow customizations | Medium | Medium | Discovery phase + configurable field mapping layer |
| Data privacy/compliance objections stall procurement | Medium | High | Lead with governance/audit features in sales motion, not as an afterthought |
| Agent resistance ("AI will replace me") slows adoption | Medium | Medium | Position and measure as augmentation; involve agents in the feedback loop design |
