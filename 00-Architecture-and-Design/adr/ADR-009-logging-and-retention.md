# ADR-009: Prompt/response logging and retention

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
Bedrock model invocation logging and application logs can capture prompts and retrieved confidential text.

## Decision
Enable model invocation logging to a KMS-encrypted log group/bucket with restricted access. Application logs record IDs, token counts, latency and citation URIs - not full confidential text. Retention: 30 days in sandbox; production retention set by data-classification policy.

## Alternatives Considered
Log everything (best debuggability, highest data risk); log nothing (no audit/eval trail).

## Consequences
Balances evaluation/debugging needs with confidentiality. Revisit with security/compliance owners for production.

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
