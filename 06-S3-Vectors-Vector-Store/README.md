# 06 - S3 Vectors - Vector Bucket and Index

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Create the vector bucket and vector index manually so every setting (dimension, distance metric, metadata configuration) is understood rather than hidden behind Quick Create.

## Architecture Context
Vector store for the Knowledge Base (ADR-004).

## Prerequisites
- Module 03 (vectors key)
- Module 02 (embedding model + dimension decided)

## Step-01: Create the vector bucket
- **S3 → Vector buckets → Create vector bucket** → name `northwind-rag-vectors-<account-id>`; encryption: SSE-KMS with `alias/northwind-rag-vectors` (verify options shown).

## Step-02: Create the vector index
- Index name `northwind-kb-index`; **dimension 1024** (must equal the embedding model output); **distance metric cosine**.
- **Non-filterable metadata keys:** `AMAZON_BEDROCK_TEXT`, `AMAZON_BEDROCK_METADATA` (chunk text is large; filterable metadata is size-limited).

## Step-03: Record limits
- Record current per-index limits (metadata keys, filterable metadata size, top-k) from the S3 Vectors limitations page.

## Validation Checklist
- [ ] Vector bucket and index exist
- [ ] Dimension 1024, cosine
- [ ] Non-filterable keys configured

## Cost Impact
Charged for vector storage, PUTs and queries - negligible for this corpus. No idle compute charge.

## Cleanup
Delete index then bucket in module 99 (after deleting the Knowledge Base).

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
