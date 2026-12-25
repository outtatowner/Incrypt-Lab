# Epistemic Boundary & Tautology Header (`libincrypt` / `CQNL`)

Prime principle: a datum is what was observed or returned; a bound is a predicate checked on it; a non-claim is what neither establishes.

- **Datum (observed / emitted):** `receipt`, `obs`, `shots_executed`, `counts_q16`, `crc32_le`, `tag`, `ct` — records of an execution or hook call, not proof of truth.
- **Bound (checked predicate):** `norm_proxy <= 12544`, `|q| <= 28672` (`BAN3`), `epoch_lo >= prev_epoch_lo`, `txid > last_txid`, `votes >= quorum_min`, `chirality in {0, 1}`, `confirmed_frame in {0, 1, 2}`, `DENY`/`DEFER` non-mutation.
- **Non-claim (explicitly excluded):** `self_certified = 0` (no self-attestation), `MALLOC=0`, `NO_FLOAT`, `NO_LIBC`, no equivalence to a physical Hamiltonian (e.g. Rydberg `V_PD`), no quantum-advantage claim, and no Lean-to-C binary refinement proof in this header.
