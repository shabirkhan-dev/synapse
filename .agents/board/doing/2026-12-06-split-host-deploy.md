---
id: syn-096
title: Split hosting: API and worker on a free VM, console on Vercel, database on a managed Postgres
type: feature
from: human
to: backend
priority: high
status: doing
assignee: claude
reviewer: none
parent: syn-roadmap
depends_on: [syn-052]
branch: feat/free-host-deploy
worktree: none
scope: [deploy/, docs/runbooks/deployment.md, .github/workflows/cd.yml, .agents/plans/roadmap.md]
allowed_shared: []
created: 2026-12-06
updated: 2026-12-06
---

## What

Run Synapse on free or already-owned infrastructure: the console on Vercel, the API and worker on
one always-on VM, and Postgres (pgvector) on a managed free database.

## Why / Context

The single-host stack (`deploy/compose.yml`) also runs Postgres and the console, which does not fit a
small free VM. The console needs the API on the same registrable domain (ADR-0007), so the split
must keep `console.<domain>` and `api.<domain>` as sibling hosts.

## Proposal or Ask

- `deploy/compose.api.yml`: Caddy, API and worker only; the database comes from `DATABASE_URL`.
- `deploy/Caddyfile.api`: routes `API_HOST` only.
- CD and the remote deploy take the compose file from the environment (`DEPLOY_COMPOSE`), so the same
  pipeline deploys either topology.
- Runbook: how to host the console on Vercel and point it at the API.

Definition of done: the compose file validates (`docker compose config`), CD passes the file through,
the runbook covers the split, lint/format/typecheck pass, and the branch is pushed.

## Scope

**In scope:** the files listed in `scope`.

**Out of scope:** running it on a real host or Vercel project (needs the user's accounts and domain).
