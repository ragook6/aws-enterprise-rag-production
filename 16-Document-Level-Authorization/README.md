# 16 - Document-Level Authorization and Isolation Tests

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Prove that retrieval is permission-aware: cross-user isolation, confidential-doc protection and revocation.

## Architecture Context
Implements ADR-006. This module produces the evidence for the '0 leaks' release gate.

## Prerequisites
- Module 15

## Step-01: Wire the filter
- Orchestrator builds `allowed_groups` filter from authorizer claims only; post-retrieval check denies chunks without matching groups.

## Step-02: Isolation test matrix
| User | Question | Expected |
|---|---|---|
| alice | Staff Engineer salary band | No compensation content |
| hana | Staff Engineer salary band | Answer with citation |
| felix | SEV1 response time | No incident-matrix content |

## Step-03: Revocation test
- Remove hana from `hr`; measure time until access is lost (token refresh) and record.

## Step-04: Tampering test
- Send a request body claiming `groups: ["hr"]` as alice → must have no effect.

## Validation Checklist
- [ ] 0 unauthorized chunks returned across the matrix
- [ ] Revocation latency recorded
- [ ] Tampering has no effect

## Cost Impact
Tokens for test runs.

## Cleanup
None.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
