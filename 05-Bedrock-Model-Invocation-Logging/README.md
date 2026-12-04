# 05 - Bedrock Model Invocation Logging

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Capture every model invocation (metadata and, per ADR-009, optionally text) to an encrypted destination for audit, troubleshooting and evaluation.

## Architecture Context
Observability and audit foundation for the LLMOps modules (19, 23, 24).

## Prerequisites
- Module 03 (logs key)

## Step-01: Prepare the log group
- **CloudWatch → Log groups → Create** `/aws/bedrock/northwind-rag/invocations`, retention 30 days, KMS `alias/northwind-rag-logs` (add the CloudWatch Logs service principal to the key policy first).

## Step-02: Enable invocation logging
- **Bedrock → Settings → Model invocation logging** → enable → choose destination(s) and data types per ADR-009 → create/choose the service role.

## Step-03: Generate and inspect a log entry
- Invoke the model in the playground; open the log group and inspect fields: model ID, input/output token counts, latency, identity.

## Validation Checklist
- [ ] Invocation log entries appear within minutes
- [ ] Logs encrypted with the logs key
- [ ] Retention set

## Cost Impact
CloudWatch Logs ingestion and storage - small at lab volume.

## Cleanup
Disable logging and delete the log group in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
