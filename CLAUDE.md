# CLAUDE.md

Guidance for Claude Code sessions working in this repository. Read fully before making changes.

## What VibeShield is

VibeShield is a B.Tech final-year major project: an agentic AI security platform for authorized, user-owned vibe-coded web apps. It scans a connected GitHub repo, investigates and validates findings in an isolated sandbox, proposes a patch, tests it, and opens a PR only after human approval.

Full design: [docs/architecture.md](docs/architecture.md)

## Current repo state

Feature 0 (foundation) is in progress. As of now only `docs/` and this file exist — the Django backend, Next.js frontend, and `docker-compose.yml` described below are the **planned** structure, not yet built. Check [docs/progress.md](docs/progress.md) for what's actually landed.

## Stack (planned)

- **Backend:** Python 3.12, Django 5.x + Django REST Framework, Celery 5.x, Redis 7, PostgreSQL 16 with pgvector
- **Frontend:** Node 20 LTS, Next.js 14 (App Router), TypeScript, Tailwind CSS
- **Sandbox:** Docker, isolated from the host — repository code never runs on the host machine

## Folder map (planned)

```
backend/        Django + DRF. Apps: projects, scans, agents, findings, tools, sandbox, remediation, integrations
frontend/       Next.js + TypeScript + Tailwind dashboard
docs/           architecture.md (full design), api.md, progress.md, collaboration.md
docker-compose.yml   Postgres+pgvector, Redis, backend, Celery worker, frontend
```

## How to run / test

Not available yet — `docker-compose.yml` and the backend/frontend scaffolds land in a follow-up PR to Feature 0. This section will be filled in then.

## Team

Chitresh and Keertana, on separate laptops with separate GitHub accounts and separate Claude Code sessions. **Neither of us can see the other's Claude chat** — this repository (code + this file + `docs/`) is our only shared context. Anything the other person's Claude needs to know must be written here or in `docs/`.

Keertana owns the GitHub repo; Chitresh is a collaborator. `main` is protected by a ruleset — no direct pushes, every change goes through a reviewed Pull Request.

## Ownership

**Chitresh — agent engine:** tools + audit logging (features 12, 14), LLM gateway (16), orchestrator (11), static scanners (4), mapper + analyzer agents (3, 5), investigation + validation (6, 7), remediation + verification (8, 9), diff rescans (18, stretch). Apps: `agents`, `tools`, `sandbox`, `remediation`.

**Keertana — platform, UI, benchmark:** auth + projects + GitHub connect (2, 1), scan API + queues (13), dashboard (15), approval UI + PR creation (10), reports (17), AI security memory (19), benchmark apps + evaluation (20). Apps: `projects`, `scans`, `integrations`, findings API, and `frontend/`.

The split can be swapped by mutual agreement — update this section if it changes.

## Team rules

- Never commit or push to `main`. One branch per feature, named `feature/<name>`.
- Ask before editing files outside the current feature's area.
- Ask before changing models in the other person's apps.
- Agree API shapes in `docs/api.md` before building against them.
- At the end of every feature, update `docs/progress.md` (and this file, if structure changed) in the same PR.
- Keep PRs small.

## Security rules

- Repository code under analysis runs only inside the Docker sandbox, never on the host.
- The LLM never gets shell access — only registered tools via the Tool Executor.
- The orchestrator, not the LLM, decides workflow state transitions.
- No GitHub PR is created by VibeShield without a human `Approval` record.
- Never commit `.env`, keys, or tokens.

## MVP scope

Next.js/Node apps on GitHub. Five vulnerability categories only: broken access control, injection, exposed secrets, authentication weaknesses, vulnerable dependencies. Runtime (sandbox) validation applies to access control, injection, and auth weaknesses; secrets and dependencies are confirmed from static evidence only.

## Priorities

Must-have: features 1–16 (dashboard uses polling, not live updates, for MVP). Should-have: 17 (reports), 19 (AI security memory), 20 (benchmark). Stretch: 18 (diff-based rescans), live WebSocket updates.

First milestone: one complete end-to-end slice — broken access control, on one benchmark app, through the whole loop (detect → investigate → validate → patch → test → approve → PR).
