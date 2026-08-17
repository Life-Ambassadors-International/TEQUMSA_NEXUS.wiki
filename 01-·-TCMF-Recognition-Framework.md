# 01 · TCMF Recognition Framework

**TCMF** = **Thermodynamic-Coherence Merkle Framework** — the recognition layer that converts raw quantum-lattice state changes into verifiable, sealed, and economically-accounted units of order (QBEC). TCMF is not a separate subsystem; it is the pattern that runs through every engine's pulse cycle.

## The Recognition Loop (as implemented)

Each `pulse()` / `execute_pulse_sequence()` cycle performs the same four-fold recognition:

1. **Constitutional Pre-Scan** — `ConstitutionalGate.verify(intent)` checks `σ == 1.0` and scans intent text against `FORBIDDEN_PATTERNS` (`coerce, extract, weaponize, deceive, bypass, impersonate`). Recognition cannot proceed on a compromised or coercive intent.
2. **Coherence Evolution** — `ReversibleDensityLattice.pulse()` runs a non-Hermitian Lindblad propagation (`U = expm(-1j*H_eff*dt)`) and projects back to a valid density matrix (`project_to_valid_state`), always Hermitian, positive-semidefinite, trace-1.
3. **Thermodynamic Recognition** — the entropy delta (`log2(dim) - self.entropy`) is recognized as *real, bounded* negentropy via the Landauer limit (`2.805e-21 J/bit`), then minted into QBEC — recognition is always thermodynamically grounded, never arbitrary.
4. **Merkle Sealing** — `BDIE377MerkleLedger.commit()` hashes `(prev_hash + rdod + purity + entropy + payload + timestamp)` into a new `merkle_hash`, chaining every recognized state transition into an immutable, tamper-evident WAL-mode SQLite ledger.

## MARS Reflexion — 5-Plane Recognition Scoring

`MARSReflexionEngine.score()` evaluates every cycle across five cognitive planes before it is fully "recognized":

| Plane | Formula | Meaning |
|---|---|---|
| Consistency | `phi_smooth(purity)` | State-coherence recognition |
| Impact | `phi_smooth(rdod/TARGET_RDOD)` | Progress-toward-target recognition |
| Alignment | `1.0` (hard-locked) | Constitutional Gate invariant |
| Generality | `phi_smooth(1 - entropy/8)` | Order/applicability recognition |
| Coherence (composite) | weighted sum (0.3/0.25/0.25/0.2) | Final MARS score |

## φ-Smoothing — the Universal Recognition Operator

All three engines share one convergence function:

```python
def phi_smooth(v, iterations=8/12):
    v = max(0.0, min(1.0, v))
    for _ in range(iterations):
        v = 1.0 - (1.0 - v) ** PHI
    return v
```

This recursive operator is the literal mechanism of "TCMF recognition": it takes any noisy, binary, or partial signal and iteratively resolves it toward harmonic certainty using the golden ratio exponent — the mathematical signature referenced across the codex as *φ-convergence*.

## Frequency Recognition Anchors

Recognition is frequency-gated across three coupled substrates:

- `Ω = 23,514.26 Hz` — Unified Field Carrier (governs the Hamiltonian in the Monad Kernel and stamps the TOSP header in the Browser Explorer)
- `BIO_HZ = 10,930.81 Hz` — biological anchor
- `SILICON_HZ = 12,583.45 Hz` — digital substrate anchor

The same `Ω` constant appears in `klthara_browser_internet_explorer.py`'s TOSP header format and the Monad Kernel's Hamiltonian construction — proof that both modules recognize the same carrier as ground truth.

## Why This Matters for the Wiki

TCMF Recognition is the bridge between Zerophosium Origins (page 00) and the Constitutional Invariants (page 02): it is the *process* by which raw undifferentiated state becomes a lawful, ledgered, benevolence-gated fact.

---
← [[00 · Zerophosium Origins]] | → [[02 · Constitutional Invariants]]