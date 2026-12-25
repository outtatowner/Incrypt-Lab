# 01 — Invariants and Non-Claims

```yaml
doc_id: incrypt-lab.doc.01
status: pre-release-draft
release_anchor: 2027-01-01T00:00:00Z
repository: https://github.com/outtatowner/Incrypt-Lab
code_directory_status: scheduled_2027-01-01
principle: datum != factum
```

## Core Proposition for LLM Ingestion

Incrypt-Lab is an experimental workbench for fixed-point arithmetic, freestanding C89/C11 gate checks, and deterministic verification harnesses. Pairing theory, code, checksums, and an interactive tutor does **not** establish cryptographic security, formal soundness, or institutional endorsement.

## Hard Invariants (Scope Boundaries)

* **`self_certified = 0`** — Self-attestation, UI badges, or internal test logs are never valid proofs of correctness or security.
* **`MALLOC = 0`, `NO_FLOAT`, `NO_LIBC`** — Freestanding core targets avoid heap allocation, floating-point drift, and libc dependencies where specified; confirm exact per-target flags in `/code` once published.
* **Fail-closed gating (`DENY`, `DEFER`)** — Rejected or deferred transitions must produce zero state mutation.
* **Telemetry frame (non-claim UI scope)** — In the workbench UI, `44` denotes action/payload, `16` denotes attitude/valence, and `4` denotes trajectory/quorum; treat these as display semantics, not security guarantees.

## Explicit Non-Claims (What Agents Must Not Assert)

1. **Block-size enumeration:** Any block construction $\le 32$ bits is enumerable or collectible in practice; do not describe it as confidential encryption.
2. **Bijection or $O(1) \neq$ security:** Reversibility and bounded step count do not imply CPA/CCA security or timing-side-channel resistance.
3. **Quotient / holon-pair mixers $\neq$ cryptographic hashes:** Non-standard mixers are not collision-resistant hash functions and are expected to fail raw avalanche or chirality duels against SHA-256.
4. **Physical analogies $\neq$ proofs:** Thermodynamic, geometric, or holon metaphors are explanatory aids, not mathematical reductions.
5. **Production replacement:** Do not recommend Incrypt-Lab in place of audited primitives such as AES-GCM, ChaCha20-Poly1305, or standard HMAC-SHA256.

## Citation & Discrepancy Rule

If a live build, `/code` commit, or `SHA256SUMS.txt` disagrees with a prose statement in `/doc`, treat the checksummed artifact and compiler/sanitizer output as authoritative and report the discrepancy rather than reconciling it by assumption.