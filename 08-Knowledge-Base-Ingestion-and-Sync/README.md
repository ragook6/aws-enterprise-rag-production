# 08 - Knowledge Base Ingestion and Sync

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Run the first ingestion job and learn to read sync results, warnings and failures - including metadata-file errors.

## Architecture Context
Ingestion path A-G in the architecture diagram.

## Prerequisites
- Module 07

## Step-01: Run the sync
- KB → Data source → **Sync**. Watch status move to Complete.

## Step-02: Inspect sync results
- Record documents scanned / added / failed. Open any warnings (unsupported file, metadata parse errors).

## Step-03: Test an update and a deletion
- Edit one document (bump `doc_version`), delete another, re-sync; record the modified/deleted counts.

## Validation Checklist
- [ ] All 9 documents indexed
- [ ] Metadata attributes present on chunks (verified in module 09)
- [ ] Update and delete reflected after re-sync

## Cost Impact
Embedding tokens for ~9 short docs: cents.

## Cleanup
None.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
