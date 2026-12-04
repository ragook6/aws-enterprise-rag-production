# ADR-005: Embedding model

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
Chunk and query embeddings must be consistent, cost-efficient and supported by Bedrock KB and the chosen vector store.

## Decision
Titan Text Embeddings V2, 1024 dimensions, float, normalized; index distance metric cosine.

## Alternatives Considered
Titan V2 at 512/256 dims (cheaper storage, possible recall loss); Cohere Embed (multilingual strength).

## Consequences
Changing the embedding model later requires a full re-index - captured as an operational runbook. Compared in module 20.

## Evaluation Checklist
| Dimension | Notes |
|---|---|
| Why needed | |
| Why selected | |
| Integration | |
| Security | |
| Scalability | |
| Cost | |
| Operational responsibilities | |

## Evidence / Validation
_To be completed when the related module is implemented and tested._
