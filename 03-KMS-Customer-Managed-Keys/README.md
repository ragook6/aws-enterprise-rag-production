# 03 - KMS Customer-Managed Encryption Keys

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Create customer-managed KMS keys that encrypt documents, vectors and logs, with key policies we fully understand.

## Architecture Context
Encryption at rest for S3 docs (module 04), S3 Vectors (module 06), and CloudWatch/invocation logs (module 05). Service roles are granted key usage later.

## Prerequisites
- Module 01 complete

## Step-01: Create the documents key
- **KMS → Customer managed keys → Create key** → Symmetric, Encrypt and decrypt, single-Region.
- Alias: `alias/northwind-rag-docs`; tags per module 01.
- Key administrators: your admin role only. Key users: none yet (granted to service roles in later modules).

## Step-02: Create the vectors key
- Same settings, alias `alias/northwind-rag-vectors`.

## Step-03: Create the logs key
- Same settings, alias `alias/northwind-rag-logs`.
- CloudWatch Logs requires a key-policy statement allowing the `logs.us-east-1.amazonaws.com` service principal - added in module 05.

## Step-04: Review the key policy
- Open each key → **Key policy** tab → read every statement. Record why each principal is present.

## Validation Checklist
- [ ] 3 keys enabled with aliases and tags
- [ ] Automatic key rotation decision recorded
- [ ] Key policies reviewed

## Cost Impact
Each customer-managed key has a monthly fee plus per-request charges - confirm on the KMS pricing page.

## Cleanup
Keys are scheduled for deletion (7-30 day waiting period) only in module 99, after all encrypted data is deleted.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
