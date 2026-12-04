# 14 - Cognito User Authentication and Groups

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Create the user pool, groups and test users that produce JWTs carrying group membership.

## Architecture Context
Identity for ADR-008; groups feed ADR-006 authorization.

## Prerequisites
- Module 01

## Step-01: Create the user pool
- **Cognito → User pools → Create**; sign-in with email; MFA policy; app client (no secret for test client).

## Step-02: Create groups
- `all-employees`, `hr`, `finance`, `it-sec`.

## Step-03: Create test users
- `alice` (all-employees), `hana` (all-employees + hr), `felix` (all-employees + finance). Use synthetic emails you control.

## Step-04: Obtain tokens
- Sign in via managed login / hosted UI; decode the ID token and confirm the `cognito:groups` claim.

## Validation Checklist
- [ ] Tokens contain expected group claims
- [ ] Token lifetimes recorded (affect revocation latency)

## Cost Impact
Within Cognito free allowance at this user count - confirm current pricing.

## Cleanup
Delete pool in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
