# 21 - Application Engineering - Boto3, Streaming, Retries and Throttling

**Phase:** Phase 3 - Advanced RAG and Application Engineering

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Harden the orchestrator: streaming responses, error taxonomy, retries with backoff and jitter, concurrency limits aligned to Bedrock quotas, prompt templates under version control.

## Architecture Context
Application layer reliability.

## Prerequisites
- Module 13

## Step-01: Error taxonomy
- Map Bedrock/KB exceptions (throttling, validation, access denied, service errors) to HTTP responses.

## Step-02: Retries
- Configure botocore retry mode and custom backoff for throttles.

## Step-03: Concurrency
- Reserved concurrency derived from module 02 quotas.

## Step-04: Streaming
- `ConverseStream` end-to-end; measure first-token latency.

## Step-05: Unit tests
- pytest with stubbed Bedrock clients.

## Validation Checklist
- [ ] Throttling handled gracefully under load
- [ ] Unit tests pass

## Cost Impact
Minimal.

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
