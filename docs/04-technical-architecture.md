# OpsPilot AI — Technical Architecture

**Author:** Mohammed Imran Ali · Illustrative reference architecture, AWS-native

---

## 1. Architecture Overview

OpsPilot AI is designed as a set of loosely-coupled services sitting between the customer's existing ITSM system (ServiceNow or Jira Service Management) and an LLM backend (Amazon Bedrock or OpenAI API), with a RAG layer grounding every AI suggestion in the organization's own knowledge and ticket history.

```mermaid
flowchart TB
    subgraph ITSM["Customer ITSM (system of record)"]
        SN[ServiceNow]
        JSM[Jira Service Management]
    end

    subgraph Ingress["Ingress Layer"]
        AGW[AWS API Gateway]
        WH[Webhook Receiver]
    end

    subgraph Compute["Core Services (AWS Lambda)"]
        CLS[Classification Service]
        TRI[Aged-Ticket / SLA-Risk Service]
        SUM[Summarization Service]
        RES[Resolution Recommendation Service]
        AGT[Agentic Action Orchestrator]
    end

    subgraph AI["AI / Model Layer"]
        BR[Amazon Bedrock]
        OAI[OpenAI API - alt backend]
        EMB[Embedding Model]
    end

    subgraph Knowledge["Knowledge & Data Layer"]
        S3[(Amazon S3 - raw KB + ticket archive)]
        CDB[(ChromaDB - vector store)]
        DDB[(DynamoDB - audit log + config)]
    end

    subgraph Governance["Governance & Human-in-the-Loop"]
        HIL[Approval Queue UI]
        AUD[Audit & Compliance Log]
        IAM[AWS IAM - RBAC]
    end

    subgraph Observability["Observability"]
        CW[Amazon CloudWatch]
    end

    SN -- ticket events --> WH
    JSM -- ticket events --> WH
    WH --> AGW
    AGW --> CLS
    AGW --> TRI
    CLS --> BR
    CLS --> DDB
    TRI --> DDB
    SUM --> BR
    SUM --> CDB
    RES --> CDB
    RES --> BR
    CDB <-- indexed from --> S3
    EMB --> CDB
    CLS --> HIL
    RES --> HIL
    SUM --> HIL
    HIL -- approved action --> AGT
    AGT -- write back --> SN
    AGT -- write back --> JSM
    HIL --> AUD
    AGT --> AUD
    AUD --> DDB
    IAM -.enforces access.-> Compute
    IAM -.enforces access.-> Knowledge
    Compute --> CW
    BR -.alt.- OAI
```

## 2. Data Flow — "New Ticket to Human-Approved Action"

```mermaid
sequenceDiagram
    participant Emp as Employee
    participant ITSM as ServiceNow / Jira SM
    participant GW as API Gateway
    participant CLS as Classification Service (Lambda)
    participant RAG as RAG Service (ChromaDB)
    participant LLM as Bedrock / OpenAI
    participant Agent as Service Desk Agent
    participant Audit as Audit Log (DynamoDB)

    Emp->>ITSM: Submits ticket
    ITSM->>GW: Webhook: new ticket event
    GW->>CLS: Ticket payload
    CLS->>LLM: Classify + confidence score
    LLM-->>CLS: Category, confidence
    CLS->>RAG: Retrieve similar tickets + KB articles
    RAG-->>CLS: Ranked context with citations
    CLS->>LLM: Generate resolution recommendation (grounded)
    LLM-->>CLS: Draft recommendation + citations
    CLS->>Audit: Log AI suggestion + confidence
    CLS->>Agent: Present classification + recommendation in approval queue
    Agent->>Agent: Review, accept / edit / reject
    Agent->>Audit: Log human decision
    Agent->>ITSM: Write approved action back (via Agent Orchestrator)
    ITSM-->>Emp: Ticket updated / resolved
```

## 3. Component Notes

| Layer | Technology | Rationale |
|---|---|---|
| Ingress | AWS API Gateway + webhook receiver | Managed, scalable entry point; decouples ITSM from internal compute |
| Core services | AWS Lambda (Python, Boto3) | Serverless — scales with ticket volume, no idle cost between bursts |
| LLM backend | Amazon Bedrock (primary), OpenAI-compatible (alt) | NFR-9: vendor neutrality; Bedrock keeps data in the customer's AWS region/VPC |
| Vector store | ChromaDB | Lightweight, self-hostable, fits the RAG pattern already proven in the author's Digital Twin project |
| Object storage | Amazon S3 | Source of truth for raw KB exports and historical ticket archives feeding re-indexing |
| Audit/config store | Amazon DynamoDB | Low-latency, append-friendly store for immutable audit logs and per-tenant config |
| Access control | AWS IAM + customer SSO/SAML mapping | RBAC aligned to existing ServiceNow/Jira roles (FR-24) |
| Observability | Amazon CloudWatch | Latency (NFR-1/2), error-rate, and cost-driver monitoring |

## 4. AI Governance & Safety Controls (mapped to PRD requirements)

- **Human-in-the-loop by default** (FR-8): the Agentic Action Orchestrator only executes a write-back after an explicit approval event, except for admin-allowlisted low-risk actions.
- **Grounded generation**: every resolution recommendation and summary is generated with retrieved context attached, and the UI surfaces the citation — not a bare LLM answer.
- **Confidence gating** (FR-3): below-threshold classifications route straight to manual review instead of being suggested.
- **Immutable audit trail** (FR-9, NFR-10): every suggestion and decision is appended to DynamoDB with a timestamp and actor, retained 7+ years.
- **Data residency & retention** (NFR-5, NFR-6): region-pinned Bedrock deployments for regulated customers; zero-retention contractual terms with model providers.

## 5. Why This Scales

Each core service is an independently deployable Lambda, so ticket-volume growth in one function (e.g., classification during a peak incident) doesn't require scaling the others. ChromaDB re-indexing (FR-14) runs as a scheduled batch job separate from the real-time request path, so KB updates never block live ticket processing.
