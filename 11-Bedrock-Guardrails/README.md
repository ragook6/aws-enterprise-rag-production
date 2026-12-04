# 11 - Bedrock Guardrails

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Create and version a guardrail for prompt attacks, sensitive information, denied topics and contextual grounding.

## Architecture Context
Steps 6 and 10 of the query path (`ApplyGuardrail` on input and output).

## Prerequisites
- Module 02

## Step-01: Create the guardrail
- **Bedrock → Guardrails → Create** `northwind-rag-guardrail` with custom blocked messages.

## Step-02: Configure policies
- Content filters incl. **prompt attacks**; denied topics (e.g. legal advice); sensitive information (PII mask/block); **contextual grounding** threshold (start ~0.7, tune in module 23).

## Step-03: Test and version
- Use the test pane with benign, malicious and PII prompts. Create **Version 1** and record its ID.

## Validation Checklist
- [ ] Prompt-attack test blocked
- [ ] PII masked
- [ ] Version created and ID recorded

## Cost Impact
Charged per text unit evaluated by each policy - confirm on the Bedrock pricing page.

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
