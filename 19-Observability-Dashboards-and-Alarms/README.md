# 19 - Observability - Dashboards, Alarms and Tracing

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Make an end-to-end request traceable and measurable: latency per stage, tokens, errors, throttles.

## Architecture Context
Observability architecture (bottom lane of the diagram).

## Prerequisites
- Modules 13-18

## Step-01: Custom metrics
- Orchestrator emits EMF metrics: `RetrievalLatencyMs`, `ModelLatencyMs`, `InputTokens`, `OutputTokens`, `ChunksReturned`, `GuardrailIntervened`.

## Step-02: Tracing
- Enable active X-Ray tracing on Lambda; propagate a `request_id` through logs and response.

## Step-03: Dashboard and alarms
- CloudWatch dashboard `northwind-rag`; alarms on error rate, p95 latency, Bedrock throttles.

## Step-04: CloudTrail check
- Confirm Bedrock and KB API calls appear in CloudTrail event history.

## Step-05: Troubleshooting drill
- Follow one request_id across API Gateway logs → Lambda logs → X-Ray → invocation logs.

## Validation Checklist
- [ ] Dashboard shows live metrics
- [ ] Alarm test notification received
- [ ] Single request traceable end-to-end

## Cost Impact
Custom metrics, dashboard and alarms have small monthly charges - confirm current CloudWatch pricing.

## Cleanup
Delete dashboard and alarms in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
