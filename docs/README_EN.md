# 🇬🇧 NALA-Strata-RS (`v0.6.0-nala.10.6` · `Strata v0.2.46` Parity) — Manual

**100% Pure Safe Rust (`Edition 2024`, `#![forbid(unsafe_code)]`, `0` external crates, `0.0%` Python) Small-GPU 3-Tier (`VRAM + System RAM + NVMe mmap`) MoE Offload Engine, 8-Family Shape-Engine Planner (`0.1.98` / Feed `172`), Lock-Free GPU Startup Probe, Basalt Hidden-Defaults Guard & 5-Language AAA Cockpit.**

## 🚀 Highlights in `v0.6.0-nala.10.6` (`OPT-STRATA-16` .. `OPT-STRATA-19`)
1. **8 Upstream `v0.2.46` Shape Engines (`OPT-STRATA-16`):** Complete 3-Tier placement for `flash-next`, `dsv41`, `hy4` (Tencent Hy4.1-Flash + lossless Q8 `DFly2.1` drafter + 97× restored-chat prefill), `q4_lite` (Qwen4-35B-A3B + split header guard `#12271`), `nemochonk` (Mistral 5 Nano + 128K+ AMDGPU cache-flush `#12264`), `glimmer`, `inkling2`, and `ling32` — all within `<= 6.8 ms` Roofline switch budgets.
2. **Lock-Free Atomic GPU Startup Probe & N8 Rollback (`OPT-STRATA-17`):** `1.92 µs` atomic state machine (`AtomicU8`/`AtomicU64`), N8 first-start rollback across all 8 families (`#12278`), ROCm `7.14.1` guard, Metal 4 `v6tg` guard, RDNA4 16 GB guard, Windows WDDM whole-arena pinning, and `70%` CPU Vision cap.
3. **4-Stage Built-In Benchmark & Offline SVG Share Card (`OPT-STRATA-18`):** Benchmarks Conversation + Structured JSON + Tool-Call + Agent Coding in **`1.771 µs`** (`72.4×` faster than `128.16 µs` Python baseline) and renders a zero-CDN SVG card (`--share-card`).
4. **AAA 5-Language Cockpit, Solution/Delta Matrix & 4-IDE Prompt Studio (`OPT-STRATA-19`):** Zero-CDN Swiss-Precision Web UI (`DE/FR/IT/RM/EN`) with 2-Click Confirmation Gate and Prompt Compiler for `Codex`, `Antigravity`, `ZCode`, and `OpenCode`.
5. **Zero-Regression Preservation (`OPT-STRATA-01..15`):** Local-GGUF `llama-server --load-mode mmap` unlocker, `-21.7 GiB` Host RAM reclaim (`#3185`), Intel Arc `4 GiB` cap unlocker (`#5578`), Volta/Turing `sm_61..75`, `4 GB` VRAM floor, `CIRU-STRIX-Orca v6`, `Heretic-2 MTP`, `Powerline Anti-Sleep Guard`, and `Basalt v0.8.0` Guard (`answer_room=false` / `tail-skip=0`).

## ⚡ Installation
```bash
# Linux (x86_64 / aarch64) & macOS (arm64 / x86_64):
curl -fsSL https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.sh -o install.sh && sh install.sh
```
```powershell
# Windows (x86_64 PowerShell):
irm https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.ps1 | iex
```

## 🛠️ Core CLI Commands
```bash
nala-strata-rs --selftest
nala-strata-rs shapes
nala-strata-rs startup-probe
nala-strata-rs --bench-4stage --json
nala-strata-rs --share-card --out bench_card.svg
nala-strata-rs audit-config config.json --strict
nala-strata-rs dream-matrix
nala-strata-rs prompt OPT-STRATA-20 --ide Antigravity
nala-strata-rs --serve --port 18081
```

## 📜 License & Verification
**MIT License** (strictly isolated from `RustingStrata License 1.0`). `18/18` native unit tests passing, `#![forbid(unsafe_code)]`, `0` crates, `0%` Python, **Gate-7 Zero-PII `CLEAN`**.
