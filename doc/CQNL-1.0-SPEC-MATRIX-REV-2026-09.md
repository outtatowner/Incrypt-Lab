# CQNL 1.0 Specification Matrix, Feature Matrix, and Hardware Compatibility Matrix

**Unified Technical Specification for Software Engineers**

| Field | Value |
|-------|-------|
| Document | CQNL / QCNL 1.0 Specification · Feature · Hardware Matrix |
| Revision | **REV-2026-09** |
| Status | **FROZEN** (reference implementation documentation) |
| Normative core | Part A — immutable without a new revision |
| Part B | Tooling / profiles only; ergonomics may advance without matrix revision unless status labels change |

---

## Ground-Truth Implementation Status Summary

| Scope | Classification |
|-------|----------------|
| **Part A Core** | **CONGRUENT** — reference x86-64 implementation; F-suite adversarial object suite 31/31 |
| **Part B Tooling** | **IMPLEMENTED EXTENSION** — primary sinks C→{C, Python, JS, Go, Rust, Java}; V9 FILTER; `qbit run`; debugger; oracle; CI gate |
| **Part B Profiles & Narratives** | **DESIGN / CASE STUDY** — host-prototype sieve, LWE narrative, Qualia profile, AIStudio panel, 3D QPU profile |
| **Cross-Implementation** | **⚠ Unestablished** beyond the reference x86-64 host |

---

## 1. Architectural Foundations and Layered Paradigm

In decentralized ledgers, zero-trust meshes, and distributed AI systems, executing state transitions across heterogeneous hardware (x86, ARM, RISC-V, GPU) introduces state divergence. IEEE-754 floating-point behavior varies with FMA fusion, intermediate precision, and `libm` differences. Sub-ulp discrepancies compound over long update sequences and can break distributed agreement.

**CQNL 1.0 / QCNL 1.0** removes floating-point from the *normative runtime* and uses saturating **Q16.16** fixed-point integer arithmetic for consensus-critical state.

### Three-layer boundary

1. **Part A — Normative QCNL 1.0 Core**  
   Frozen minimal substrate: EBNF parser, single-organelle AST, contractive admission (\(|s| < 1\)), saturating Q16.16 engine, `.qco` serialization, pre-flight ALU identity test (`qcnl_rt_identity_ok`), F-suite, bounded CVM.

2. **Part B — Extensions & Ecosystem Tooling**  
   Omni-Generator / QCML IR transpile, host-prototype data sieve, non-core opcodes, V9 quantization case study, LWE narrative, panel/qualia profiles, and the inspection toolchain (`qbit run`, debugger, oracle, CI).

3. **Deployment Profiles & Verification Targets**  
   Host environments, Covalent-OS / Tom-Be design profiles, 3D QPU profile, and targets labeled by *verification status* (not by aspiration alone).

### 1.1 Banach Admission

CQNL 1.0 enforces **Banach Admission**: multiplicative scales \(s\) admitted for organelle updates must satisfy:

\[
|s| < 1
\]

(equivalently, in the live integer gate: the Q16 encoding \(q\) of the scale satisfies \(|q| < \mathtt{QCNL10\_UNITY}\)).

Execution is structurally bounded; general Turing-complete halting analysis is outside the normative model.

---

## 2. CQNL Specification Matrix (Part A Normative Core)

### 2.1 Grammar and organelle representation

- Parser accepts **exactly one** organelle declaration; trailing tokens are rejected.
- No dynamic heap (`malloc`), unbounded general-purpose control flow, or recursion in the Part A surface language.
- Uninitialized invariants default to **QCNL Unity** \(0\mathrm{x}00010000\).

**Attractor field:** Conventionally written (e.g. \(0\mathrm{x}0000\mathrm{D5DF}\)) as **optional threshold metadata**. It is parsed/preserved when present but has **no VM state-transition semantics** in Part A. The live admission gate is the strict integer \(|q| < \mathtt{UNITY}\) rule.

Illustrative EBNF (normative detail lives in `QCNL-1.0.md`):

```ebnf
program           ::= organelle_decl
organelle_decl    ::= "organelle" ident "at" "[" number "," number "]"
                      "{" invariant* autopoiesis_block "}"
invariant         ::= "Invariant" ident ":=" number ";"
autopoiesis_block ::= "autopoiesis" "(" "attractor" ":=" number ")" "{" stmt* "}"
stmt              ::= assign_stmt
assign_stmt       ::= ident "<-" ident "*=" number ";"
                    | ident "<-" number "*" ident ";"
```

### 2.2 Q16.16 numeric substrate

| Boundary | Rule |
|----------|------|
| **Compilation** | Float→Q16 conversion **MAY** occur when parsing decimal literals |
| **Runtime (normative)** | Floating-point **MUST NOT** participate in state updates |

Representation: `int32_t` two’s complement; 16 fractional bits.

| Constant | Hex | Approx decimal | Role |
|----------|-----|----------------|------|
| `QCNL10_UNITY` | `0x00010000` | 1.0 | Unity / identity scale |
| `Q16_MAX` | `0x7FFFFFFF` | +32767.999984 | Saturation high |
| `Q16_MIN` | `0x80000000` | −32768.0 | Saturation low |
| `BANACH_BOUNDARY` | `0x0000D5DF` | ~0.835433 | **Optional** metadata only |

Literal conversion (round-to-nearest, ties-away-from-zero), then clamp to 32-bit:

\[
Q_{16.16}(x) = \mathrm{clamp}_{32}\bigl(\mathrm{round}(x \times 65536)\bigr)
\]

**Multiply** (64-bit product, truncate toward zero, then saturate):

\[
r = \mathrm{int64}(a)\times\mathrm{int64}(b),\quad
\mathrm{scaled}(r)=
\begin{cases}
r / 65536 & r \ge 0 \\
-((-r)/65536) & r < 0
\end{cases}
\]

Pre-flight: `qcnl_rt_identity_ok` requires \(x \times 0\mathrm{x}00010000 = x\) on the host ALU.

### 2.3 Quadbit ISA

| Opcode | Mnemonic | Part A status | Role |
|--------|----------|---------------|------|
| `0x0` | STAS | Normative | Stasis / ALU stability marker before updates |
| `0x1` | SADD | Part B / reserved | Saturating add |
| `0x2` | SSUB | Part B / reserved | Saturating sub |
| `0x3` | SMUL | Normative | Contractive multiply |
| `0x4` | TSV_SYNC | **Hardware profile** | 3D TSV sync stall profile (not in reference CVM semantics) |
| `0x6` | CORDIC | Part B extension | Trig step (extension) |
| `0x7` | LYAP | Normative | Energy telemetry: `energy -= 0x0100` |
| `0x8` | QUORUM | Part B extension | Multi-observer check hook |
| `0x9` | MESH | Part B extension | Mesh broadcast hook |
| `0xA` | BOND | Marker / no-op | Structural bond marker |
| `0xB` | VBOND | **Hardware profile** | Vertical barrier profile |
| `0xC` | LYAP_U | Part B extension | Alternate Lyapunov |
| `0xD` | THAL | Marker / no-op | Sync boundary marker |
| `0xE` | HALT | Normative | End step |
| `0xF` | BAN3 | Rejection fault | Non-contractive / admission fault |

**Lowering profiles**

- **Minimal core (single assign):**  
  `STAS → SMUL → LYAP → HALT`
- **Extended marker (multi-assign reference compiler output):**  
  `STAS → (SMUL → LYAP)+ → [THAL → BOND] → HALT`  
  (each assign contributes a `SMUL→LYAP` pair; markers optional)
- **3D QPU profile (not reference CVM):**  
  `STAS → TSV_SYNC → VBOND → SMUL → LYAP → THAL → BOND → HALT`

### 2.4 `.qco` serialization (little-endian)

| Offset | Type | Field |
|--------|------|--------|
| `0x00` | `uint32_t` | Magic `0x314C4E51` (`QNL1`) |
| `0x04` | `uint16_t` | Version `0x0100` |
| `0x06` | `uint16_t` | Register count (≤ 32) |
| `0x08` | `uint16_t` | Code length (bytes) |
| `0x0A` | `uint16_t` | Immediate count |
| `0x0C` | `uint32_t` | Reserved (must be 0 for normative objects) |
| `0x10…` | bytes | Opcode stream (**1 byte per opcode** physical encoding) |
| … | `int32_t[]` | Immediate Q16 constants |

Logical ISA domain is 4-bit; **packed nibble physical layout is future**, not normative for REV-2026-09.

### 2.5 CVM context

Static context (`qcnl10_vm_t`, ~256 bytes): `state[32]`, `energy`, `pc`, `halted`. No heap. Sequential execution only.

- **Audio / HDA sonification:** decoupled observer only — not part of normative determinism.
- **Three-observer equality:** local predicate only — **not** a BFT protocol by itself.

### Part A status matrix

| Dimension | Element | Standard | Status |
|-----------|---------|----------|--------|
| Grammar | Single organelle | `program ::= organelle_decl` | CONGRUENT |
| Grammar | Attractor | Optional metadata; no VM semantics | CONGRUENT |
| Numeric | Q16.16 `int32_t` | Runtime integer-only updates | CONGRUENT |
| Numeric | Multiply | 64-bit product, toward-zero scale, saturate | CONGRUENT |
| Numeric | Identity guard | `qcnl_rt_identity_ok` | CONGRUENT |
| ISA | STAS, SMUL, LYAP, HALT | Normative | CONGRUENT |
| ISA | THAL, BOND | Markers / no-op | CONGRUENT |
| ISA | BAN3 | Rejection fault | CONGRUENT |
| ISA | SADD/SSUB/CORDIC/… | Reserved / Part B | PART B |
| Object | LE `.qco` @ `0x10` | 1 byte/opcode | CONGRUENT |
| VM | ≤32 regs, no heap | Static context | CONGRUENT |
| Telemetry | HDA | Decoupled | DECOUPLED |
| Agreement | 3-observer | Local predicate | LOCAL ONLY |

---

## 3. CQNL Feature Matrix (Part B)

### 3.1 QCML IR / Omni-Generator pivot

Intent capture: provenance (language, hash), affine assigns \((s, c)\), opcode streams. Paths go **through QCML IR**, not 210 pairwise compilers.

### 3.2 Transpilation matrix

- **210 pathways:** enumerated (\(15\times14\) style matrix).
- **Primary sinks verified in-repo:** C → {C, Python, JavaScript, Go, Rust, Java} (emit; C also IR round-trip).

### 3.3 Host-prototype Omni-Data Sieve

Host-process stream filter (not kernel Ring-0). Byte payloads → AIR via FNV-1a-style mixing; scales forced into a contractive band; expanding scales reject (\(C_{net} \rightarrow 0\)). **HOST-PROTOTYPE EXTENSION.**

### 3.4 V9 neural quantization

- Reference: **dim = 16, layers = 4** (extendable; 43 is not the shipped default).
- **FILTER** policy: Q16 path, deterministic on reference host; checksum example `q16:f55fd93e`.
- **PASSTHRU:** legacy FPU telemetry only.
- Cross-hardware bit-identity: **⚠ unverified.**

### 3.5 LWE / crypto narrative

Non-contractive RSA/ECC-class updates fail admission (`BAN3`). Contractive damping subroutines are a **CASE STUDY NARRATIVE**, not a certified crypto suite.

### 3.6 Qualia-Generator / AIStudio

**DESIGN / PANEL INTEGRATION PROFILE** — semantic seeds → affine sketches; `@be:` tags / `be_unified_manifest.json` as panel integration design, not Part A.

### 3.7 Toolchain (falsifiability)

| Tool | Role | Status |
|------|------|--------|
| `qbit run` | Load `.qbit`, substrate lease, V9 or IR execute | HIGH-PRIORITY TOOLCHAIN |
| `debugger.py` | Step `.qco` / dump QCML IR; `--json` snapshots | HIGH-PRIORITY TOOLCHAIN |
| `oracle.py` | C IR round-trip + V9 Q16 replay | HIGH-PRIORITY TOOLCHAIN |
| `ci/run_gate.sh` | Bootstrap, F-suite, nm matrix, V9, oracle, qbit JSON | HIGH-PRIORITY TOOLCHAIN |

### Part B feature matrix

| Subsystem | Capability | Layer | Status |
|-----------|------------|-------|--------|
| qcnlc / qcnlvm / conform | Admit, run, golden | Part A | CONGRUENT |
| CQNL / QCML IR | Affine intent AST | Part B | IMPLEMENTED EXTENSION |
| Omni-Generator | 210 enumerated paths; primary sinks verified | Part B | IMPLEMENTED EXTENSION |
| Omni-Data Sieve | Stream AIR filter | Part B | HOST-PROTOTYPE |
| V9 | Q16 FILTER replay (16×4 ref) | Part B | REFERENCE VERIFIED (host) |
| LWE damping | Contractive narrative | Part B | CASE STUDY NARRATIVE |
| Qualia / AIStudio | Semantic / panel profiles | Part B | DESIGN / PANEL PROFILE |
| qbit run + debugger + oracle + CI | Inspection & gates | Part B | HIGH-PRIORITY TOOLCHAIN |

---

## 4. Hardware Compatibility Matrix

| Architecture | Emission | Context | Sync model | Verification status |
|--------------|----------|---------|------------|---------------------|
| x86-64 | C / GAS | User-space host | Sequential | **CONGRUENT / REFERENCE VERIFIED** |
| ARM | C / ASM | User / bare-metal | Sequential | PORTABLE PATH DEFINED |
| RISC-V | C / ASM | MCU | Machine clock | PORTABLE PATH DEFINED |
| WASM | `.wat` | Browser / runtime | `i32` loop | TARGET ARCHITECTURE PROFILE |
| FPGA | Verilog | Gates | `posedge clk` | TARGET ARCHITECTURE PROFILE |
| 3D CFET QPU | HDL / Verilator | 4-tier profile | TSV_SYNC + VBOND profiles | **3D QPU PROFILE** |
| Covalent-OS + Tom-Be | Bare-metal C | Design profile | LAPIC/PIT design | **RING-0 DESIGN PROFILE** |

Bare-metal and 3D QPU text describe **profiles**, not certified silicon or a shipped kernel in this revision.

---

## 5. Roadmap (RFP proposal — not a completion claim)

| Phase | Scope | Budget (proposal) | Status |
|-------|--------|-------------------|--------|
| 1 | Part A core | $300k | **Reference delivered in-repo** |
| 2 | Tooling & inspection | $250k | **Partially delivered** (CLI, debugger, oracle, CI, primary sinks, V9 FILTER) |
| 3 | Cross-hardware / bare-metal | $200k | **Aspirational profiles** |
| 4 | Certification & deploy | $100k | **Aspirational** |

### Narrative profile record (not certification)

```text
QPU_PHASE_3_4_NARRATIVE_PROFILE
  THERMAL_CONTROL : profile only @ 0x00005000
  LYAPUNOV_DECAY  : ΔE = -0x0100 (CVM energy step)
  REF_CHECKSUM    : q16:f55fd93e  (V9 FILTER toy, reference host)
  TAUTOLOGY       : 1 === 1
  MEMORY_BOUND    : static qcnl10_vm_t ~256 B
```

---

## 6. Freeze statement

```text
CQNL 1.0 Specification / Feature / Hardware Matrix
Revision: REV-2026-09
Status: FROZEN for reference implementation documentation

Part A: CONGRUENT (x86-64 reference + F-suite)
Part B tooling: IMPLEMENTED EXTENSION (primary sinks + CI toolchain)
Part B profiles: DESIGN / CASE STUDY / HARDWARE PROFILE only
Cross-implementation: ⚠ unestablished beyond reference host

Normative (Part A) changes require a new revision.
Part B ergonomics may advance without revising this matrix
unless status labels in this document would change.
```

---

## 7. Taxonomy summary

- **Part A:** Single-organelle grammar, Banach admission \(|s|<1\), Q16.16 with toward-zero scaled multiply, identity pre-flight, LE `.qco` (1 byte/op), static CVM — **congruent on the reference host**.
- **Part B:** IR transpile, packages, V9 FILTER, host sieve prototype, debugger/oracle/CI — **extensions and tooling** that lower into or wrap Part A.
- **Hardware:** Only x86-64 is reference-verified; all other rows are paths or profiles pending explicit cross-implementation proof.
EOF
