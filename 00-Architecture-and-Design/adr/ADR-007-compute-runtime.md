# ADR-007: Compute runtime

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
The orchestrator is a short, bursty, I/O-bound request handler.

## Decision
AWS Lambda (Python), deployed in private subnets, reserved concurrency aligned to Bedrock quotas.

## Alternatives Considered
ECS Fargate (long streams, steady load, containers); App Runner.

## Consequences
No idle cost; cold starts measured. Revisit if p95 latency or streaming requirements exceed Lambda/API Gateway limits.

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
