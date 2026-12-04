# ADR-002: Account and Region strategy

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
Production AI workloads need blast-radius isolation, centralized audit, and model/Region guardrails.

## Decision
Production: separate sandbox, test and prod workload accounts under AWS Organizations; CloudTrail to a log-archive account; SCPs restricting Regions and allowed Bedrock models. Lab: a single dedicated sandbox account in us-east-1.

## Alternatives Considered
Single account with environment tags (weak isolation); multi-Region active-active (cost/complexity not justified by 99.9% target).

## Consequences
us-east-1 has broad Bedrock model and feature availability. DR is a documented rebuild in a secondary Region (RTO 4 h), not validated in the sandbox.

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
