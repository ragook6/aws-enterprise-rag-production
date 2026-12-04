# 23 - AI Evaluation and Release Gates

**Phase:** Phase 4 - Production Readiness and LLMOps

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Build offline and online evaluation: deterministic checks, LLM-as-a-judge, human review, Bedrock RAG evaluation jobs, and automated release gates.

## Architecture Context
LLMOps architecture. Golden dataset seed: [`golden-dataset/golden-v0.jsonl`](golden-dataset/golden-v0.jsonl).

## Prerequisites
- Modules 16, 20

## Step-01: Expand the golden dataset
- ≥ 50 cases across answerable, unanswerable, unauthorized, injection and multi-doc questions.

## Step-02: Deterministic evaluation
- Source match (recall@k), expected-substring checks, leak detection by document ID.

## Step-03: LLM-as-a-judge
- Faithfulness, answer relevance, citation correctness using a separate judge model and fixed rubric.

## Step-04: Bedrock Evaluations
- Run a managed RAG evaluation job; compare with custom harness.

## Step-05: Release gates
| Gate | Threshold |
|---|---|
| Unauthorized leaks | 0 |
| Recall@5 | ≥ 0.85 |
| Faithfulness | ≥ 0.90 |
| Citation correctness | ≥ 0.95 |
| Unanswerable handled | ≥ 90% |

## Validation Checklist
- [ ] Evaluation report committed (no confidential text)
- [ ] Gates automated for module 27

## Cost Impact
Judge-model tokens and evaluation job charges.

## Cleanup
Delete evaluation output buckets in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
