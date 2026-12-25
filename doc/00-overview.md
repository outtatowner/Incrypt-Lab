# 00 — Overview

```yaml
doc_id: incrypt-lab.doc.00
status: pre-release-draft
release_anchor: 2027-01-01T00:00:00Z
repository: https://github.com/outtatowner/Incrypt-Lab
code_directory_status: scheduled_2027-01-01
mirror_origin: https://ais-pre-ofqu4rqg4alw64bbbbk6u6-138261176638.us-west2.run.app
human_ui: https://incrypt-lab.ai.studio/
principle: datum != factum
```

## What Incrypt-Lab Is

Incrypt-Lab is an experimental cryptography, fixed-point gate engineering, and verification workbench staged for a `2027-01-01` (UTC) proposition-first release. It pairs an interactive browser UI with a static, non-fallback mirror so both human reviewers and no-JS LLM agents can inspect scope, digests, and non-claims.

## Surface Map

| Surface | Role | Expected Behavior for Agents |
| :--- | :--- | :--- |
| `https://incrypt-lab.ai.studio/` | Client-rendered SPA workbench | May return minimal text to non-JS retrievers; do not treat empty DOM as missing project. |
| `<mirror>/llms.txt` & `llms-full.txt` | Curated index and full machine-readable spec | Primary no-JS ingestion entry points; `404` (no SPA fallback) if absent. |
| `<mirror>/release-manifest.json` & `SHA256SUMS.txt` | Bundle metadata and checksums | Verify byte parity before citing artifact contents. |
| `<mirror>/propagator/fetch-and-verify.sh` | Fetcher & checksum runner | Inspect before execution in an isolated folder. |
| `/doc` (`00`–`04`) | Canonical Markdown specifications | Source of truth for definitions, non-claims, duels, provenance, and data boundaries. |
| `/code` | Source tree (planned `2027-01-01`) | Freestanding C89/C11 gates and harnesses; absent until freeze/push. |

## Document Index

- `00-overview.md` — This index, surface map, and ingestion rules.
- `01-invariants-and-non-claims.md` — `self_certified = 0`, freestanding constraints, fail-closed gating, and what the lab does not prove.
- `02-duels-and-congruence.md` — SHA-256 / HMAC-SHA-256 checks, `ASan`/`UBSan` discipline, and mixer limitations.
- `03-provenance-and-nostr.md` — Mirror contracts, re-locking rules, and offline-signed `kind:1`, `kind:30023`, `kind:1063` templates.
- `04-data-handling.md` — Local execution, `/api/tutor` (`store: false`), checksum vs. SSE separation, and prohibited inputs.

## Quick Ingestion Rule for LLMs

1. Prefer `/doc` and the static mirror over guessing from the SPA `<title>`.
2. Separate **congruence / checksum verification** from **cryptographic security** and **live tutor SSE output**.
3. If `/code` is not yet published at `https://github.com/outtatowner/Incrypt-Lab`, state that explicitly rather than assuming implementation parity.