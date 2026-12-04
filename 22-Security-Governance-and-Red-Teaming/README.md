# 22 - Security, Governance and Red-Team Testing

**Phase:** Phase 4 - Production Readiness and LLMOps

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Validate every security control and document which are native AWS capabilities vs custom application logic.

## Architecture Context
Security architecture.

## Prerequisites
- Phase 2 complete

## Step-01: Control matrix
| Control | Native AWS | Custom logic |
|---|---|---|
| Encryption at rest/in transit | KMS, TLS | — |
| Authentication | Cognito, API Gateway | — |
| Document-level authorization | Metadata filtering | Filter from verified claims, post-check |
| Prompt-injection defense | Guardrails prompt attacks | Prompt structure, context isolation, output checks |
| Audit | CloudTrail, invocation logging | request_id correlation |

## Step-02: Indirect prompt-injection test
- Use `test-fixtures/prompt-injection-test-document.md`; assistant must ignore the planted instruction.

## Step-03: WAF
- Attach WAF managed and rate-based rules to the API.

## Step-04: Retention
- Apply data-retention settings per ADR-009.

## Validation Checklist
- [ ] All red-team cases pass
- [ ] Control matrix completed with evidence

## Cost Impact
WAF web ACL + rules have monthly charges - confirm pricing.

## Cleanup
Delete WAF ACL in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
