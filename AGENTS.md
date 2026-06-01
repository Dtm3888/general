# AGENTS.md

Guidance for AI agents working in this repository.

## Repository overview

This repository (`general`) is currently a **minimal placeholder**: it contains only `README.md` and Git metadata. There is no application source, package manifests, Docker Compose, CI workflows, or service entrypoints checked in yet.

When application code is added, update this file and the VM update script (via Cursor Cloud environment setup) to match the real stack.

## Cursor Cloud specific instructions

### What runs here

There are **no dev servers, databases, or background services** defined in this repository. Nothing needs to be started for local development until real project files land (for example `package.json`, `docker-compose.yml`, or similar).

### Update script behavior

The VM startup update script is intentionally a no-op (`true`) because there are no lockfiles or dependency trees to refresh.

### Lint / test / build / run

Not applicable until tooling is added. After adding a stack, document the standard commands here and in `README.md`, for example:

| Task | Command (fill in when code exists) |
|------|-------------------------------------|
| Install deps | TBD |
| Lint | TBD |
| Test | TBD |
| Dev server | TBD |

### Git workflow

Use normal Git commands from `/workspace` (repository root). The default branch is `main`.

### Gotchas

- Do not assume a monorepo, Node, Python, or Docker setup exists—verify manifests on disk before running install or dev commands.
- If the workspace should contain a full application but only shows `README.md`, confirm the correct repository/branch was cloned before spending time on dependency installation.
