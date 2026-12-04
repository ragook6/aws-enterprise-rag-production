# ADR-010: Network isolation

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
Production traffic from the orchestrator to Bedrock should not traverse the public internet, and the function should have no general egress.

## Decision
Lambda in private subnets (2 AZs), no NAT gateway; interface VPC endpoints for bedrock-runtime and bedrock-agent-runtime (+ CloudWatch Logs, etc.), S3 gateway endpoint; endpoint policies scoped to project resources.

## Alternatives Considered
Public Lambda (simplest, no endpoint cost); NAT gateway egress (cost + broader egress).

## Consequences
Endpoints are billed per hour per AZ; in the sandbox they are created only in module 17 and removed afterwards.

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
