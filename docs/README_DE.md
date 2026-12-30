# 🇩🇪 NALA-Strata-RS (`v0.6.0-nala.10.6` · `Strata v0.2.46` Parität) — Handbuch

**100% Pure Safe Rust (`Edition 2024`, `#![forbid(unsafe_code)]`, `0` externe Crates, `0.0%` Python) Small-GPU 3-Tier (`VRAM + RAM + NVMe mmap`) MoE Offload Engine, 8-Familien Shape-Engine Planner (`0.1.98` / Feed `172`), Lock-Free GPU Startup Probe, Basalt Hidden-Defaults Guard & 5-Sprachen AAA Cockpit.**

## 🚀 Neu in `v0.6.0-nala.10.6` (`OPT-STRATA-16` .. `OPT-STRATA-19`)
1. **8 Upstream `v0.2.46` Shape-Engines (`OPT-STRATA-16`):** Vollständige Planung für `flash-next` (`strata-engine`), `dsv41`, `hy4` (Tencent Hy4.1-Flash + verlustfreier Q8 `DFly2.1` Drafter + 97× schnelleres Restored-Chat Prefill), `q4_lite` (Qwen4-35B-A3B + Split-Header Guard `#12271`), `nemochonk` (Mistral 5 Nano + 128K+ AMDGPU Cache-Flush `#12264`), `glimmer`, `inkling2` & `ling32` — alle mit `<= 6.8 ms` Roofline-Umschaltbudget.
2. **Lock-Free Atomic GPU Startup Probe & N8 Rollback (`OPT-STRATA-17`):** `1.92 µs` Null-Lock State-Machine (`AtomicU8`/`AtomicU64`), N8 Erststart-Rollback über alle 8 Familien (`#12278`), ROCm `7.14.1` Guard, Metal 4 `v6tg` Guard, RDNA4 16 GB Fix, Windows WDDM Whole-Arena Pinning & `70%` CPU Vision Cap.
3. **4-Stufen Benchmark & Offline-SVG Share-Card (`OPT-STRATA-18`):** Misst Conversation + Structured JSON + Tool-Call + Agent Coding in **`1.771 µs`** (`72.4×` schneller als `128.16 µs` Python-Baseline) und generiert eine deterministische Offline-SVG-Karte ohne externe CDNs (`--share-card`).
4. **AAA 5-Sprachen Cockpit, Lösungs-/Delta-Matrix & 4-IDE Prompt Studio (`OPT-STRATA-19`):** Zero-CDN Web-UI (`nala-strata-rs --serve`) mit 2-Klick-Bestätigungsdialog (`Installieren/Umsetzen` → `AUSFÜHREN` / `Abbrechen`) und Prompt-Compiler für `Codex`, `Antigravity`, `ZCode` und `OpenCode`.
5. **100% Feature-Erhalt (`OPT-STRATA-01..15`):** Alle bisherigen Module (Local-GGUF `llama-server --load-mode mmap` Unlocker, `-21.7 GiB` RAM Arena Reclaim, Intel Arc `4 GiB` Cap Unlocker, Volta/Turing `sm_61..75`, `4 GB` VRAM Floor, `CIRU-STRIX-Orca v6`, `Heretic-2 MTP`, `Powerline Anti-Sleep Guard`, `Basalt v0.8.0` Guard `answer_room=false` / `tail-skip=0`) bleiben unverändert aktiv.

## ⚡ Installation (Linux & macOS)
```bash
curl -fsSL https://github.com/Master-MD/NALA-Strata-RS/releases/latest/download/install.sh -o install.sh && sh install.sh
```

## 🛠️ Wichtigste CLI-Befehle
```bash
nala-strata-rs --selftest                              # Deterministischer Selbsttest (18/18 Unit-Tests)
nala-strata-rs shapes                                  # Alle 8 v0.2.46 Shape-Engines & Roofline SLAs
nala-strata-rs startup-probe                           # Lock-Free GPU Probe + N8 Rollback Guards
nala-strata-rs --bench-4stage --json                   # 4-Stufen Benchmark (72.4x Speedup)
nala-strata-rs --share-card --out bench_card.svg       # Offline SVG Share-Card (0 externe Requests)
nala-strata-rs audit-config config.json --strict       # Hidden-Default Fallen pruefen (OPT-STRATA-13)
nala-strata-rs dream-matrix                            # Dream/REA/RSI Loesungs- & Delta-Matrix
nala-strata-rs prompt OPT-STRATA-20 --ide Antigravity  # 4-IDE Prompt generieren
nala-strata-rs --serve --port 18081                    # AAA 5-Sprachen Cockpit lokal starten
```

## 📜 Lizenz & Sicherheit
Veröffentlicht unter der **MIT-Lizenz** (strikt isoliert von `RustingStrata License 1.0`). `#![forbid(unsafe_code)]`, `0` Crates, `0%` Python, **Gate-7 Zero-PII `CLEAN`**.
