# ADR-003: Retrieve + Converse instead of RetrieveAndGenerate in the application

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
`RetrieveAndGenerate` is the fastest path, but the application needs control over prompt template, context budget, citation format, guardrail placement and per-request token/cost metrics.

## Decision
Use `RetrieveAndGenerate` in console testing (modules 10). The application uses KB `Retrieve` (with ACL filter) followed by Bedrock `Converse`/`ConverseStream`, wrapped by `ApplyGuardrail` on input and output.

## Alternatives Considered
RetrieveAndGenerate only (less control, simpler); custom retrieval directly against the vector store (bypasses KB features).

## Consequences
More code to own (prompting, citations), but enables reranking experiments, context-window management, exact token accounting, and model routing later.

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
