# CLAUDE.md

## Overview
Node.js/Express proxy that receives Gitea webhooks and forwards them to the
Claude Code Routines API, adding headers Gitea can't send itself. See
`README.md` for the request flow and `docs/` for deployment details.

## Commands
- Dev: `npm install && cp .env.example .env` (fill in real values), then `node server.js`
- Test: none configured yet
- Lint: none configured yet
- Build: none (plain Node.js, no build step)
- Syntax check: `node --check server.js`

## Architecture
Single-file Express server (`server.js`) exposing `POST /gitea-webhook` and
`GET /health`. No database, no persistent state beyond an in-memory dedup
cache. See `docs/` for deployment (currently Docker-only; see Gotchas).

## Conventions
- CommonJS (`require`/`module.exports`), no TypeScript, no build step.
- Keep the whole proxy in `server.js` unless it grows enough to justify splitting.

## Workflow quirks
- No test suite or linter exists yet; CI only runs the syntax check.

## Deployment
- Current: Docker image built from the repo `Dockerfile`, meant to run behind
  an existing nginx reverse proxy doing `proxy_pass` to `127.0.0.1:3000`.
- The project's deployment standard (see `docs/deployment.md`) expects a
  systemd unit, an idempotent `scripts/update.sh`, and an authenticated
  update-trigger endpoint. None of these exist yet in this repo.

## Gotchas
- Gitea's `X-Gitea-Event-Type` sub-event is needed to detect `issue_assign` /
  `pull_request_assign`; the coarse `X-Gitea-Event` header isn't enough (see
  README's "Known limitation" note on assignee diffing).
- `.env` is never committed; `.env.example` lists variable names only.

## Git workflow

```
feat/* ─┐
fix/*  ─┴─► development ──(release PR)──► main
                            hotfix/* ───► main
```

- `main` holds released code; `development` is the integration branch and the default branch.
  Both are protected: no deletion, no force push, no direct commits. Changes land only through
  PRs with green CI.
- New work: branch from `development` as `feat/<topic>` or `fix/<topic>` and open the PR against
  `development`. This also applies to Claude Code worktrees and cloud sessions: never use
  `claude/*` or other prefixes, and never target `main` from a feature branch.
- Urgent production fix: branch from `main` as `hotfix/<topic>` and open the PR against `main`.
  CI merges `main` back into `development` afterwards.
- Release: PR from `development` to `main`, merged with a merge commit (no squash or rebase).
- Head branches are deleted automatically after the merge.
- CI (`.github/workflows/ci.yml`, job `ci`) runs lint, tests and build on every push to every
  branch and on every PR. It must pass before merging.
- Versioning is automatic (`.github/workflows/version.yml`), `X.Y.Z` starting at `1.0.0`:
  a merge into `development` bumps Z; `development` → `main` bumps Y and resets Z; `hotfix/*` →
  `main` bumps Z. Every bump on `main` is tagged `vX.Y.Z`. X is only bumped by hand, in a PR that
  edits the files listed in `.github/version-files`. Never change the version otherwise, and leave
  `version-bot` commits alone.
