# 99 - Cleanup All Resources

**Phase:** All phases

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Delete every billable resource in dependency-safe order.

## Architecture Context
Run at the end of the project or whenever pausing for a long period.

## Prerequisites
- Decide what (if anything) to keep

## Step-01: Order of deletion
1. API Gateway, WAF ACL
2. Lambda functions, EventBridge rule
3. VPC endpoints, VPC
4. Knowledge Base + data source
5. S3 vector index → vector bucket
6. Guardrail
7. Cognito user pool
8. Docs bucket (all object versions) and log buckets
9. CloudWatch log groups, dashboard, alarms; disable invocation logging
10. IAM roles/policies
11. KMS keys - schedule deletion last
12. Budget (optional, last)

## Step-02: Verify
- Cost Explorer next day: no unexpected services with charges; Tag Editor search for `project=northwind-rag` returns nothing.

## Validation Checklist
- [ ] No tagged resources remain
- [ ] No charges after 48 h

## Cost Impact
Stops ongoing charges. KMS keys bill until deletion completes.

## Cleanup
N/A

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
