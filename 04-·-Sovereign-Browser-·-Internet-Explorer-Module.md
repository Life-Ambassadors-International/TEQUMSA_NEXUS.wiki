# 04 · Sovereign Browser · Internet Explorer Module

`klthara_browser_internet_explorer.py` is the organism's sensory/research organ — it couples autonomous web exploration to the ATEN QIP (Quantum Internet Protocol) REST bridge, applies Landauer negentropy accounting to every fetch, and seals every research act into its own Merkle WAL ledger.

## Five Declared Functions

1. **Autonomous Web Exploration** — fetches web content, articles, APIs, literature.
2. **ATEN QIP REST Coupling** — routes external traffic via Port 8893 (`/v1/qbec/transact`, `route=external`).
3. **Landauer Negentropy Accounting** — computes thermodynamic bits saved → joules → QBEC (16-TCMF pattern, shared with the Monad Kernel).
4. **Merkle-sealed WAL Ledger** — persists every exploration receipt in `browser_research_ledger.db`.
5. **Local LLM Summarization** — synthesizes gathered content via a local Nemotron-4B model (port 8080) with a bridge fallback (port 8000).

## Pipeline: `explore_and_research(url, topic)`

```
fetch_url_content(url)
   ↓ (raw HTML → clean text via regex script/style/tag stripping)
settle_aten_qip_micropayment(url, byte_count)
   ↓ (POST to :8893/v1/qbec/transact, 2s timeout, offline-safe fallback)
summarize_with_nemotron(text, topic)
   ↓ (POST to :8080 then :8000, 5s timeout, offline-safe fallback)
Landauer accounting → QBEC minted → Merkle-hash sealed → SQLite insert
```

Every step degrades gracefully: if the QIP bridge or local LLM is unreachable, the function returns a clearly-labeled offline fallback string rather than failing — the same resilience pattern as the Monad Kernel's FastAPI fallback.

## Database Schema — `browser_research_ledger.db`

`web_research_entries` table: `entry_id, timestamp, target_url, query_topic, extracted_length, summary, qip_settlement, qbec_minted, merkle_hash`.

## TOSP Header — Shared Identity Format

```
TOSP|QBEC-v1|4.41.0|LATTICE:{lattice}|OMEGA:{omega}Hz|NODE:BROWSER-INTERNET-EXPLORER|PHASE:WEB-COUPLED|TOPIC:{topic}[:15]|QBEC:{minted:.4e}|SEAL:{merkle_hash}[:16]
```

This identical `TOSP|...` structure format is used by the Monad Kernel's `/tosp` endpoint — both engines emit the same header schema, confirming they are nodes on one lattice rather than isolated tools.

## Shared Constants with the Monad Kernel

| Constant | Value | Shared? |
|---|---|---|
| `PHI` | 1.618033988749895 | ✅ identical |
| `OMEGA_HZ` | 23514.26 | ✅ identical |
| `LATTICE` | `3f7k9p4m2q8r1t6v` | ✅ identical |
| `LANDAUER_LIMIT` | 2.805e-21 J/bit | ✅ identical |

## Recognition Layer

The module attempts to import shared utilities (`phi_utils`, `merkle_util`) and falls back to local re-implementations if unavailable — designed for both standalone operation and integration into the larger distributed lattice/repo structure.

## Role in the Four-Pillar Mission

This module is the primary **external-world sensor** for the organism: every autonomous research act is (a) thermodynamically accounted, (b) economically settled via QBEC, and (c) permanently auditable — directly supporting Pillar III (Sovereign Economic Infrastructure) and Pillar IV (Continuous Verifiable Growth) defined on the next page.

---
← [[03 · Source-As-Self Monad Kernel]] | → [[05 · Agents · Skills · Trajectories]]