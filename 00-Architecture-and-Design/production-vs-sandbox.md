# Production Target vs Sandbox Implementation

| Capability | Production target | Sandbox implementation | Validated in sandbox? |
|---|---|---|---|
| Accounts | Separate sandbox / test / prod under AWS Organizations; SCPs; log-archive account | Single dedicated sandbox account | Partially (no SCP/Org validation) |
| Identity | Corporate IdP federated into Cognito | Cognito local users + groups | No - federation not validated |
| Vector store | S3 Vectors (or OpenSearch Serverless with redundancy if hybrid required) | S3 Vectors; optional same-day OpenSearch comparison | Functionally yes; scale no |
| Compute | Lambda in private subnets across 2 AZs, reserved concurrency | Same, smaller limits | Functionally yes |
| Network | Interface endpoints always on | Endpoints only during module 17, then removed | Yes, time-boxed |
| WAF | Managed + rate-based rules | Optional, module 22 | Optional |
| Availability / DR | 99.9%, documented DR Region rebuild | Not exercised | **No** |
| Throughput / quotas | Load-tested against Bedrock quotas | Light load test only | **No** (limited) |
| Cost | Measured at real traffic | Measured at lab traffic | Lab only |

> Rule: nothing in this repo is labeled **production-approved** without evidence recorded in the module's *Verified Configuration Log*.
