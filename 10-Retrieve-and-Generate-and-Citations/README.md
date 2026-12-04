# 10 - Retrieve-and-Generate and Citation Validation

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Generate grounded answers with citations in the console and validate citation correctness and unanswerable-question behavior.

## Architecture Context
Console equivalent of query path steps 7-11 (application version comes in module 13).

## Prerequisites
- Module 09

## Step-01: Generate responses
- Test KB with **Generate responses on** → select the Claude model → run golden questions.

## Step-02: Validate citations
- For each answer, open the cited chunk and confirm it supports the claim. Record correct / incorrect.

## Step-03: Unanswerable questions
- Ask G004; expected behavior is a clear 'not found in available documents' response.

## Validation Checklist
- [ ] Citations point to correct documents
- [ ] Unanswerable question handled without fabrication

## Cost Impact
Generation tokens: around $1 for a test session.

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
