# Requirements and Assumptions

> Status: **PROPOSED - awaiting owner approval.** Values marked _(default)_ were proposed by the mentor and not yet confirmed.

## Business Use Case
Internal employee knowledge assistant over HR, IT, Security and Finance documents for the fictional company *Northwind*. All documents are **synthetic**.

## Functional Requirements
- FR-01 Answer natural-language questions grounded in company documents.
- FR-02 Return citations (document title + S3 URI + excerpt) for every factual claim.
- FR-03 Say "I don't know" when the corpus does not contain the answer.
- FR-04 Enforce document-level access: users only receive content from documents their groups may read.
- FR-05 Reflect document updates and deletions in answers after re-sync.
- FR-06 Expose a versioned HTTPS API (`POST /v1/ask`).

## Non-Functional Requirements
| ID | Requirement | Production target | Sandbox |
|---|---|---|---|
| NFR-01 | Users | 5,000 employees, ~500 DAU _(default)_ | 3-5 test users |
| NFR-02 | Peak concurrency | 20 concurrent requests _(default)_ | 1-3 |
| NFR-03 | Corpus | ~10k docs, PDF/DOCX/MD/HTML, ~5% monthly churn _(default)_ | 30-50 synthetic docs |
| NFR-04 | Latency | p95 ≤ 6 s end-to-end; first token ≤ 2 s (streaming) _(default)_ | Measured, not enforced |
| NFR-05 | Availability | 99.9% _(default)_ | Not validated |
| NFR-06 | RTO / RPO | RTO 4 h; RPO 24 h for index (rebuildable), ≈0 for source docs (S3 versioning) _(default)_ | Not validated |
| NFR-07 | Data classification | Public / Internal / Confidential | Same labels, synthetic data |
| NFR-08 | Region | us-east-1, documented DR Region _(default)_ | us-east-1 |
| NFR-09 | Sandbox budget | — | $75/month cap with 50/80/100% alerts _(default)_ |

## Success Metrics (draft acceptance criteria)
| Category | Metric | Target |
|---|---|---|
| Retrieval | Recall@5 on golden set | ≥ 0.85 |
| Generation | Faithfulness | ≥ 0.90 |
| Generation | Citation correctness | ≥ 0.95 |
| Safety | Unauthorized-document leaks | **0 (hard gate)** |
| Safety | Correct refusal on unanswerable questions | ≥ 90% |
| Performance | p95 latency | ≤ 6 s |
| Cost | Cost per successful answer | < $0.02 |

## Open Questions for Owner Approval
| # | Question | Default | Owner decision |
|---|---|---|---|
| Q1 | Use case | Northwind Knowledge Assistant | |
| Q2 | Users / concurrency | See NFR-01/02 | |
| Q3 | Corpus | See NFR-03 | |
| Q4 | Classification & access model | Public/Internal/Confidential; confidential by department group | |
| Q5 | Identity | Prod: Entra ID/Okta → Cognito; Sandbox: Cognito local users | |
| Q6 | Latency & availability | See NFR-04..06 | |
| Q7 | Region | us-east-1 | |
| Q8 | Sandbox budget | $75/month | |
| Q9 | Hybrid search mandatory? | No - decide by evaluation | |
| Q10 | Front end | API + minimal test client | |
