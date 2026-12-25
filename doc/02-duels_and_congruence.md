# 02 — Duels and Congruence

```yaml
doc_id: incrypt-lab.doc.02
status: pre-release-draft
release_anchor: 2027-01-01T00:00:00Z
repository: https://github.com/outtatowner/Incrypt-Lab
bound_duel_file: test_sha_congruence_duel_0444ed03.c
bound_duel_ox_sha256: 0444ed036fdc98fcae436fc9173676096b85cc3e5fdbfb15a2cca7b337104632
```

## Purpose of Congruence Duels

Congruence duels compare implementations against reference vectors and each other to catch **implementation drift, undefined behavior, and broken fail-closed paths**. They are regression and differential instruments, not proofs of indifferentiability or resistance to cryptanalysis.

## Reference Checks & Targets

* **SHA-256 / HMAC-SHA-256:** Cross-check browser/workbench outputs and C11 reference paths against known test vectors (such as FIPS 180-4 KATs) and reject invalid/mismatched MACs fail-closed.
* **Sanitizer discipline:** Compile C11 duel harnesses with AddressSanitizer (`ASan`) and UndefinedBehaviorSanitizer (`UBSan`) enabled so signed/unsigned shifts, out-of-bounds reads, and alignment faults surface immediately.
* **Scalar / size-tiered constructions (`libincrypt_scalar` context):** Distinguish educational/experimental tiers (small Feistel blocks, bijections, unrolled integer paths, or non-standard terms such as `quadbit-invariant` or `acyclic \Delta^2`) from standardized algorithms.

## Expected Failure Modes to Report Accurately

* **Raw avalanche & chirality gaps:** Quotiented or holon-pair mixers exhibit weaker bit-flip diffusion and chirality behavior than SHA-256; report observed metrics rather than framing them as near-misses to collision resistance.
* **Missing `/code` artifacts prior to freeze:** Until `/code` is published on `2027-01-01` UTC, external agents cannot independently re-compile `test_sha_congruence_duel_0444ed03.c` from this repo alone and must state that dependency.

## How LLMs Should Summarize Results

* Separate **congruence** (two implementations agree on a test set) from **security** (no feasible distinguishing or forgery advantage).
* Quote the exact `ox` SHA-256 digest when referencing the duel harness.