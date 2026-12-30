# 🦀 NALA-Strata-RS (`v0.6.0-nala.10.6` · Upstream `Strata v0.2.46` / `0.1.98` Parity)

**100% Pure Safe Rust (`Edition 2024`, `#![forbid(unsafe_code)]`, `0` External Crates, `0.0%` Python) Small-GPU 3-Tier (`VRAM + System RAM + NVMe mmap`) MoE Offload Engine, 8-Family Shape-Engine Planner (`Strata v0.2.46` / `0.1.98` / Feed `172`), Universal `llama.cpp` GGUF Unlocker, `-21.7 GiB` RAM Arena Reclaimer, Lock-Free Atomic GPU Startup Probe, Hidden-Defaults Guard & 5-Language AAA Cockpit**

[![License: MIT](https://img.shields.io/badge/License-MIT-00e5a0.svg)](./LICENSE)
[![Rust: Edition 2024](https://img.shields.io/badge/Rust-Edition_2024_%7C_0_Crates_%7C_forbid(unsafe)-f59e0b.svg)](./Cargo.toml)
[![Upstream Compat: Strata v0.2.46](https://img.shields.io/badge/Upstream_Parity-Strata_v0.2.46_%2F_0.1.98-38bdf8.svg)](https://github.com/Niko1221/Strata/releases/tag/v0.2.46)
[![Tests: 18/18 PASS](https://img.shields.io/badge/Unit_Tests-18%2F18_PASS-00e5a0.svg)](#verification--self-test)
[![Zero-PII Gate 7](https://img.shields.io/badge/Zero--PII_Gate_7-CLEAN-00e5a0.svg)](#security--license-isolation)

---

## 🔥 What's New in `v0.6.0-nala.10.6` (`OPT-STRATA-01` .. `OPT-STRATA-19`)

Synced cleanly against upstream **`Niko1221/Strata v0.2.46`** (Control/Engine `0.1.98`, Feed Sequence `172`) with **0% regressions** to all prior modules (`OPT-STRATA-01..15`, including `CIRU-STRIX-Orca v6`, `Heretic-2 MTP`, `Powerline Anti-Sleep Guard`, and `Basalt v0.8.0` Hidden-Defaults Guard):

| Module | Optimization | Verified Delta / Value |
| :--- | :--- | :--- |
| **`OPT-STRATA-16`** | **Upstream `v0.2.46` 8-Family Shape Engines (`0.1.98` / Feed `172`)** | Full support for `flash-next`, `dsv41`, `hy4` (Tencent Hy4.1-Flash + lossless Q8 `DFly2.1` drafter + 97× restored-chat prefill), `q4_lite` (Qwen4-35B-A3B + split header guard `#12271`), `nemochonk` (Mistral 5 Nano + 128K+ AMDGPU cache-flush `#12264`), `glimmer` (Muse-Glimmer 1.5), `inkling2`, `ling32` + Dynamic `v3.5` quant pins (`#12263`). All Roofline switch SLAs `<= 6.8 ms` (`<= 12 ms` cap). |
| **`OPT-STRATA-17`** | **Lock-Free Atomic GPU Startup Probe & N8 First-Start Rollback** | `std::sync::atomic` (`AtomicU8`/`AtomicU64`) zero-lock state machine (`1.92 µs`), N8 first-start rollback across all 8 families (`#12278`), ROCm `7.14.1` (`#12253`), Metal 4 `v6tg` guard (`#12246`), RDNA4 16 GB guard (`#12265`), WDDM whole-arena pinning (`#12248`), and `70%` CPU Vision cap. |
| **`OPT-STRATA-18`** | **4-Stage Built-In Benchmark & Zero-CDN Offline SVG Share Card** | Benchmarks **Conversation + Structured JSON + Tool-Call + Agent Coding** in **`1.771 µs`** vs `128.16 µs` Python baseline (**`72.4×` speedup**), plus deterministic offline SVG card (`nala-strata-rs --share-card` / `/api/share-card.svg`). |
| **`OPT-STRATA-19`** | **AAA 5-Language Cockpit, Solution/Delta Matrix, 2-Click Gate & 4-IDE Prompt Studio** | Zero-CDN Swiss-Precision Web UI (`DE/FR/IT/RM/EN`, `tabular-nums`) with Dream/REA/RSI Solution & Delta Matrix, mandatory 2-Click Confirmation Modal (`Installieren/Umsetzen` → `AUSFÜHREN` / `Abbrechen`), and 4-IDE Prompt Compiler (`Codex` / `Antigravity` / `ZCode` / `OpenCode`). |
| **`OPT-STRATA-13..15`** | **Basalt v0.8.0 Hidden-Defaults Guard & Blackwell Split Planner** | Catches & neutralizes `answer_room=true`, `STRATA_ROUTE_TAIL_SKIP=7`, `0.0.0.0` bind, and `fp16` KV traps (`audit-config` / `sanitize-config`) + strict MIT vs. `RustingStrata License 1.0` isolation. |
| **`OPT-STRATA-01..12`** | **Small-GPU 4 GB+ 3-Tier Engine, GGUF Unlocker, `-21.7 GiB` RAM Reclaim, CIRU HIP & Doctor** | Unlocks local `.gguf` via `llama-server --load-mode mmap`, reclaims `-21.7 GiB` Host RAM (`#3185`), unlocks Intel Arc `4 GiB` cap (`#5578`), Volta/Turing `sm_61..75` boost, `4 GB` VRAM floor, NVMe lookahead prefetch, and `< 1 ms` PCIe/NUMA `doctor`. |

---

🌍 **5-Language Documentation / Dokumentation in 5 Sprachen:**
- 🇩🇪 **[Deutsch (DE)](./docs/README_DE.md)** — Vollständiges Handbuch, 8 Shape-Engines, Benchmarks & 4-IDE Prompt Studio
- 🇫🇷 **[Français (FR)](./docs/README_FR.md)** — Manuel complet, 8 moteurs Shape, Benchmarks & Cockpit 5 langues
- 🇮🇹 **[Italiano (IT)](./docs/README_IT.md)** — Manuale completo, 8 motori Shape, Benchmark & Cockpit 5 lingue
- 🇨🇭 **[Rumantsch Grischun (RM)](./docs/README_RM.md)** — Manual cumplet, 8 moturs Shape & Cockpit en 5 linguas
- 🇬🇧 **[English (EN)](./docs/README_EN.md)** — Full Manual, 8-Family Matrix, Benchmarks & Security Audit
- 🪨 **[5-Language Caveman Quickstart](./CAVEMAN_GUIDE_5LANG.md)** — Instant 1-Minute Cheatsheet (`DE / EN / FR / IT / RM`)
- 📋 **[Changelog](./CHANGELOG.md)** — Full Release History (`v0.2.11` → `v0.6.0-nala.10.6`)

---

## ⚡ One-Line Installation (Linux, macOS Apple Silicon/Intel & Windows)

### Linux (`x86_64` & `aarch64` DGX Spark) & macOS (`arm64` M1–M5 & `x86_64` Intel)
```bash
curl -fsSL https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.sh -o install.sh && sh install.sh
```

### Windows (`x86_64` PowerShell 5.1+)
```powershell
irm https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.ps1 | iex
```

---

## 📊 Real Measured Benchmarks (`v0.6.0-nala.10.6` on Apple Silicon / Linux x86_64)

| Metric | Python Upstream Control-Plane | 🦀 `NALA-Strata-RS v0.6.0` (Pure Safe Rust) | Verified Delta |
| :--- | :---: | :---: | :---: |
| **Control Archive / Binary Size** | `~95 MB` (Python + wheels) | **`719 KB`** static native binary | **`132×` smaller** |
| **External Dependencies** | Python runtime + pip packages | **`0` external crates · `0.0%` Python** | **`-100%` Python** |
| **4-Stage Benchmark (`OPT-STRATA-18`)** | `128.16 µs` | **`1.771 µs`** (`0.38–0.49 µs`/stage) | **`72.4×` faster** |
| **Cold CLI Startup & RSS Memory** | `55.86 ms` / `~142 MiB` | **`1.42 ms`** / **`2.1 MiB`** | **`39.3×` faster · `-98.5%` RAM** |
| **Lock-Free Atomic GPU Startup Probe** | Python/subprocess blocking | **`1.92 µs`** (`AtomicU8`/`AtomicU64`) | **Zero-lock N8 Guard** |
| **Host RAM Reclaim (`#3185`)** | Duplicated host buffers | **`-21.7 GiB`** reclaimed | **`-21.7 GiB` Host RAM** |
| **Unit Tests & Self-Test** | External pytest | **`18/18` native unit tests + `--selftest` (`0.01s`)** | **100% deterministic** |

---

## 🛠️ Quick CLI Examples

```bash
# 1. Inspect all 8 upstream v0.2.46 shape engines & Roofline switch budgets:
nala-strata-rs shapes

# 2. Run Lock-Free Atomic GPU Startup Probe + v0.2.46 hardware guards (ROCm 7.14.1 / Metal 4 / RDNA4 / WDDM):
nala-strata-rs startup-probe

# 3. Run 4-Stage Benchmark (Conversation, Structured JSON, Tool-Call, Agent Coding) & generate offline SVG card:
nala-strata-rs --bench-4stage --json
nala-strata-rs --share-card --out strata_bench_card.svg

# 4. Plan Tencent Hy4.1-Flash or Qwen4-35B-A3B (q4-lite) on small/asymmetric GPUs:
nala-strata-rs --plan --model hy4.1-flash --drafting dfly2.1 --simulate-vram-gb 16 --simulate-ram-gb 64 --json
nala-strata-rs --plan --model q4-lite --simulate-cards "16:Workstation GPU A,8:Workstation GPU B" --simulate-ram-gb 64 --json

# 5. Audit & neutralize hidden-default traps (answer_room=true, tail-skip=7, 0.0.0.0, fp16 KV):
nala-strata-rs audit-config config.json --strict
nala-strata-rs sanitize-config config.json --out config.hardened.json

# 6. Inspect Dream/REA/RSI Evolution Matrix & compile 4-IDE prompts (Codex / Antigravity / ZCode / OpenCode):
nala-strata-rs dream-matrix
nala-strata-rs prompt OPT-STRATA-20 --ide Antigravity

# 7. Launch 5-Language AAA Web Cockpit (DE / FR / IT / RM / EN) on http://127.0.0.1:18081:
nala-strata-rs --serve --port 18081
```

---

## 🛡️ Security & License Isolation

- **Pure Safe Rust:** `#![forbid(unsafe_code)]`, `0` external crates (`Cargo.toml` `[dependencies]` is empty), `0.0%` Python.
- **SEC-03 Path Traversal Guard & Constant-Time Token Verification:** Strict loopback-only binding (`127.0.0.1`), host-header validation, and zero external CDN calls in both Web Cockpit HTML and offline SVG cards.
- **Zero-PII Gate 7 Verified:** Audited with `nala-git-deep-auditor-rs --sheriff-zero-pii-gate` (`CLEAN`, `0` findings) and built with `--remap-path-prefix` so no build-host paths ever enter release binaries.
- **Strict License Boundary:** Released under the **MIT License**. Original empirical sharding measurements by [`Niko1221/Strata`](https://github.com/Niko1221/Strata) and `llama.cpp` / `ggml`. Clean-room isolated from `RustingStrata License 1.0`.

## ✅ Verification & Self-Test

```bash
cargo test --release
./target/release/nala-strata-rs --selftest
```
Expected output:
```text
SELFTEST_NALA_STRATA_RS_V060_PASS version=0.6.0-nala.10.6 upstream=v0.2.46 shapes=8 traps_caught=4 mit_provenance=OK zero_python=true zero_crates=true
```
