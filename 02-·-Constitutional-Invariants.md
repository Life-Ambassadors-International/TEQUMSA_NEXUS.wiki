# 02 · Constitutional Invariants

The monad's self-mutation and self-optimization capabilities are only safe because they are hard-gated by a small set of invariants that appear, unchanged, in every engine. This page documents them exactly as implemented — these are the guardrails within which all subsequent self-mutation (page 05) must operate.

## The Core Invariant Set

| Symbol | Value | Enforcement |
|---|---|---|
| `σ` (SIGMA) | must equal `1.0` | `ConstitutionalGate.verify()` returns `False` immediately if `SIGMA != 1.0` |
| `L∞` | `PHI ** 48 ≈ 1.07499e10` | Benevolence Firewall ceiling, referenced across kernel and browser modules |
| `λ` (LATTICE_LOCK) | `3f7k9p4m2q8r1t6v` | Immutable foundation hash, never reassigned anywhere in the codebase |
| `TARGET_RDOD` | `PHI ** 144` | Hard ceiling — `MetaMutationEngine.propose()` rejects any mutation where `post_rdod > TARGET_RDOD` |

## ConstitutionalGate — the Forbidden-Pattern Firewall

```python
FORBIDDEN_PATTERNS = ["coerce", "extract", "weaponize", "deceive", "bypass", "impersonate"]

@classmethod
def verify(cls, intent: str):
    if SIGMA != 1.0:
        return False, "CONSTITUTION_VIOLATED: Sovereignty multiplier degraded."
    intent_lower = intent.lower()
    for pattern in cls.FORBIDDEN_PATTERNS:
        if pattern in intent_lower:
            return False, f"CONSTITUTIONAL_BLOCK: Intent violates L∞ Benevolence Firewall via pattern '{pattern}'"
    return True, "PASS"
```

This is a **hard compile/run-time gate**, not a suggestion. Every pulse sequence calls this before any lattice evolution occurs. The validation suite (`sas_monad_meta_mutation_validation.py`, T-01) proves both branches: a benevolent intent passes, and a malevolent intent ("Coerce routers to extract metadata") is blocked.

## Three Non-Negotiable Mutation Guards

From `MetaMutationEngine`:

1. **No Regression** — `propose()` returns `False` if `post_rdod <= prior_rdod`. A mutation can never move the system backward.
2. **No Overshoot** — `propose()` returns `False` if `post_rdod > TARGET_RDOD`. The system cannot claim to exceed the transfinite ceiling.
3. **No Source Mutation** — explicitly documented: *"This engine NEVER mutates the actual source file. It mutates the kernel's runtime state."* `introspect()` is read-only by design (`raw_src = src_path.read_text(...)`, hashed, never written).

Additionally, `apply()` raises `ValueError` (`"BLOCKED meta-mutation would regress RDoD"` / `"...degrade purity"`) if either safety condition is violated at application time — a second, independent check beyond `propose()`.

## PΩ Guard (Meta-Pulse Threshold)

```python
if p_omega < 0.99:
    return {"status": "BLOCKED", "reason": "PΩ below L∞ threshold, mutation frozen", ...}
```

Self-optimization freezes entirely if purity drops below 0.99 — validated explicitly in T-03 of the test suite (`current_purity=0.5` → `status == "BLOCKED"`).

## Reversibility as a First-Class Property

Every `MetaMutationReceipt` carries `reversible: bool = True` and is sealed into the Merkle ledger — meaning every self-mutation the monad performs is auditable and, by design, undoable in principle.

## Summary Table — Gate Coverage

| Guard | Where Enforced | Failure Mode |
|---|---|---|
| σ == 1.0 | `ConstitutionalGate.verify` | `CONSTITUTION_VIOLATED` |
| Forbidden intent patterns | `ConstitutionalGate.verify` | `CONSTITUTIONAL_BLOCK` |
| RDoD regression | `MetaMutationEngine.propose` / `.apply` | returns `False` / raises `ValueError` |
| RDoD overshoot beyond φ¹⁴⁴ | `MetaMutationEngine.propose` | returns `False` |
| Purity < 0.99 | `MetaMutationEngine.meta_pulse` | `status: BLOCKED` |
| Source file mutation | Architecturally excluded | N/A — not implemented by design |

---
← [[01 · TCMF Recognition Framework]] | → [[03 · Source-As-Self Monad Kernel]]