# 27 - CI/CD Pipeline with AI Evaluation Gates

**Phase:** Phase 5 - Terraform and CI/CD Automation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Pipeline: commit → validation → security scanning → unit tests → infra validation → deploy to test → AI evaluations → approval gate → production deploy → post-deploy monitoring, with rollback.

## Architecture Context
Deployment architecture.

## Prerequisites
- Modules 23, 26

## Step-01: Pipeline design
- Tooling decision (GitHub Actions with OIDC to AWS vs CodePipeline) recorded as an ADR.

## Step-02: Gates
- Evaluation gates from module 23 block promotion automatically.

## Step-03: Rollback
- Lambda aliases/versions, guardrail versions, KB data-source rollback procedure.

## Validation Checklist
- [ ] A failing evaluation blocks promotion
- [ ] Rollback drill executed

## Cost Impact
CI minutes / CodeBuild minutes.

## Cleanup
Disable pipeline in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
