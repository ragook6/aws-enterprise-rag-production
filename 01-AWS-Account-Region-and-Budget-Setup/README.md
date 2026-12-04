# 01 - AWS Account, Region and Budget Setup

**Phase:** Phase 2 - AWS Console Implementation

| Planned | Implemented | Tested | Production-approved |
|---|---|---|---|
| ✅ | ⬜ | ⬜ | ⬜ |

> ⚠️ **Draft outline.** Console paths and settings below are the *planned* approach. They are verified against current AWS documentation and your live console during the guided build, then this README is updated with the exact verified values in the *Verified Configuration Log*.

## Objective
Confirm a safe sandbox account posture, fix the working Region to us-east-1, and put a cost safety net (Budget + alerts + tagging standard) in place before any billable resource exists.

## Architecture Context
Foundation for every later module. Cost allocation tags defined here (`project`, `env`, `component`, `owner`) are applied to every resource.

## Prerequisites
- Dedicated AWS sandbox account (not production, no real data)
- Signed in with an admin role/user that has MFA - never the root user for daily work

## Step-01: Confirm account and identity
- Top-right account menu: note the **account ID** and the identity you are signed in as.
- Confirm MFA is enabled on that identity (IAM → Users → *your user* → Security credentials, or your IAM Identity Center user).
- Never record access keys, passwords or account email in this repo.

## Step-02: Set the Region
- Region selector (top-right) → **US East (N. Virginia) us-east-1**.
- All modules assume us-east-1 unless stated otherwise.

## Step-03: Create the monthly cost budget
- Console: **Billing and Cost Management → Budgets → Create budget**.
- Budget type: cost budget; period: monthly; amount: **$75** (or your approved value).
- Alerts: actual 50%, actual 80%, actual 100%, forecasted 100% → your email.
- Name: `rag-sandbox-monthly-budget`.

## Step-04: Define the tagging standard
| Tag key | Example value | Purpose |
|---|---|---|
| `project` | `northwind-rag` | Cost allocation and filtering |
| `env` | `sandbox` | Environment |
| `component` | `ingestion` / `query` / `vector-store` / `observability` | Cost per component |
| `owner` | `<your-alias>` | Accountability |

- After the first tagged resource exists (module 03+): **Billing and Cost Management → Cost allocation tags** → activate `project`, `env`, `component`. Tags can take up to 24 h to appear.

## Step-05: Optional: Cost Anomaly Detection
- **Billing and Cost Management → Cost Anomaly Detection** → create a monitor for AWS services with an email alert.

## Validation Checklist
- [ ] Budget shows status *OK* with 4 alert thresholds
- [ ] Alert email subscription confirmed
- [ ] Region is us-east-1
- [ ] Tagging standard recorded below

## Cost Impact
Budgets: the first budgets in an account are free (confirm current free allowance on the pricing page). Cost allocation tags and anomaly detection: no charge.

## Cleanup
Keep the budget for the entire project. Delete it only in module 99.

## Troubleshooting
| Symptom / error | Likely cause | Resolution |
|---|---|---|
| _recorded during the build_ | | |

## Verified Configuration Log
| Date | Setting | Verified value | Evidence (console status / output) |
|---|---|---|---|
| _pending_ | | | |
