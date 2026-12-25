# CQNL native mathematics policy

## Rank (non-negotiable)

| Rank | Domain | Role |
|------|--------|------|
| **1 Native / normative** | signed **Q16.16** | Sole truth for CQNL algebra, CORDIC, matmul, holon state |
| **2 Approximate** | IEEE-754 FPU, libm, FP BLAS | **Banished from superiority** — never an oracle of correctness |
| **3 Boundary only** | ratio / optional f32 transpose | One-way admission → Q16 tag `TRANSPOSED` |

## Deterministic scaling

- `1.0 ≡ 0x00010000`
- `mul`: `(a*b) >> 16`
- Full Q16 int32 range for pure math
- **BAN3 (`|x|≤0x7000`)** only via explicit `cqnl_q16_sanctuary()` on holon paths — not on every op

## API

- `cqnl_q16_add/sub/mul/div/mac` — native
- `cqnl_q16_from_ratio` — approximate lineage → Q16
- `cqnl_q16_transpose_f32` — boundary-only; `#define CQNL_NO_FPU` rejects
- `cqnl_q16_sanctuary` — holon clamp

## Comparison note

T4/GPU FP peaks measure approximate hardware capability. CQNL reports **Q16 GOPS** and bit-exact replay. FP is not “more correct.”
