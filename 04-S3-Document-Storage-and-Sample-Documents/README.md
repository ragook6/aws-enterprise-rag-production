# 04 - S3 Document Storage and Sample Documents

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Create the encrypted, versioned source-of-truth bucket and upload the synthetic sample documents with their `.metadata.json` access-control sidecars.

## Architecture Context
Data source for the Knowledge Base (module 07). The `allowed_groups` metadata drives document-level authorization (ADR-006, module 16).

## Prerequisites
- Module 03 (docs key)

## Step-01: Create the bucket
- **S3 → Buckets → Create bucket** (general purpose).
- Name: `northwind-rag-docs-<account-id>-use1`; Object Ownership: ACLs disabled; **Block all public access: on**; Versioning: **enabled**.
- Default encryption: **SSE-KMS** with `alias/northwind-rag-docs`; **Bucket Key: enabled**. Tags per standard.

## Step-02: Enforce TLS
- Bucket → Permissions → Bucket policy → add a `Deny` statement for `aws:SecureTransport = false`.

## Step-03: Understand the sample documents
- Folder [`sample-documents/`](sample-documents/) mirrors the bucket layout: `public/`, `hr/`, `it/`, `security/`, `finance/`, `test-fixtures/`.
- Each document has a sibling `<file>.metadata.json` with `department`, `classification`, `allowed_groups`, `doc_version`, `effective_date`.
- `test-fixtures/prompt-injection-test-document.md` contains a **deliberate** malicious instruction for security tests.

## Step-04: Upload documents
- Upload the folder contents preserving prefixes (documents **and** metadata files).
- Verify each object shows SSE-KMS encryption.

## Validation Checklist
- [ ] Bucket private, versioned, SSE-KMS
- [ ] TLS-only policy in place
- [ ] 18 objects (9 docs + 9 metadata files) uploaded

## Cost Impact
S3 storage and requests for a few KB of data: negligible. KMS requests: negligible with Bucket Key enabled.

## Cleanup
Keep for later modules. Module 99 empties (all versions) and deletes the bucket.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
