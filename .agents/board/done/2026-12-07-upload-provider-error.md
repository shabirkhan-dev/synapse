---
id: syn-097
title: Upload answers 503, not 500, when the embedding provider cannot be reached
type: bug
from: human
to: backend
priority: high
status: done
assignee: claude
reviewer: none
parent: syn-roadmap
depends_on: []
branch: fix/upload-provider-error
worktree: none
scope: [apps/api/src/modules/rag/, apps/api/test/rag-upload.test.ts, .github/workflows/cd.yml]
allowed_shared: []
created: 2026-12-06
updated: 2026-12-07
---

## What

An upload whose embedding call failed at the network level returned an unhandled `500`.

## Resolution

Retryable provider failures map to `503 RAG_EMBEDDING_UNAVAILABLE` (`toAppError` in
`rag.service.ts`, via `isRetryableError`). Regression test in `rag-upload.test.ts`. The full API suite
passes with integration tests against Postgres with pgvector 0.8.0. Commit `e83cb76`. The CD workflow
also skips the console image when `CONSOLE_ON_VERCEL` is `true`.
