# 09 - Retrieval-Only Testing

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Test retrieval in isolation - chunks, scores, and metadata filters - before involving a generator model.

## Architecture Context
Step 7-8 of the query path. Retrieval quality bounds answer quality.

## Prerequisites
- Module 08

## Step-01: Retrieval without generation
- KB → **Test knowledge base** → turn **Generate responses off** → ask questions from `23-AI-Evaluation-and-Release-Gates/golden-dataset/golden-v0.jsonl`.
- Record top chunks, source URIs and scores.

## Step-02: Apply metadata filters
- In the test configuration add a filter on `allowed_groups` (e.g. contains `all-employees`) and repeat the confidential questions. Confidential chunks must disappear.

## Validation Checklist
- [ ] Expected source appears in top-5 for answerable questions
- [ ] Filter removes confidential chunks for non-HR context

## Cost Impact
Query embeddings + vector queries: negligible.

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
