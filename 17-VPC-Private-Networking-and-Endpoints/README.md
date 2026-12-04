# 17 - VPC Private Networking and Interface Endpoints

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Move the orchestrator into private subnets and reach Bedrock only through interface endpoints (ADR-010).

## Architecture Context
Network architecture; production pattern validated in a time-boxed sandbox window.

## Prerequisites
- Module 13

## Step-01: Create the VPC
- **VPC → Create VPC → VPC and more**: 2 AZs, private subnets only, **no NAT gateway**, S3 gateway endpoint.

## Step-02: Create interface endpoints
- bedrock-runtime, bedrock-agent-runtime, CloudWatch Logs (+ any others the code needs); private DNS on; security group allowing 443 from the Lambda SG; endpoint policies scoped to project resources.

## Step-03: Attach Lambda to VPC
- Lambda → Configuration → VPC → private subnets + Lambda SG; add VPC-access permissions to the role.

## Step-04: Prove no internet egress
- Function still answers questions; an outbound call to a public URL fails.

## Validation Checklist
- [ ] End-to-end call works via endpoints
- [ ] No NAT / internet path
- [ ] Endpoint policies recorded

## Cost Impact
Interface endpoints are billed per endpoint per AZ per hour plus data processed - create, validate, record, then remove the same day.

## Cleanup
**Delete endpoints immediately after validation** (or detach Lambda from VPC). Full VPC deletion in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
