# 04 — Data Handling

```yaml
doc_id: incrypt-lab.doc.04
status: pre-release-draft
release_anchor: 2027-01-01T00:00:00Z
tutor_endpoint: /api/tutor
tutor_store: false
tutor_thinking_level: low
```

## Execution Surfaces & Data Boundaries

* **Static mirror & `/doc` files:** Public, non-interactive text/JSON/Markdown artifacts intended for human inspection, checksum verification, and LLM ingestion.
* **Client-side workbench & duels:** Deterministic checks and UI routing run locally in the browser context using synthetic or user-supplied test inputs.
* **Tutor endpoint (`/api/tutor`):** Configured with `store: false` and `thinking_level: 'low'` to scope responses to lab concepts without persisting transcripts via provider storage flags.

## Verification Separation (Checksums vs. Live SSE)

* **Checksum verification** proves byte parity of the static mirror bundle (`SHA256SUMS.txt`).
* **Tutor API availability / SSE output** is orthogonal to static checksums; billing/quota states (such as `402`) or transient upstream faults (such as `503`) do not invalidate verified mirror hashes, and a `200` handshake alone does not prove non-empty streamed text.

## Prohibited Inputs

Do **not** enter cryptocurrency seed phrases, private keys, signing keys, passwords, API credentials, or confidential production payloads into Incrypt-Lab or `/api/tutor`.