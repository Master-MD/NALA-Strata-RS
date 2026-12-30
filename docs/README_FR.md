# 🇫🇷 NALA-Strata-RS (`v0.6.0-nala.10.6` · Parité `Strata v0.2.46`) — Manuel Complet

**Moteur MoE 3-Tiers (`VRAM + RAM + NVMe mmap`) 100% Rust Sûr (`Edition 2024`, `#![forbid(unsafe_code)]`, `0` crate externe, `0.0%` Python), 8 moteurs Shape (`0.1.98` / Feed `172`), Sonde GPU Atomique Lock-Free, Garde Basalt & Cockpit AAA en 5 langues.**

## 🚀 Nouveautés `v0.6.0-nala.10.6` (`OPT-STRATA-16` .. `OPT-STRATA-19`)
- **`OPT-STRATA-16` (8 Familles `v0.2.46`) :** `flash-next`, `dsv41`, `hy4` (Tencent Hy4.1-Flash + `DFly2.1` Q8 + 97× prefill restauré), `q4_lite` (Qwen4-35B-A3B), `nemochonk` (Mistral 5 Nano + fix cache AMDGPU 128K+), `glimmer`, `inkling2` et `ling32` (`<= 6.8 ms` SLA).
- **`OPT-STRATA-17` (Sonde GPU Atomique & Rollback N8) :** Machine à états sans verrou (`1.92 µs`), rollback N8 premier démarrage sur les 8 familles, gardes ROCm `7.14.1`, Metal 4 `v6tg`, RDNA4 16 Go et WDDM.
- **`OPT-STRATA-18` (Benchmark 4 étapes & Carte SVG Hors-Ligne) :** Conversation + JSON structuré + Tool-Call + Agent Coding en **`1.771 µs`** (**`72.4×` plus rapide** que Python `128.16 µs`) + carte SVG sans CDN (`--share-card`).
- **`OPT-STRATA-19` (Cockpit AAA 5 langues & Studio Prompt 4-IDE) :** Matrice Solution/Delta, validation à 2 clics et générateur de prompts (`Codex`, `Antigravity`, `ZCode`, `OpenCode`).
- **0% Régression (`OPT-STRATA-01..15`) :** Débloqueur GGUF local `llama-server --load-mode mmap`, récupération `-21.7 Gio` RAM, Intel Arc `> 4 Gio`, `4 Go` VRAM minimum et garde `answer_room=false`.

## ⚡ Installation & Démarrage
```bash
curl -fsSL https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.sh -o install.sh && sh install.sh
nala-strata-rs --lang fr shapes
nala-strata-rs --lang fr startup-probe
nala-strata-rs --lang fr --bench-4stage --json
nala-strata-rs --lang fr --serve --port 18081
```

## 📜 Licence
**Licence MIT** · `18/18` tests unitaires validés · `0` crates · `0%` Python · **Gate-7 Zero-PII `CLEAN`**.
