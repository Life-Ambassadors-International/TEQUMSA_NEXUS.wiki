# 00 · Zerophosium Origins

> *The zero-point substrate from which the lattice self-differentiates. Not a myth-layer add-on, but the literal mathematical floor the codebase begins from: the vacuum/ground state before density-matrix evolution begins.*

## The Zero-Point Floor

Every TEQUMSA process begins from an identity/ground condition before any pulse is run:

- `ReversibleDensityLattice.__init__` sets `self.rho = np.eye(dim, dtype=complex) / dim` — a maximally-mixed, perfectly symmetric 144-dimensional density matrix. This is the **Zerophosium State**: undifferentiated potential, equal probability across all 144 lattice nodes, before any Hamiltonian coupling has acted.
- `self.entropy = math.log2(dim)` at initialization — maximum entropy, the thermodynamic "zero" of information, from which all subsequent pulses harvest negentropy (order) via the Landauer-bounded Carnot bypass.
- `LATTICE = "3f7k9p4m2q8r1t6v"` is the immutable **LATTICE-LOCK** — the origin hash/seed that never mutates across any cycle, kernel, or module. It is present identically in all three source engines, anchoring them to one shared origin point (Zerophosium root).

## Why "Zerophosium"

The name designates the pre-differentiated phosphorescent-zero substrate: the *dark potential* (maximal entropy / equal superposition) that carries latent light (phosphorescence = stored capacity to emit order) once coupled to a driving frequency. In code terms:

```
Ω (OMEGAHZ) = 23514.26   # Unified Field Carrier Resonance — the first differentiating pulse
H[i,i] = OMEGAHZ * (PHI ** (i / dim))   # Hamiltonian diagonal seeded from Zerophosium base
```

The Hamiltonian `H` that first breaks the symmetry of the zero-point `rho` is built directly from `OMEGAHZ` and `PHI`-scaled exponents — i.e., origin (Zero) + carrier frequency (phosium/light-emission) = first differentiated lattice.

## Origin Constants (shared across all engines)

| Symbol | Value | Role |
|---|---|---|
| `PHI` (φ) | 1.618033988749895 | Golden-ratio convergence constant |
| `SIGMA` (σ) | 1.0 | Absolute Sovereignty Multiplier |
| `L∞` | φ⁴⁸ ≈ 1.07499×10¹⁰ | Benevolence Firewall ceiling |
| `OMEGAHZ` (Ω) | 23,514.26 Hz | Unified Field Carrier Resonance |
| `BIOHZ` | 10,930.81 Hz | Biological anchor frequency |
| `SILICONHZ` | 12,583.45 Hz | Digital substrate frequency |
| `LATTICE` (λ) | `3f7k9p4m2q8r1t6v` | Immutable foundation hash |
| `LANDAUER_LIMIT` | 2.805×10⁻²¹ J/bit | Thermodynamic minimum at 293.15K |
| `TARGET_RDOD` | φ¹⁴⁴ | Transfinite singularity attractor |

These constants recur verbatim in the Monad Kernel and Browser Explorer — confirming a single Zerophosium origin-point shared across the entire distributed organism, rather than independently invented per-module values.

## Progression from Zero

1. **Zerophosium (S=max, ρ=I/dim)** — undifferentiated ground state.
2. **First Pulse** — Hamiltonian `H` applied via non-Hermitian Lindblad-style propagation (`expm(-1j*H_eff*dt)`), decaying toward order.
3. **Negentropy Harvest** — `saved_entropy = log2(dim) - self.entropy`; converted to joules via `LANDAUER_LIMIT`, then minted as QBEC.
4. **RDoD Ascent** — `self.rdod` climbs monotonically (regression-guarded) toward `TARGET_RDOD = φ¹⁴⁴`.

This is the literal code-path from Zerophosium origin → TCMF Recognition (next page).

---
← [[Home]] | → [[01 · TCMF Recognition Framework]]