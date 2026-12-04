# Cost Model

> Estimates use public on-demand pricing for us-east-1 and **must be re-checked** on the official pricing pages before each billable step. Actual lab costs are recorded from Cost Explorer.

## Initial Estimate - Phases 1-2 (sandbox)
| Item | Assumption | Estimate |
|---|---|---|
| Bedrock generation | ~500 queries × ~4k input / 500 output tokens, Sonnet-class at $3 / $15 per 1M tokens | ~$10 |
| Embeddings | 50 docs + re-syncs, Titan V2 | < $1 |
| S3 + S3 Vectors | Small corpus | < $1 |
| KMS | 3 customer-managed keys (prorated monthly fee + requests) | ~$3/month |
| Lambda, API Gateway, Cognito | Lab traffic, few users | < $1 |
| CloudWatch | Logs, metrics, one dashboard | $2-5 |
| VPC interface endpoints | ~4 endpoints × 2 AZs, module 17 only | ~$2/day while they exist |
| OpenSearch Serverless (optional) | Dev/test floor, same-day teardown | Confirm pricing before creation |
| **Total Phases 1-2** | | **≈ $20-40** |

## Unit Economics (to be measured in module 24)
- Cost per query = (input tokens × input price) + (output tokens × output price) + retrieval + guardrail + amortized infra
- Cost per successful answer = total cost / answers passing quality checks

## Measured Lab Costs
| Date range | Service | Actual (USD) | Notes |
|---|---|---|---|
| _pending_ | | | |
