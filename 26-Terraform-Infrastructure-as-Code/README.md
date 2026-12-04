# 26 - Terraform - Infrastructure as Code

**Phase:** Phase 5 - Terraform and CI/CD Automation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Recreate the validated manual build as reusable Terraform modules, mapping every resource to the console step it replaces.

## Architecture Context
Automation after understanding.

## Prerequisites
- Phases 2-4 validated

## Step-01: Module layout
```
terraform/
  modules/  kms, s3-docs, s3-vectors, bedrock-kb, guardrail, iam,
            lambda-orchestrator, cognito, api-gateway, network, observability
  envs/     sandbox, test, prod
```

## Step-02: Console-to-Terraform mapping
| Console module | Terraform module / resource |
|---|---|
| 03 KMS | `modules/kms` |
| 04 S3 docs | `modules/s3-docs` |
| _…completed during build…_ | |

## Step-03: State
- Remote state in S3 with locking; state bucket encrypted; never committed.

## Validation Checklist
- [ ] `terraform plan` on a fresh account reproduces the validated configuration

## Cost Impact
Same as the manual build; state bucket negligible.

## Cleanup
`terraform destroy` per environment.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
