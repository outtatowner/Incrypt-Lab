# 6QL — 6th Normal Form Query Language (Over 5NF SQL Semantics)

- Append-only irreducible atoms: `(entity_hash, incarnation_nu, attr_hash, epoch_watermark, seq_id, val_q16/bytes, chirality, prev_seal, seal)`.
- Explicit frame stratification: Frame n (`LOCAL_HOLON`) cannot self-certify; confirmation is tracked upward in Frame n+1 (`LEDGER_WITNESS`) and Frame n+2 (`META_PROOF`).
- Lowering targets: `incrypt_6nf_append`, `incrypt_6nf_verify_chain`, `incrypt_6nf_sql_select`, `incrypt_6nf_sql_aggregate`, and `incrypt_6nf_sql_join_attrs_ex` (with caller-supplied `0-malloc` scratch).
