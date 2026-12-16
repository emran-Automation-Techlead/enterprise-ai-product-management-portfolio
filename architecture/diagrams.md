# OpsPilot AI — Architecture Diagrams (standalone)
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
