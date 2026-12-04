# AWS Service Selection

> Each "Needed" service has (or will have) an ADR covering: why needed, why selected, alternatives, integration, security, scalability, cost, operational responsibilities.

| Service | Verdict | Role in architecture | ADR |
|---|---|---|---|
| Amazon Bedrock - foundation model (Claude, Sonnet-class) | Needed | Answer generation via `Converse` / streaming | ADR-003 |
| Amazon Bedrock Knowledge Bases | Needed | Managed parsing, chunking, embedding, sync, `Retrieve` | ADR-003 |
| Titan Text Embeddings V2 | Needed | 1024-dim embeddings for chunks and queries | ADR-005 |
| Amazon S3 Vectors | Needed (sandbox + likely prod) | Vector store with filterable metadata, no idle compute | ADR-004 |
| Amazon OpenSearch Serverless | Conditional | Only if evaluation proves hybrid (keyword + semantic) search is required | ADR-004 |
| Amazon S3 (general purpose) | Needed | Source-of-truth documents + `.metadata.json` sidecars | — |
| AWS Lambda | Needed | Query orchestrator; KB sync trigger | ADR-007 |
| Amazon API Gateway | Needed | Authenticated, throttled public entry point | ADR-008 |
| Amazon Cognito | Needed | User pool, groups → JWT claims, IdP federation | ADR-008 |
| AWS IAM | Needed | Least-privilege service and execution roles | — |
| AWS KMS | Needed | Customer-managed keys for docs, vectors, logs | — |
| Amazon VPC + interface endpoints | Needed in prod; time-boxed in sandbox | Private path to Bedrock APIs | ADR-010 |
| Amazon Bedrock Guardrails | Needed | Prompt-attack, PII, denied topics, grounding checks | — |
| Amazon Bedrock Evaluations | Needed (Phase 4) | Managed RAG evaluation jobs | — |
| Amazon CloudWatch / AWS X-Ray | Needed | Metrics, logs, alarms, traces | — |
| AWS CloudTrail | Needed | API audit trail (to log-archive account in prod) | — |
| Amazon EventBridge | Needed | S3 object events → sync trigger | — |
| AWS WAF | Production | Managed + rate-based rules on API | — |
| AWS Secrets Manager | **Not needed initially** | Only if a third-party IdP/connector secret is introduced | — |
| AWS Budgets / Cost Explorer | Needed (day 1) | Budget alerts, cost allocation | — |
