# ADR-008: API layer and identity

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
The API must authenticate users, carry group membership, throttle callers and be protectable by WAF.

## Decision
Amazon API Gateway with a Cognito JWT/user-pool authorizer, usage-plan/stage throttling and AWS WAF (prod). Cognito federates the corporate IdP (SAML/OIDC) and maps IdP groups to Cognito groups.

## Alternatives Considered
ALB + OIDC auth (good for containers); IAM Identity Center for internal-only tools; Lambda authorizer with custom IdP validation.

## Consequences
Group claims become the security input for ADR-006, so group mapping and token lifetime are security-critical configuration.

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
