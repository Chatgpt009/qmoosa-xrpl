# XRP Ledger (XRPL) — QMoosa PQC Project Collection (`qmoosa-xrpl`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **XRP Ledger (XRPL)** (`xrpl`)
- **Ecosystem / VM:** Payments L1 · `Native / Hooks`
- **Primary Wallets:** Xaman (Xumm)
- **PQC Migration Note:** Multi-sign & amendment-based crypto agility
- **Total Unique Projects in this Repo:** **2,500** (omniverse: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-xrpl/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **XRP Ledger (XRPL)**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 32 | `NEX` | Nexus Prime | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 72 | `NEB` | Nebula Prime | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 112 | `EPO` | Epoch Prime | `omniverse` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 152 | `HYPE` | Hyperverse Alpha | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 192 | `HORI` | Horizon Alpha | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 232 | `EQUI` | Equinox Alpha | `omniverse` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 272 | `QHRT` | Matrix Alpha | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 312 | `XLGR` | Aether Beta | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 352 | `EOVP` | Lattice Beta | `omniverse` | `B36/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 392 | `LSKN` | Nadir Beta | `omniverse` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 432 | `SVZL` | Prism Beta | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 472 | `ZZOJ` | Continuum Gamma | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 512 | `HDDH` | Quasar Gamma | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 552 | `OGSF` | Infinity Gamma | `omniverse` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 592 | `VKHD` | Xenoverse Delta | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
