# ADR-004: Vector store

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
The KB needs a vector store supporting metadata filtering for ACLs at low idle cost in the sandbox, with a credible production path.

## Decision
Start with **Amazon S3 Vectors** (GA Dec 2025, native KB integration, no idle compute, filterable metadata). Adopt **OpenSearch Serverless** only if module 20 evaluation shows semantic-only retrieval misses exact-match queries (IDs, codes) that hybrid search fixes.

## Alternatives Considered
OpenSearch Serverless (hybrid search, richer queries, but OCU floor cost); Aurora PostgreSQL pgvector (SQL familiarity, instance/ACU cost); third-party (Pinecone, MongoDB Atlas, Redis) - extra vendor and data-egress governance.

## Consequences
Lowest lab cost. Text chunks must be stored as non-filterable metadata (filterable metadata is size-limited). Hybrid search and aggregations are not available on S3 Vectors - tracked as a known limitation.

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
