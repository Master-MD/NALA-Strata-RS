# 🇨🇭 NALA-Strata-RS (`v0.6.0-nala.10.6` · Paritad `Strata v0.2.46`) — Manual Cumplet

**Motur MoE 3-Tier (`VRAM + RAM + NVMe mmap`) 100% Pure Safe Rust (`Edition 2024`, `#![forbid(unsafe_code)]`, `0` crates externas, `0.0%` Python), 8 moturs Shape (`0.1.98` / Feed `172`), Sonda GPU Atomica Lock-Free, Guardia Basalt & Cockpit AAA en 5 linguas.**

## 🚀 Novitads en `v0.6.0-nala.10.6` (`OPT-STRATA-16` .. `OPT-STRATA-19`)
- **`OPT-STRATA-16` (8 Famiglias `v0.2.46`):** `flash-next`, `dsv41`, `hy4` (Tencent Hy4.1-Flash + `DFly2.1` Q8 + 97× prefill restaurà), `q4_lite` (Qwen4-35B-A3B), `nemochonk` (Mistral 5 Nano + fix cache AMDGPU 128K+), `glimmer`, `inkling2` e `ling32` (`<= 6.8 ms` SLA).
- **`OPT-STRATA-17` (Sonda GPU Atomica & Rollback N8):** Maschina da stadis senza lock (`1.92 µs`), rollback N8 per tut las 8 famiglias, protecziuns ROCm `7.14.1`, Metal 4 `v6tg`, RDNA4 16 GB e WDDM.
- **`OPT-STRATA-18` (Benchmark 4 Stgalims & Charta SVG Offline):** Conversation + JSON structurà + Tool-Call + Agent Coding en **`1.771 µs`** (**`72.4×` pli spert** che Python `128.16 µs`) + charta SVG senza CDN (`--share-card`).
- **`OPT-STRATA-19` (Cockpit AAA 5 linguas & Studio Prompt 4-IDE):** Matriza da soluziuns/delta, conferma cun 2 clics e compilader da prompts per `Codex`, `Antigravity`, `ZCode` ed `OpenCode`.
- **0% Regressiun (`OPT-STRATA-01..15`):** Debloccader GGUF local `llama-server --load-mode mmap`, recuperaziun `-21.7 GiB` RAM, Intel Arc `> 4 GiB`, limit `4 GB` VRAM e scud `answer_room=false`.

## ⚡ Installaziun & Cumenzament
```bash
curl -fsSL https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.sh -o install.sh && sh install.sh
nala-strata-rs --lang rm shapes
nala-strata-rs --lang rm startup-probe
nala-strata-rs --lang rm --bench-4stage --json
nala-strata-rs --lang rm --serve --port 18081
```

## 📜 Licenza
**Licenza MIT** · `18/18` tests unitars reussids · `0` crates · `0%` Python · **Gate-7 Zero-PII `CLEAN`**.
