# 20 - Advanced Retrieval - Chunking, Hybrid Search, Metadata, Reranking

**Phase:** Phase 3 - Advanced RAG and Application Engineering

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Improve retrieval quality with measured experiments: chunking strategies, embedding dimensions, metadata filtering, reranking, and (if justified) hybrid search.

## Architecture Context
Each change is compared before/after on the golden dataset (module 23 harness).

## Prerequisites
- Phase 2 complete
- Golden dataset v1

## Step-01: Baseline
- Record recall@k / precision@k / faithfulness for the module 07 configuration.

## Step-02: Chunking experiments
- Fixed-size vs hierarchical vs semantic chunking; record results.

## Step-03: Reranking
- Enable a Bedrock reranker model in `Retrieve`; measure quality vs latency vs cost.

## Step-04: Hybrid search decision
- If exact-match queries (policy IDs, error codes) fail, run a same-day OpenSearch Serverless comparison and update ADR-004.

## Step-05: Context window management
- Cap retrieved tokens; measure impact on cost and faithfulness.

## Validation Checklist
- [ ] Every change has before/after metrics
- [ ] ADR-004/005 updated with evidence

## Cost Impact
Re-ingestion embeddings, reranker queries, optional OpenSearch Serverless hours.

## Cleanup
Delete experimental KBs / collections the same day.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
