# AWS Enterprise RAG - Production Implementation

Hands-on, step-by-step build of a **production-grade Retrieval-Augmented Generation (RAG)** application on AWS using **Amazon Bedrock Knowledge Bases**, from architecture through console implementation, LLMOps, AI FinOps, Terraform and CI/CD.

> Use case: **Northwind Knowledge Assistant** - grounded, cited answers over synthetic HR, IT, Security and Finance documents, with document-level access control.

## Status Legend
| Badge | Meaning |
|---|---|
| 📝 Planned | Designed and documented; not yet built |
| 🔧 Implemented | Built in the sandbox account |
| ✅ Tested | Validated with recorded evidence |
| 🚀 Production-approved | Passed readiness review with explicit owner approval |

> Nothing in this repository is production-approved. Sandbox results are labeled as such.

## Architecture
![High-level architecture](otherfiles/images/01-high-level-architecture.png)

- Editable source: [`00-Architecture-and-Design/diagrams/northwind-rag-hld.drawio`](00-Architecture-and-Design/diagrams/northwind-rag-hld.drawio)
- Design, requirements and ADRs: [`00-Architecture-and-Design`](00-Architecture-and-Design/README.md)

## Modules
| # | Module | Phase | Est. lab cost | Status |
|---|---|---|---|---|
| [00](00-Architecture-and-Design/README.md) | Architecture and Design | Phase 1 | Free | 📝 Proposed |
| [01](01-AWS-Account-Region-and-Budget-Setup/README.md) | AWS Account, Region and Budget Setup | Phase 2 | Free | 📝 Planned |
| [02](02-Bedrock-Model-Access-and-Playground/README.md) | Bedrock Model Access and Playground Testing | Phase 2 | < $1 | 📝 Planned |
| [03](03-KMS-Customer-Managed-Keys/README.md) | KMS Customer-Managed Encryption Keys | Phase 2 | ~$3/month | 📝 Planned |
| [04](04-S3-Document-Storage-and-Sample-Documents/README.md) | S3 Document Storage and Sample Documents | Phase 2 | < $1 | 📝 Planned |
| [05](05-Bedrock-Model-Invocation-Logging/README.md) | Bedrock Model Invocation Logging | Phase 2 | $1-3 | 📝 Planned |
| [06](06-S3-Vectors-Vector-Store/README.md) | S3 Vectors - Vector Bucket and Index | Phase 2 | < $1 | 📝 Planned |
| [07](07-Bedrock-Knowledge-Base-Creation/README.md) | Bedrock Knowledge Base Creation | Phase 2 | < $1 | 📝 Planned |
| [08](08-Knowledge-Base-Ingestion-and-Sync/README.md) | Knowledge Base Ingestion and Sync | Phase 2 | < $1 | 📝 Planned |
| [09](09-Retrieval-Testing/README.md) | Retrieval-Only Testing | Phase 2 | < $1 | 📝 Planned |
| [10](10-Retrieve-and-Generate-and-Citations/README.md) | Retrieve-and-Generate and Citation Validation | Phase 2 | ~$1 | 📝 Planned |
| [11](11-Bedrock-Guardrails/README.md) | Bedrock Guardrails | Phase 2 | ~$1 | 📝 Planned |
| [12](12-IAM-Roles-Least-Privilege/README.md) | IAM Roles - Least Privilege | Phase 2 | Free | 📝 Planned |
| [13](13-Query-Orchestrator-Lambda/README.md) | Query Orchestrator Lambda (Retrieve + Converse) | Phase 2 | < $1 | 📝 Planned |
| [14](14-Cognito-User-Authentication/README.md) | Cognito User Authentication and Groups | Phase 2 | Free tier / cents | 📝 Planned |
| [15](15-API-Gateway-Secure-API/README.md) | API Gateway - Secure API | Phase 2 | Cents | 📝 Planned |
| [16](16-Document-Level-Authorization/README.md) | Document-Level Authorization and Isolation Tests | Phase 2 | < $1 | 📝 Planned |
| [17](17-VPC-Private-Networking-and-Endpoints/README.md) | VPC Private Networking and Interface Endpoints | Phase 2 | ~$2/day while present | 📝 Planned |
| [18](18-Event-Driven-Ingestion/README.md) | Event-Driven Ingestion | Phase 2 | Cents | 📝 Planned |
| [19](19-Observability-Dashboards-and-Alarms/README.md) | Observability - Dashboards, Alarms and Tracing | Phase 2 | $1-3 | 📝 Planned |
| [20](20-Advanced-Retrieval-Chunking-Hybrid-Reranking/README.md) | Advanced Retrieval - Chunking, Hybrid Search, Metadata, Reranking | Phase 3 | $5-15 | 📝 Planned |
| [21](21-Application-Engineering-Boto3-Resilience/README.md) | Application Engineering - Boto3, Streaming, Retries and Throttling | Phase 3 | < $5 | 📝 Planned |
| [22](22-Security-Governance-and-Red-Teaming/README.md) | Security, Governance and Red-Team Testing | Phase 4 | $5-10 | 📝 Planned |
| [23](23-AI-Evaluation-and-Release-Gates/README.md) | AI Evaluation and Release Gates | Phase 4 | $5-20 | 📝 Planned |
| [24](24-AI-FinOps-Cost-Tracking/README.md) | AI FinOps - Token and Cost Tracking | Phase 4 | Minimal | 📝 Planned |
| [25](25-Reliability-Load-Testing-and-DR/README.md) | Reliability - Load Testing, Quotas and DR | Phase 4 | $5-15 | 📝 Planned |
| [26](26-Terraform-Infrastructure-as-Code/README.md) | Terraform - Infrastructure as Code | Phase 5 | Same as manual build | 📝 Planned |
| [27](27-CICD-Pipeline-with-AI-Evaluation-Gates/README.md) | CI/CD Pipeline with AI Evaluation Gates | Phase 5 | Minimal | 📝 Planned |
| [28](28-Production-Readiness-and-Operations/README.md) | Production Readiness Checklist and Runbooks | Phase 4 | None | 📝 Planned |
| [99](99-Cleanup-All-Resources/README.md) | Cleanup All Resources | All phases | Stops charges | 📝 Planned |

## AWS Services Used
Amazon Bedrock (foundation models, Knowledge Bases, Guardrails, Evaluations) · Titan Text Embeddings V2 · Amazon S3 · Amazon S3 Vectors · AWS Lambda · Amazon API Gateway · Amazon Cognito · AWS IAM · AWS KMS · Amazon VPC + PrivateLink endpoints · Amazon EventBridge · Amazon CloudWatch · AWS X-Ray · AWS CloudTrail · AWS WAF · AWS Budgets / Cost Explorer · Terraform · CI/CD

## How to Use This Repository
1. Work through the modules **in order** - each depends on the previous ones.
2. Every module README follows the same structure: Objective → Architecture Context → Prerequisites → numbered Steps → Validation Checklist → Cost Impact → Cleanup → Troubleshooting → Verified Configuration Log.
3. Approve the cost of each billable step before creating resources.
4. Record verified values in the module's log so the documentation always reflects what actually worked.

## Cost and Safety Rules
- Use a **dedicated sandbox account**; never production data.
- Budget with alerts is created in module 01 before anything else.
- Every resource is tagged `project=northwind-rag`, `env`, `component`, `owner`.
- Time-boxed resources (VPC interface endpoints, optional OpenSearch Serverless) are deleted the same day.
- Full teardown: [`99-Cleanup-All-Resources`](99-Cleanup-All-Resources/README.md).

## Security Rules for This Repo
- Never commit AWS credentials, access keys, account emails, tokens, `.tfvars` with secrets, or real documents.
- All sample documents are **synthetic**.
- `test-fixtures/` contains deliberate prompt-injection content for security testing only.

## Prerequisites
- AWS sandbox account with an MFA-protected admin role
- Familiarity with AWS IAM, VPC, S3 and the AWS Console
- Later phases: Python 3.12+, AWS CLI v2, Terraform, Git

## Disclaimer
Educational project. Pricing figures are estimates that must be re-checked against official AWS pricing pages; AWS console layouts change over time.
