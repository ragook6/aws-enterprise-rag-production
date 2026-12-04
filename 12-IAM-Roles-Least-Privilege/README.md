# 12 - IAM Roles - Least Privilege

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Create the orchestrator Lambda execution role with only the actions and resource ARNs it needs.

## Architecture Context
Security foundation for modules 13, 17 and 18.

## Prerequisites
- Modules 05, 07, 11 (ARNs available)

## Step-01: Collect ARNs
- KB ARN, model / inference-profile ARNs, guardrail ARN, log group ARN, KMS key ARNs.

## Step-02: Create the role
- **IAM → Roles → Create role** → trusted entity Lambda → name `northwind-rag-orchestrator-role`.
- Inline policy scoped to: `bedrock:Retrieve` (KB ARN), `bedrock:InvokeModel` / `InvokeModelWithResponseStream` (model ARNs), `bedrock:ApplyGuardrail` (guardrail ARN), CloudWatch Logs, X-Ray.

## Step-03: Validate with IAM Access Analyzer
- Run policy validation; record findings.

## Validation Checklist
- [ ] No wildcard resources except where the API requires it (documented)
- [ ] Access Analyzer findings reviewed

## Cost Impact
No charge.

## Cleanup
Delete in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
