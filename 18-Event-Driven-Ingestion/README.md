# 18 - Event-Driven Ingestion

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Automatically sync the Knowledge Base when documents are added, changed or deleted.

## Architecture Context
Ingestion path B-D.

## Prerequisites
- Modules 07, 12

## Step-01: Enable EventBridge notifications on the bucket
- S3 bucket → Properties → Amazon EventBridge → **On**.

## Step-02: Create the sync Lambda
- Calls `StartIngestionJob`; handles `ConflictException` when a job is already running (only one job per data source at a time) with a debounce/retry strategy.

## Step-03: Create the rule
- **EventBridge → Rules** → pattern for Object Created / Object Deleted on the docs bucket → target sync Lambda.

## Step-04: Test
- Upload a new doc + metadata; confirm a sync job starts and the doc becomes retrievable.

## Validation Checklist
- [ ] Upload triggers ingestion
- [ ] Delete removes content after sync
- [ ] Concurrent uploads do not fail permanently

## Cost Impact
EventBridge and Lambda: negligible; embedding tokens per change.

## Cleanup
Delete rule and function in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
