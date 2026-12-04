# 15 - API Gateway - Secure API

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Expose `POST /v1/ask` with a Cognito authorizer and throttling, passing verified claims to the Lambda.

## Architecture Context
Steps 3-5 of the query path.

## Prerequisites
- Modules 13, 14

## Step-01: Create the API
- Choose REST vs HTTP API per ADR-008 (record decision). Resource `/v1/ask`, method POST, Lambda proxy integration.

## Step-02: Authorizer
- Cognito user-pool / JWT authorizer referencing the module 14 pool and app client.

## Step-03: Throttling
- Stage-level rate and burst limits; usage plan if REST.

## Step-04: Test
- Call with no token (expect 401), with alice's token, with hana's token.

## Validation Checklist
- [ ] 401 without token
- [ ] 200 with valid token
- [ ] Lambda receives claims from authorizer context, not from the request body

## Cost Impact
Per-request pricing - cents for lab traffic.

## Cleanup
Delete API in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
