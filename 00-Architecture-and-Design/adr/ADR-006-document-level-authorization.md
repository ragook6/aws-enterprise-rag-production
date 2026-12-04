# ADR-006: Document-level authorization

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
Users must only receive content from documents their groups may read. Retrieval must never be the place where authorization is decided by user input.

## Decision
Each document carries an `allowed_groups` list in its `.metadata.json`. The orchestrator builds the KB `Retrieve` filter **only** from verified JWT group claims (from API Gateway authorizer context). Defense in depth: post-retrieval check that every returned chunk's `allowed_groups` intersects the caller's groups; deny on missing metadata. Evaluate the newer Bedrock ACL-aware retrieval feature as a candidate once availability/pricing are verified.

## Alternatives Considered
Separate KB per department (strong isolation, more cost/ops); separate vector index per group; Amazon Verified Permissions for fine-grained policies.

## Consequences
This is application-enforced (logical) isolation, not IAM-enforced. Revocation latency = group-claim lifetime (token TTL) + metadata re-sync time. Tested in module 16 and module 23 (0 leaks = hard gate).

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
