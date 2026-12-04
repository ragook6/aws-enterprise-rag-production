# 00 - Architecture and Design

| Status | Planned | Implemented | Tested | Production-approved |
|---|---|---|---|---|
| Architecture | ✅ Proposed | — | — | — |

## Step-01: Introduction
- This module captures **what** we are building and **why**, before any AWS resource is created.
- Nothing in this module costs money.

## Step-02: Business Use Case
- **Northwind Knowledge Assistant** - an internal assistant for a *fictional* company.
- Employees ask natural-language questions about HR, IT, Security and Finance documents.
- Answers must be **grounded**, **cited**, and drawn **only** from documents the user is entitled to see.
- Details: [requirements-and-assumptions.md](requirements-and-assumptions.md)

## Step-03: High-Level Architecture
- Editable diagram (official AWS icons): [diagrams/northwind-rag-hld.drawio](diagrams/northwind-rag-hld.drawio)
  - Open at https://app.diagrams.net → **File → Open from → Device**.
  - Export PNG to `otherfiles/images/01-high-level-architecture.png` for the root README.
- **Query path (1-12):** Sign in → WAF → API Gateway (JWT) → Lambda orchestrator (private subnet) → Guardrails (input) → Knowledge Base `Retrieve` with ACL filter → S3 Vectors → Claude `Converse` → Guardrails (output) → answer + citations.
- **Ingestion path (A-G):** Upload doc + `.metadata.json` → S3 event → EventBridge → sync Lambda → `StartIngestionJob` → chunk + embed (Titan V2) → write vectors.

## Step-04: Architecture Decision Records (ADRs)
| ADR | Decision | Status |
|---|---|---|
| [ADR-001](adr/ADR-001-use-case-and-scope.md) | Use case and scope | Proposed |
| [ADR-002](adr/ADR-002-account-and-region-strategy.md) | Account and Region strategy | Proposed |
| [ADR-003](adr/ADR-003-retrieve-plus-converse.md) | Retrieve + Converse instead of RetrieveAndGenerate in the app | Proposed |
| [ADR-004](adr/ADR-004-vector-store.md) | Vector store: S3 Vectors first, OpenSearch Serverless if hybrid search is required | Proposed |
| [ADR-005](adr/ADR-005-embedding-model.md) | Embedding model: Titan Text Embeddings V2 | Proposed |
| [ADR-006](adr/ADR-006-document-level-authorization.md) | Document-level authorization via verified-claim metadata filters | Proposed |
| [ADR-007](adr/ADR-007-compute-runtime.md) | Compute: AWS Lambda | Proposed |
| [ADR-008](adr/ADR-008-api-and-identity.md) | API Gateway + Cognito (federated IdP in prod) | Proposed |
| [ADR-009](adr/ADR-009-logging-and-retention.md) | Prompt/response logging and retention | Proposed |
| [ADR-010](adr/ADR-010-network-isolation.md) | Private networking with VPC interface endpoints | Proposed |

## Step-05: Service Selection Summary
- See [service-selection.md](service-selection.md).

## Step-06: Production vs Sandbox
- See [production-vs-sandbox.md](production-vs-sandbox.md).

## Step-07: Cost Model (initial estimate)
- See [cost-model.md](cost-model.md). Measured lab costs are appended as modules complete.

## Verified Configuration Log
| Date | Item | Value | Evidence |
|---|---|---|---|
| _pending_ | | | |
