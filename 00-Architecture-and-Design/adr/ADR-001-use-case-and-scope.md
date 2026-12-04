# ADR-001: Use case and scope

- **Status:** Proposed (pending owner approval)
- **Date:** 2026-12-04
- **Deciders:** Project owner (architect), mentor

## Context
We need one realistic use case that exercises the hard production RAG problems without introducing agents, MCP, AgentCore or GraphRAG.

## Decision
Build the *Northwind Knowledge Assistant*: grounded, cited Q&A over synthetic HR/IT/Security/Finance documents with document-level access control.

## Alternatives Considered
Customer-support bot (weaker authorization story); code-search assistant (narrower audience); contract analysis (sensitive data risk).

## Consequences
Forces permission-aware retrieval, revocation, updates/deletions, unanswerable handling, injection defense and cost-per-answer measurement. Synthetic data keeps the sandbox safe.

## Evaluation Checklist
| Dimension | Notes |
|---|---|
| Why needed | |
| Why selected | |
| Integration | |
| Security | |
| Scalability | |
| Cost | |
| Operational responsibilities | |

## Evidence / Validation
_To be completed when the related module is implemented and tested._
