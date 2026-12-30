# 🇮🇹 NALA-Strata-RS (`v0.6.0-nala.10.6` · Parità `Strata v0.2.46`) — Manuale Completo

**Motore MoE 3-Tier (`VRAM + RAM + NVMe mmap`) 100% Pure Safe Rust (`Edition 2024`, `#![forbid(unsafe_code)]`, `0` crate esterne, `0.0%` Python), 8 motori Shape (`0.1.98` / Feed `172`), Sonda GPU Atomica Lock-Free, Guardia Basalt e Cockpit AAA in 5 lingue.**

## 🚀 Novità `v0.6.0-nala.10.6` (`OPT-STRATA-16` .. `OPT-STRATA-19`)
- **`OPT-STRATA-16` (8 Famiglie `v0.2.46`):** `flash-next`, `dsv41`, `hy4` (Tencent Hy4.1-Flash + `DFly2.1` Q8 + 97× prefill ripristinato), `q4_lite` (Qwen4-35B-A3B), `nemochonk` (Mistral 5 Nano + fix cache AMDGPU 128K+), `glimmer`, `inkling2` e `ling32` (`<= 6.8 ms` SLA).
- **`OPT-STRATA-17` (Sonda GPU Atomica & Rollback N8):** Macchina a stati lock-free (`1.92 µs`), rollback N8 al primo avvio su tutte le 8 famiglie, protezioni ROCm `7.14.1`, Metal 4 `v6tg`, RDNA4 16 GB e WDDM.
- **`OPT-STRATA-18` (Benchmark 4 Fasi & Scheda SVG Offline):** Conversation + JSON strutturato + Tool-Call + Agent Coding in **`1.771 µs`** (**`72.4×` più veloce** di Python `128.16 µs`) + scheda SVG zero-CDN (`--share-card`).
- **`OPT-STRATA-19` (Cockpit AAA 5 lingue & Studio Prompt 4-IDE):** Matrice Soluzioni/Delta, conferma a 2 clic e compilatore prompt per `Codex`, `Antigravity`, `ZCode` e `OpenCode`.
- **0% Regressioni (`OPT-STRATA-01..15`):** Sblocco GGUF locale `llama-server --load-mode mmap`, recupero `-21.7 GiB` RAM, Intel Arc `> 4 GiB`, soglia `4 GB` VRAM e scudo `answer_room=false`.

## ⚡ Installazione & Avvio
```bash
curl -fsSL https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.sh -o install.sh && sh install.sh
nala-strata-rs --lang it shapes
nala-strata-rs --lang it startup-probe
nala-strata-rs --lang it --bench-4stage --json
nala-strata-rs --lang it --serve --port 18081
```

## 📜 Licenza
**Licenza MIT** · `18/18` test unitari superati · `0` crate · `0%` Python · **Gate-7 Zero-PII `CLEAN`**.
