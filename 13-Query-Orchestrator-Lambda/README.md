# 13 - Query Orchestrator Lambda (Retrieve + Converse)

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Implement the first application code: retrieve with an ACL filter, build a grounded prompt, call Converse, return answer + citations + usage metrics.

## Architecture Context
Implements ADR-003. Code lives in `src/` (written during the guided build).

## Prerequisites
- Module 12

## Step-01: Create the function
- **Lambda → Create function** → Python (current supported runtime), arm64, role from module 12, timeout 30 s, env vars `KB_ID`, `MODEL_ID`, `GUARDRAIL_ID`, `GUARDRAIL_VERSION`.

## Step-02: Implement the handler
- Code walkthrough during build: input validation → guardrail (input) → `retrieve` with filter → prompt assembly with context cap → `converse` → guardrail (output) → structured response.

## Step-03: Test with events
- Lambda test events per golden question; record latency and token usage.

## Validation Checklist
- [ ] Correct answers with citations
- [ ] Token usage logged
- [ ] Errors return safe messages

## Cost Impact
Lambda invocations negligible; model tokens per test.

## Cleanup
Delete in module 99.

## Source Code
- `src/` - populated during the guided build (not pre-written, so every line is understood).

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
