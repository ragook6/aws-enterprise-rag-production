# 07 - Bedrock Knowledge Base Creation

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Create the Knowledge Base connecting the S3 data source, embedding model and the existing S3 vector index.

## Architecture Context
Core managed RAG component (ADR-003).

## Prerequisites
- Modules 02, 04, 06

## Step-01: Start the wizard
- **Bedrock → Knowledge Bases → Create → Knowledge Base with vector store**. Name `northwind-kb`; description; tags.

## Step-02: Service role
- Create a new service role; afterwards inspect it in IAM and record its permissions (S3 read, KMS decrypt, embedding model invoke, S3 Vectors write/query).

## Step-03: Data source
- Amazon S3 → `northwind-rag-docs-...` bucket. Parsing: default parser initially. Chunking: **fixed-size, ~300 tokens, 20% overlap** (baseline for module 20 comparisons).

## Step-04: Embeddings and vector store
- Embeddings: Titan Text Embeddings V2, 1024 dimensions, float.
- Vector store: **use an existing vector store → S3 Vectors** → select bucket and `northwind-kb-index`.

## Validation Checklist
- [ ] KB status Available
- [ ] Data source created (not yet synced)
- [ ] Service role permissions recorded

## Cost Impact
No charge for the KB object itself; embedding tokens are charged at sync time.

## Cleanup
Delete data source and KB in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
