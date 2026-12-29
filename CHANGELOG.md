# Changelog

This file is published with a public repository.

It must never contain IP addresses, hostnames, MAC addresses, internal paths, usernames, email addresses, vault IDs, credentials, or pane IDs.

Detailed private notes may go into `CHANGELOG.private.md`. That file is gitignored in a public repository. Do not commit it.

Newest first.

The format is inspired by [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Dates are Europe/Berlin, `YYYY-MM-DD`. This repository does not use Semantic Versioning.
Group bullets under the categories that apply: Added, Changed, Deprecated, Removed, Fixed, Security. Omit empty categories.


Use one heading per change: `## YYYY-MM-DD — title`. Under it, keep only the subsections that have items. End with a Why line.

## 2026-12-29 — Round 2: generated Role block, global hook migration, and agent-task form

### Added

- [`.github/ISSUE_TEMPLATE/agent-task.yml`](.github/ISSUE_TEMPLATE/agent-task.yml): structured `exec:` queue issue form.

### Changed

- [`AGENTS.md`](AGENTS.md): switched `## Role` + `### Routing` to generated markers sourced from `grok-bot-stack/docs/herdr-space-map.md`.

### Removed

- `.grok/config.toml`: superseded by the verified global `PreToolUse` hook (`~/.grok/hooks/pre-tool-guard.json` -> `grok-bot-stack/hooks/pre-tool-guard.sh`).

**Why:** Axel approved Round 2 of the agent setup unification on 2026-12-29.

## 2026-12-29 — Shared agent rulebook and permission guard

### Added

- [`.grok/config.toml`](.grok/config.toml): `[permission] deny` rules mirroring the shared hard limits (power actions, smart plugs, force-push, and reading `.env`).

### Changed

- [`AGENTS.md`](AGENTS.md): added `### Routing` under `## Role` with the network-reach split and link to [`grok-bot-stack/docs/agent-rules.md`](https://github.com/axelquack/grok-bot-stack/blob/master/docs/agent-rules.md).

**Why:** Axel approved unifying Grok Build, Grok Bot, and Herdr rules on 2026-12-29.

## 2026-11-24 - Changelog house style

### Changed

- Tightened the changelog header to the date-based Keep a Changelog 1.1.0 profile: Europe/Berlin dates, standard categories, and no Semantic Versioning.

**Why:** Axel approved this house style for the public, non-fork project repositories on 2026-11-24.

## 2026-11-23 — Refresh the Nginx 1.31.9 index

### Changed

- Nginx is now `nginx:1.31.9-alpine@sha256:fb4658584bd9a916ffb6f6e365f97c25cfdb2923801f551ea08356e695f14ff7`. Tag `1.31.9-alpine` still matches that release. The previous index `sha256:90b6bd2aec278b16b98221d64deb1d6d35d164567f507ab0716e6053878315aa` is the same platform images except a riscv64 manifest that only the new index lists. Context7 and SearXNG pins were unchanged.
- The image was pulled. The compose project had no containers and no local env file, so the proxy was not started.

**Why:** Axel asked to upgrade the proxy to nginx 1.31.9-alpine. The registry index for that tag had moved since the 2026-11-19 pin.

## 2026-11-19 — Bump Nginx to 1.31.9-alpine

### Security

- Nginx is now `nginx:1.31.9-alpine@sha256:90b6bd2aec278b16b98221d64deb1d6d35d164567f507ab0716e6053878315aa`. The digest is the multi-arch index from the registry. Context7 and SearXNG pins were unchanged.
- `README.md` and `docs/proxy.md` name the new pin.

**Why:** nginx 1.31.9 fixes nginx2root CVEs (CVE-2026-123007 and others). Requested by Sven (security). Nothing was redeployed.

## 2026-11-16 — Pin the gitleaks workflow actions

### Security

- `.github/workflows/gitleaks.yml` now pins `actions/checkout` to the commit for v6.1.0 and `gitleaks/gitleaks-action` to the commit for v3.0.0, with version comments. The existing `permissions` block is unchanged.

**Why:** Pin Actions so a moved tag cannot change what the gitleaks check runs.

## 2026-11-15 — Secrets hygiene

### Added

- AGENTS.md: a Secrets hygiene section. Never print secret values in diagnostics, logs, transcripts or chat. Give jobs only the keys they need, at start time. If a value is printed, stop, do not repeat it, and report the variable name and where it appeared to Sven (security). Treat the key as exposed. Rotation is Axel's decision.

**Why:** requested by Sven (security). Docs-only; Axel merges this pull request.

## 2026-11-14 — Documentation rule

### Changed

- AGENTS.md: the Documentation, commit & push section now says changes are documented in this repo's own files (not memory notes or chat), staged by explicit path, and that force-pushes need Axel.

**Why:** standing rule from Axel (2026-11-14) for every Grok Bot and Herdr agent.

## 2026-11-14 — Refresh the Nginx image pin

### Changed

- Nginx is now `nginx:1.31.8-alpine@sha256:fed7e14be83cbd2661a75cdc5b872d936cf155d46c327084d30b8df19ae88d72`. Tag `1.31.8-alpine` still matches `alpine`. The previous index digest `sha256:713fc2ebfd92e8217db451477182ee91944b123d2b1ee9fd5a8c6e91ca6c3a11` no longer matches the registry. Context7 and SearXNG pins were unchanged.

**Why:** A registry check after merging `main` showed that the `1.31.8-alpine` multi-arch index had moved.

## 2026-11-13 — Work tracking rule

### Changed

- AGENTS.md has a Work tracking section: open work goes on the owner's GitHub Project board, not into new TODO.md items.

**Why:** one board for all open work (Axel, 2026-11-13).

## 2026-11-13 — Pin container images by tag and digest

### Changed

- Context7 is `acuvity/mcp-server-context-7:2.1.0@sha256:7d63d51088f7b59046a31bd9056e01bbad51130d8aa3389e56ca52e25cf89d0b`. Tag `2.1.0` is the concrete release whose multi-arch index matches `latest`. Tag `1.0.0-2.1.0` points at the same index.
- SearXNG is `isokoliuk/mcp-searxng:2.10.1@sha256:39176ff787129814aa7fbc96250e35b01ccc1bb6586d98ad3963551ba53e405d`. Tag `2.10.1` matches `latest`. Tag `2.10` also matches. Tag `2.10.0` does not.
- Nginx is `nginx:1.31.8-alpine@sha256:713fc2ebfd92e8217db451477182ee91944b123d2b1ee9fd5a8c6e91ca6c3a11`. Tag `1.31.8-alpine` matches `alpine`.
- `README.md`, `docs/README.md`, `docs/proxy.md`, `docs/context7.md`, and `docs/searxng.md` name those pins and the bump procedure.

**Why:** A floating tag can move without a commit. Pinning the release tag and the multi-arch index digest keeps the build reproducible. Renovate, Dependabot, or a manual bump updates the tag and the digest together later.

## 2026-11-12 — Branch protection on main

### Security

- GitHub branch protection on `main`: every change goes through a pull request (0 approvals required), force-pushes and branch deletion are blocked, and the rule applies to administrators too. The gitleaks workflow runs on each pull request.

Why: public repository, strictest tier of the repo standard. Agents push a branch and open a pull request instead of pushing to `main`.

## 2026-11-12 — Move the just snippet into just/

### Changed

- `docker-stack.just` now lives at `just/docker-stack.just`. The root `justfile` imports `just/docker-stack.just`.
- `AGENTS.md`, `README.md`, and `docs/README.md` name that path.

**Why:** Type snippets belong in `just/`, so the repository root stays limited to the justfile.

## 2026-11-12 — Public repo standard

### Added

- The repo-standard file set: `AGENTS.md` skeleton, `CLAUDE.md` symlink, `ROADMAP.md`, `TODO.md`, `BUGFIXES.md`, `SECURITY.md`, `justfile`, `docker-stack.just`, `.githooks/pre-commit`, `scripts/check-secrets.sh`, `scripts/lint.sh`, `scripts/docs-index.sh`, `scripts/repo-audit.sh`, `.gitleaks.toml`, `.github/workflows/gitleaks.yml`, and `.env.example` (names only).
- `docs/README.md` and one page per service (`docs/proxy.md`, `docs/context7.md`, `docs/searxng.md`).
- Public gitignore rules so `HANDOFF.md` and `CHANGELOG.private.md` stay untracked.

### Changed

- `LICENSE` is PolyForm Noncommercial 1.0.0. Versions published before this commit remain available under Apache-2.0.
- `README.md` follows the repo-standard layout and drops the claim that only the proxy is published on the host.
- `AGENTS.md` follows the skeleton. The Herdr agent line is Liv (Gateway) · MCP nginx proxy stack.
- Reviewed `docker-compose.yml` and `nginx.conf.template`. Addresses and ports already come from the environment, so those files were left as they are. The container loopback name in the healthchecks is not a private address.

### Security

- `pre-commit` runs `scripts/check-secrets.sh --staged` after `just setup`.
- GitHub Actions runs gitleaks on push and pull_request.

**Why:** This public repository needs an explicit license, a secret check, and a file map before further edits.

## 2026-11-12 — Sanitize the public changelog

### Changed

- Rebuilt this file in the public changelog layout, newest first.
- Removed a pane ID from the Herdr agent line in `AGENTS.md` and from this file.
- Noted that change in `README.md`.

**Why:** This repository is public. A pane ID does not belong in it.

## 2026-11-12 — Record the Herdr agent

### Added

- A Role section in `AGENTS.md`.
- The Herdr agent line: Liv (Gateway) · MCP nginx proxy stack.

**Why:** Name the agent that owns this proxy stack.

## 2026-04-03 — Nginx proxy replaces the Docker MCP Gateway

### Added

- `nginx.conf.template`, with path routing for Context7 and SearXNG and streamable HTTP (buffering off, long read timeout).
- This changelog, as a record of the gateway attempts.

### Changed

- Client entry is the Nginx proxy. Paths are `/context7/mcp` and `/searxng/mcp` on the gateway port from the environment.
- README was tightened.
- Context7 image is `acuvity/mcp-server-context-7`. An earlier Context7 image failed on its entrypoint. Another failed on a read-only filesystem permission error (`su-exec`).
- SearXNG image is `isokoliuk/mcp-searxng`, which speaks HTTP. One SearXNG image failed on a read-only filesystem. Another image was not accessible because its registry listing was private.

### Removed

- `catalog.yaml` and the Docker MCP Gateway.
- Static gateway mode: it reported no tools and did not complete the SSE handshake.
- Managed gateway mode: it needed the Docker socket, which was rejected.
- Catalog gateway mode: it reported that no server was enabled.

### Security

- The proxy does not mount the Docker socket.
- The MCP containers use a read-only root, dropped capabilities, and no privilege escalation.

**Why:** The gateway could not proxy the existing HTTP servers reliably, and a Docker socket mount was out of scope. Nginx makes the routes explicit.

## 2026-04-01 — Initial stack

### Added

- `docker-compose.yml` for the Context7 and SearXNG MCP servers.
- `catalog.yaml` for the Docker MCP Gateway (removed on 2026-04-03).
- README and the Apache-2.0 `LICENSE`.

**Why:** First containerized MCP stack for a local container runtime.
