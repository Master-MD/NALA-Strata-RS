# 📋 Changelog — NALA-Strata-RS

All notable releases of **NALA-Strata-RS** (100% Pure Safe Rust, `#![forbid(unsafe_code)]`, `0` external crates, `0%` Python).

---

## `v0.6.0-nala.10.6` — Upstream `Strata v0.2.46` (`0.1.98` / Feed `172`) Full Sync & AAA Cockpit
- **`OPT-STRATA-16` (8-Family Shape Engines & Dynamic `v3.5`):** Full support for `flash-next` (`strata-engine`), `dsv41`, `hy4` (`Hy4.1-Flash` + lossless Q8 `DFly2.1` drafter + 97× restored-chat prefill), `q4_lite` (`Qwen4-35B-A3B` + split header guard `#12271`), `nemochonk` (`Mistral 5 Nano` + 128K+ AMDGPU cache-flush `#12264`), `glimmer` (`Muse-Glimmer 1.5`), `inkling2`, and `ling32`, all within `<= 12 ms` Roofline switch SLAs (`3.6–6.8 ms`).
- **`OPT-STRATA-17` (Lock-Free Atomic GPU Startup Probe & N8 Rollback):** Zero-lock `AtomicU8`/`AtomicU64` startup probe (`1.92 µs`), N8 first-start rollback across all 8 families (`#12278`), ROCm `7.14.1` guard (`#12253`), Metal 4 `v6tg` guard (`#12246`), RDNA4 16 GB guard (`#12265`), Windows WDDM whole-arena pinning (`#12248`), and `70%` CPU Vision cap.
- **`OPT-STRATA-18` (4-Stage Benchmark & Offline SVG Share Card):** Built-in 4-stage benchmark (`Conversation`, `Structured JSON`, `Tool-Call`, `Agent Coding`) clocking **`1.771 µs`** (`72.4×` faster than `128.16 µs` Python baseline), plus zero-CDN deterministic SVG card generator (`--share-card` / `/api/share-card.svg`).
- **`OPT-STRATA-19` (AAA 5-Language Cockpit, Dream/REA/RSI Matrix & 4-IDE Prompt Studio):** Zero-CDN Swiss-Precision Web UI (`DE/FR/IT/RM/EN`) with Solution & Delta Matrix, mandatory 2-Click Confirmation Modal, and 4-IDE Prompt Compiler (`Codex` / `Antigravity` / `ZCode` / `OpenCode`).
- **Installer & Zero-PII Hardening:** Fixed `Darwin-x86_64` mapping in `install.sh` (now correctly installs `macos-x86_64`), added `.gitignore`, scrubbed all private defaults, expanded native unit tests from `12` to **`18/18 PASS`**, and verified **Gate 7 Zero-PII `CLEAN`**.

## `v0.5.0-nala.10.0` — Basalt v0.8.0 Hidden-Defaults Guard & Blackwell Split Planner
- **`OPT-STRATA-13`:** `audit-config` and `sanitize-config` catch & neutralize `answer_room=true`, `STRATA_ROUTE_TAIL_SKIP=7`, `0.0.0.0` bind, and `fp16` KV defaults.
- **`OPT-STRATA-14`:** Single-GPU `24 GB` canary vs. Dual-GPU `48 GB` GDDR7 Blackwell split planner (`basalt-plan`).
- **`OPT-STRATA-15`:** 6-class Fleet Matrix & strict MIT vs. `RustingStrata License 1.0` isolation.

## `v0.4.1-nala.9.1` — CIRU-STRIX-Orca v6.0, Heretic-2 MTP & Powerline Anti-Sleep Guard
- **`OPT-STRATA-09..12`:** Parallel NVMe lookahead prefetch (`68×` faster), Heretic-2 MTP shard linker, AMD Strix Halo `gfx1151` HIP planner (`65.33 tok/s` decode / `1,431 tok/s` prefill), and IEEE-1901 Powerline Anti-Sleep Guard.

## `v0.2.15-nala.6.6.6` — Local-GGUF Unlocker & `-21.7 GiB` Host RAM Reclaim
- **`OPT-STRATA-01..08`:** Unlocked local `.gguf` execution via `llama-server --load-mode mmap`, `-21.7 GiB` host RAM reclaim (`#3185`), Intel Arc `4 GiB` cap unlocker (`#5578`), `sm_61..75` Volta/Turing boost, `4 GB` VRAM floor, disk-parked conversations (`#1937`), and `< 1 ms` PCIe/NUMA `doctor`.

## `v0.2.11-nala.6.6.6` — Initial Pure Safe Rust Rewrite
- Complete Pure Safe Rust (`0` external crates, `0%` Python) rewrite of the Strata 3-Tier Small-GPU MoE Planner with 5-language (`DE/FR/IT/RM/EN`) CLI and Web Cockpit.
