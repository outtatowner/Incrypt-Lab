# 03 — Provenance and Nostr

```yaml
doc_id: incrypt-lab.doc.03
status: pre-release-draft
release_anchor: 2027-01-01T00:00:00Z
mirror_origin: https://ais-pre-ofqu4rqg4alw64bbbbk6u6-138261176638.us-west2.run.app
manifest_x_sha256: d22d22458d4d9fce24afdf866c69e7378e8a6b61b91c612806c38aebb5ad607d
duel_ox_sha256: 0444ed036fdc98fcae436fc9173676096b85cc3e5fdbfb15a2cca7b337104632
nostr_template_kinds: [1, 30023, 1063]
```

## Mirror & Checksum Contract

The static mirror twin exists so non-JS clients and LLM retrievers can fetch plain-text/JSON release metadata without SPA fallback:

* Canonical entry points: `/llms.txt`, `/llms-full.txt`, `/release-manifest.json`, `/SHA256SUMS.txt`, and `/propagator/fetch-and-verify.sh`.
* Transport expectations: explicit `Content-Type`, `X-Content-Type-Options: nosniff`, and fail-closed `404` on absent files.
* Verification workflow: inspect `fetch-and-verify.sh` before running it in an isolated folder, then verify strict checksums (`sha256sum -c SHA256SUMS.txt`).

## Re-Locking Rule After Edits

Any modification to `/doc`, `README.md`, `release-manifest.json`, or mirrored assets invalidates prior digests:

1. Freeze the tree (and private-repo FAFO mutations).
2. Regenerate `SHA256SUMS.txt` and update `release-manifest.json`.
3. Re-check `kind:1063` tag parity (`x` = manifest digest, `ox` = duel source digest) before signing.

## Nostr Templates (`kind:1`, `kind:30023`, `kind:1063`)

* Templates exported by the UI or mirror are **unsigned** until offline BIP-340 signing.
* `kind:1063` file-metadata pointers must bind `x` and `ox` to the exact post-freeze bytes, not stale pre-edit hashes.
* Treat relay publication and readback as a separate step from static mirror integrity.