# OpsPilot AI — AI Product Management Practices, Analytics & ROI

**Author:** Mohammed Imran Ali · All figures in Sections 2–3 are hypothetical, clearly labelled, for illustration only

---

## Part 1 — AI Product Management Practices

### 1.1 LLM Evaluation

Before any model/prompt change ships, it runs against a held-out evaluation set built from historical tickets (OPS-113 in the backlog). Metrics tracked:
- **Classification accuracy** against human-labeled ground truth, per category
- **Resolution recommendation quality**, scored on a rubric (grounded / partially grounded / ungrounded) by a sample human review
- **Latency** (P50/P95) per request type
- **Regression delta** versus the currently deployed configuration — a change only ships if it doesn't regress any top-10-volume category below its accuracy floor

### 1.2 RAG Evaluation

RAG quality is evaluated separately from generation quality, because a good answer built on the wrong retrieved context is still a bad answer:
- **Retrieval precision/recall** against a labeled set of (query, correct-source) pairs
- **Citation faithfulness** — does the generated answer actually reflect what the cited source says, checked via a sampled human/LLM-judge review
- **Freshness** — time lag between a KB article changing and that change being reflected in retrieval results

### 1.3 Hallucination Reduction

- Mandatory citation-or-abstain pattern: if retrieval confidence is low, the system says so rather than generating an unsupported answer
- Grounded-generation prompting (answer must be derivable from the retrieved context, not general knowledge)
- Human approval gate catches residual hallucinations before any action reaches the employee or the ticket record

### 1.4 AI Safety & Responsible AI

- Security- and compliance-tagged ticket categories are hard-excluded from any automated action regardless of model confidence (US-15)
- PII handling: redaction before any ticket content leaves the tenant boundary for a third-party model call where contractually required
- Model provider selection constrained per NFR-5/NFR-9 to meet each customer's data residency and retention requirements
- Bias monitoring: classification accuracy tracked per ticket-submitter department/region to catch systematic underperformance for any group

### 1.5 Model Selection

Default to Amazon Bedrock-hosted models for customers requiring AWS-region data residency; OpenAI-compatible backend offered where the customer already has that relationship. Model choice is evaluated primarily on: grounded-answer accuracy on the eval set, latency against NFR-1/2, and cost per 1,000 tickets processed — not on benchmark leaderboard position alone.

### 1.6 Token Cost Optimization

- Prompt templates kept lean; retrieved context capped and re-ranked rather than dumping all matches into the prompt
- Caching of repeated/near-duplicate queries (common in password-reset-style tickets)
- Per-tenant token budget alerts (FR: admin cost monitoring, US-25)

### 1.7 Latency

P95 targets set per NFR-1/2 and monitored continuously via CloudWatch; classification is optimized to the faster/cheaper model tier since it runs on every ticket, while deeper resolution-recommendation generation can tolerate a few seconds more since it only runs on tickets routed for AI assistance.

### 1.8 Data Privacy & Human Approval

Addressed structurally, not as a policy document: see Section 4 ("AI Governance & Safety Controls") of the Technical Architecture doc, and FR-8/FR-9/NFR-5/NFR-6 in the PRD.

---

## Part 2 — Product Analytics

### 2.1 Core Metrics

| Metric | Definition | Why it matters |
|---|---|---|
| MTTR (Mean Time to Resolution) | Average time from ticket creation to resolution | Primary operational efficiency measure |
| First Contact Resolution (FCR) | % of tickets resolved without reassignment or follow-up | Signals whether AI assistance is actually sufficient, not just fast |
| SLA Compliance | % of tickets resolved within their SLA window | Direct line to the business commitment Service Desk leaders are judged on |
| Aged-Ticket Backlog | Count/% of tickets open beyond a threshold (e.g., 5 business days) | Leading indicator of risk before SLA breach |
| AI Suggestion Acceptance Rate | % of AI suggestions accepted as-is or with minor edits | Trust and quality proxy, tracked per category |
| Hallucination / Rejection Rate | % of AI suggestions rejected as incorrect or unsupported | Safety and quality proxy |
| Cost per Ticket | Fully loaded cost (agent time + AI compute) per resolved ticket | Core ROI input |
| AI Classification Accuracy | % of AI classifications matching human-confirmed category | Core model-quality metric |

### 2.2 Illustrative ROI Calculator

**Assumptions (hypothetical, clearly labelled):**

| Input | Value |
|---|---|
| Monthly ticket volume | 20,000 |
| Fully loaded agent cost / hour | $35 |
| Average handle time without AI | 18 minutes |
| Average handle time reduction with AI assistance | 30% |
| % of tickets eligible for AI assistance | 55% |
| OpsPilot AI platform cost / month (illustrative) | $18,000 |

**Calculation:**

```
Eligible tickets/month        = 20,000 × 55%              = 11,000
Time saved per eligible ticket = 18 min × 30%              = 5.4 min
Total agent-hours saved/month  = 11,000 × 5.4 min / 60      = 990 hours
Monthly labor-cost savings     = 990 hours × $35            = $34,650
Net monthly benefit            = $34,650 − $18,000 platform  = $16,650
Illustrative ROI               = $16,650 / $18,000           ≈ 92% monthly return
Payback period                 ≈ a little over 1 month at these assumptions
```

*All inputs above are illustrative planning assumptions for this portfolio, not measured results from a live deployment. In practice, ROI should be recalculated from the customer's own ticket-volume, cost, and AHT data during the discovery phase (see Roadmap, Section 1).*

### 2.3 Dashboard Layout (Management Analytics)

```mermaid
flowchart LR
    A[Filters: date range, category, team] --> B[SLA Compliance %]
    A --> C[MTTR trend]
    A --> D[FCR trend]
    A --> E[Aged-ticket backlog]
    A --> F[AI acceptance rate by category]
    A --> G[Cost per ticket]
    A --> H[ROI summary]
```
