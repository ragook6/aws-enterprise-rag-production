# 02 - Bedrock Model Access and Playground Testing

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Confirm which foundation and embedding models are available to the account in us-east-1, complete any first-use requirements, and make a first invocation in the playground.

## Architecture Context
Generation (Claude) and embedding (Titan Text Embeddings V2) models are hard dependencies of the Knowledge Base (module 07) and orchestrator (module 13).

## Prerequisites
- Module 01 complete

## Step-01: Review the model catalog
- Console: **Amazon Bedrock → Model catalog**.
- Locate the planned Claude Sonnet-class model and **Titan Text Embeddings V2**.
- Record exact **model IDs** and whether invocation requires an **inference profile** (cross-Region IDs such as `us.` prefix).

## Step-02: Complete first-use requirements
- AWS changed the model-access process in 2025; follow what the console currently shows (e.g. an Anthropic first-use form or Marketplace subscription on first invoke).
- Record the exact flow you saw in the log below.

## Step-03: First invocation in the playground
- **Bedrock → Playgrounds → Chat / Text** → select the Claude model → ask: *"Explain RAG in two sentences."*
- Note input/output token counts and latency shown in the playground metrics.

## Step-04: Check service quotas
- **Service Quotas → AWS services → Amazon Bedrock** → search the model name → record on-demand requests-per-minute and tokens-per-minute quotas.
- These quotas drive Lambda concurrency limits in module 21.

## Validation Checklist
- [ ] Claude model returns a response in the playground
- [ ] Titan Embeddings V2 is available
- [ ] Model IDs / inference profile IDs recorded
- [ ] Quotas recorded

## Cost Impact
Pay per token only; a few playground prompts cost cents.

## Cleanup
Nothing to delete. Do not request provisioned throughput.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
