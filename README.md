# VIctory-RTX3090 (`cool_fox` / `cgbj` Optimized Fork)

[![CI](https://github.com/MatyEjsr/VIctory-RTX3090/actions/workflows/ci.yml/badge.svg)](https://github.com/MatyEjsr/VIctory-RTX3090/actions/workflows/ci.yml)

Optimized fork of **[DoubleGhosty/cool_fox](https://github.com/DoubleGhosty/cool_fox)** (based on [VIctory](https://github.com/Marvisak/VIctory)), tuned for **8-thread CPUs (SMT OFF)**, **32 GB system RAM**, and **NVIDIA RTX 3090 (24 GB VRAM)** on Windows 11 D3D12.

> **Legal notice:** This repository contains no copyrighted game code, keys, assets, or executables. It does not provide or link to any third-party software, and does not instruct or encourage bypassing console protections. Use only with software you are legally entitled to run. All original code here is licensed under **GPL-3.0-or-later** (see [LICENSE](LICENSE) and [docs/asset-policy.md](docs/asset-policy.md)).

---

## České shrnutí (Czech Summary)

Tento fork kombinuje nejefektivnější optimalizace z komunitních forků **VIctory** a **cool_fox** (`cgbj`) s vlastními úpravami paměťového rozpočtu tak, aby hra na sestavě **Ryzen 7 7800X3D (SMT vypnuto = 8 vláken), 32 GB RAM, RTX 3090 (24 GB VRAM)** běžela plynule bez stránkování na disk:

- **Nativní výkon (`rel-final-v2-180s`, `b1b20684`):** skok z původních **6,3 FPS** (`baseline-seriesx`) na ustálených **29,9 FPS** (`33,6 ms`, vzorky **29,2–30,8 FPS**), celkový medián **24,0 FPS**, CPU příprava snímku **21,9–23,8 ms** ustáleně, GPU čas **0,0 ms** ustáleně.
- **Paměť:** RAM commit klesl ze **37,0 GB** (stránkování) na **30,59 GB** (`PeakVramMb = 14,75 GB` z původních `20,19 GB`), **0 pádů** a **0 GPU device removal**.
- **60 FPS výstup:** Společně s **Lossless Scaling (LSFG 3, 2× Fixed)** běží výsledný obraz na **~60 FPS**, volitelně přes **SixLauncher**.
- Podrobný rozbor všech commitů, přeneseného kódu z forků, proměnných prostředí a kompletní benchmarky najdete v **[docs/OPTIMIZATIONS.md](docs/OPTIMIZATIONS.md)** a přenosný spouštěč v **[Play-VIctory-RTX3090.cmd](Play-VIctory-RTX3090.cmd)**.

---

## Performance Summary (165s–180s Benchmarks)

Tested on **Ryzen 7 7800X3D (SMT OFF, 8 threads)** · **32 GB RAM (31.4 GB usable)** · **RTX 3090 24 GB** · **NVMe SSD** · `1920x1080`, `--console series-x`:

| Metric | Baseline (`92afbcf9`) | Mid-point (`5120c5aa`, 180s) | `VIctory-NVIDIA` (`nv1`, 180s) | `VIctory-Fast` (`vf3-thin1`, 165s) | **This Fork (`b1b20684`, 180s)** | With LSFG 3 (`2x`) |
|---|---:|---:|---:|---:|---:|---:|
| **Steady World Median FPS** (`SteadyWorldMedFps`) | — | 27.1 FPS (37.0 ms) | 22.5 FPS (45.6 ms) | 26.7 FPS (peak 27.0) | **29.9 FPS** *(33.6 ms; peak 30.8 in `rel33`)* | **~60 FPS** |
| **Overall World Median FPS** (`WorldMedFps`) | 6.3 FPS | 15.6 FPS | 22.1 FPS | 15.8 FPS | **24.0 FPS** *(~3.8× baseline)* | — |
| **Overall World Average FPS** (`WorldAvgFps`) | 5.0 FPS | 15.1 FPS | 20.8 FPS | 15.9 FPS | **17.4 FPS** | — |
| **CPU Frame Prep** (`WorldCpuPrepMs`) | 72.7 ms | 43.8 ms *(26.6–29.5 steady)* | 26.8 ms | 22.1 ms *(14.6 steady)* | **34.9 ms** *(21.9–23.8 steady)* | — |
| **GPU Execution Time** (`WorldGpuMs`) | 10.4 ms | 0.0 ms | 7.6 ms | 7.8 ms | **1.1 ms** *(0.0 ms steady)* | — |
| **Copy / Upload** (`WorldCopyMs` / `Mb`) | 17.5 ms / 109.2 MB | 15.1 ms / 78.6 MB | 13.3 ms / 34.8 MB | 10.5 ms / 65.3 MB | **14.3 ms / 59.2 MB** *(8.4–10 ms steady)* | — |
| **RAM Commit** (`Steady` / `Peak`) | 36.97 / 37.21 GB *(paging)* | 29.51 / 31.88 GB | 33.34 / 33.34 GB *(paging)* | 30.10 / 32.69 GB | **30.59 / 33.81 GB** *(fits 32 GB)* | — |
| **Peak VRAM** (`PeakVramMb`) | 20,194 MB | 14,895 MB | 17,642 MB | 15,782 MB | **14,746 MB** *(−5.4 GB)* | — |
| **Device Removed / Crashes** | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | **0 / 0** | — |

---

## What Came From Where (Fork Provenance & Architecture)

This fork cherry-picks and adapts proven wins from across the VIctory fork ecosystem while discarding paths that regress memory commit or break upstream unit tests:

| Feature / Change | Origin / Upstream Fork | What It Does | Key Files |
|---|---|---|---|
| **GPU-Only Copyback Elision** (`VICTORY_GPU_ONLY_COPYBACK=1\|2`, compact `GPU_ONLY_WATCHED`) | [maren-halv/VIctory-Fast](https://github.com/maren-halv/VIctory-Fast) (`dd83629`, `11b1d4c`) | Tracks card buffers only read by the GPU and skips CPU write-watch copybacks unless CPU readback occurs (mode `2` skips ~3,550 gpu writes / ~107 GB/frame cleanly without `VIctory-Fast`'s 38 GB commit spike or 4 failing tests). | `crates/victory-gpu/src/shadow.rs`, `host.rs` |
| **Renderer Port #2 + Safe Fallback** (`VICTORY_PORT_DESCRIPTORS=1`) | [Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD) (`f249fe05`) & [avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX) (`4aeb6d08`) | Hooks the title's 6 descriptor-store instructions so only actually written heap slots are scanned (cuts ~600,000 slot scans/frame down to a tiny delta), keeping a budgeted fallback (16 pages every 8 frames). | `crates/victory-gpu/src/port_descriptors.rs`, `crates/victory-loader/src/descriptor_sites.rs` |
| **Apart Fallback & Render-Target Reserve** (`VICTORY_PORT_DESCRIPTORS_APART=1`, `1536 MB`) | [runkmaskin/runkis-nvidia](https://github.com/runkmaskin/runkis-nvidia) (`fecceb8e`, `22cf45ac`) | Skips slots already handled in the current round during fallback sweeps and raises render-target headroom tuning. | `crates/victory-gpu/src/port_descriptors.rs`, `descriptor/host.rs` |
| **Joined Resource Barriers** (`VICTORY_JOIN_BARRIERS=1`) | [Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD) (`f7fb366c`) | Coalesces consecutive D3D12 resource transition/UAV barriers in recorded lists. | `crates/victory-gpu/src/host/rec.rs`, `host.rs`, `list.rs` |
| **`HostHeap::id` Lock & `Taken` Bitset** | [Steenax6/VIctory-NVID](https://github.com/Steenax6/VIctory-NVID) / [Xeltax/VIcky](https://github.com/Xeltax/VIcky) patterns | Splits per-slot allocator tracking (`Taken` bitset) and per-heap ID locks to reduce contention during parallel list recording. | `crates/victory-gpu/src/descriptor/host.rs`, `draw.rs`, `descriptor.rs` |
| **Pipeline Leave-Out Filter** (`VICTORY_LEAVE_OUT`) | [louketa/foxhound](https://github.com/louketa/foxhound) (`672442b7`) | Allows skipping specific shader hashes during pipeline compilation without aborting frames. | `crates/victory-gpu/src/pipeline/make.rs` |
| **HLE Timers, Scatter Check, BC7 & Ambient** | [DexNom/VIctory](https://github.com/DexNom/VIctory) / Belobug / NVIDIA community forks | Dedicated `xasync` timer wait pool, `xmem` scatter validation, `dstorage` `release_file`, `bcpack` BC7 rotation fix, and ambient violet probe filter. | `crates/victory-hle/src/modules/*`, `crates/victory-formats/src/bcpack.rs`, `ambient.rs` |
| **VRAM Budget Cap (`VICTORY_VRAM_CAP_MB`), Heap Throttle, Spin, AVX2 & LTO** | **Original in this fork** (`a6eaa8ac..1dfc7739`) | Prevents 24 GB GPUs from overflowing 32 GB system RAM via WDDM commit (`VICTORY_VRAM_CAP_MB=14336`); adds `VICTORY_HEAP_ROUND`, `VICTORY_WIDE_SPIN=150`, opt-in `VICTORY_HELPER_PRIORITY`, AVX2 `changed_runs`, atomic wide barriers, and ThinLTO + `target-cpu=native`. | `host.rs`, `shadow.rs`, `draw.rs`, `cores.rs`, `Cargo.toml`, `.cargo/config.toml` |

Detailed explanations, commit hashes, and full benchmark telemetry are documented in **[docs/OPTIMIZATIONS.md](docs/OPTIMIZATIONS.md)**.

---

## How to Build & Run

### Requirements
- Windows 10/11 x64
- CPU with AVX2 support *(Note: `.cargo/config.toml` sets `-C target-cpu=native` for maximum performance on the build host; remove `.cargo/config.toml` before building binaries intended for older CPUs.)*
- Direct3D 12 GPU with Shader Model 6.6 and Mesh Shaders
- Rust toolchain (pinned in `rust-toolchain.toml`) and MSVC C++ Build Tools (Windows SDK)

### Build from Source

```powershell
git clone https://github.com/MatyEjsr/VIctory-RTX3090.git
cd VIctory-RTX3090
cargo build --release --locked -p victory
```

### Launch (RTX 3090 Optimized Profile)

```powershell
$env:VICTORY_GAME_DIR = 'D:\path\to\your\title'
.\Play-VIctory-RTX3090.cmd
```

Legacy upstream launchers (`Play-VIctory.cmd` and `Play-VIctory-4GB.cmd`) are also retained for conservative troubleshooting.

### 60 FPS Smooth Motion & Frontend Integration (Optional)
- **Lossless Scaling (LSFG 3):** Create a profile targeting `target\release\victory.exe` with `AutoScale=true` (`Delay=6`), `FrameGeneration=LSFG3`, `LSFG3Mode1=FIXED`, `LSFG3Multiplier=2`, `LSFGFlowScale=80` to double ~30 native FPS to **~60 displayed FPS**.
- **[SixLauncher](https://github.com/SixLauncher/launcher):** Works natively as a GUI frontend pointing `backend.exe` to `target\release\victory.exe` and mirroring the `[env]` variables from `Play-VIctory-RTX3090.cmd`.

---

## Credits & Upstream

All core runtime, D3D12 translation, HLE, and format work originates from the upstream VIctory community:

- **[Marvisak/VIctory](https://github.com/Marvisak/VIctory)** — original loader, HLE services, D3D12 backend, and shader recompiler.
- **[DoubleGhosty/cool_fox](https://github.com/DoubleGhosty/cool_fox)** — base `cool_fox` / `cgbj` pareto-residency fork.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)** — upstream fork and PR integrations.
- **[maren-halv/VIctory-Fast](https://github.com/maren-halv/VIctory-Fast)**, **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**, **[avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX)**, **[runkmaskin/runkis-nvidia](https://github.com/runkmaskin/runkis-nvidia)**, **[DexNom/VIctory](https://github.com/DexNom/VIctory)**, **[Steenax6/VIctory-NVID](https://github.com/Steenax6/VIctory-NVID)**, **[Xeltax/VIcky](https://github.com/Xeltax/VIcky)**, **[louketa/foxhound](https://github.com/louketa/foxhound)**, **[trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA)**, and contributors.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) was studied as reference only; no XCL code is included.

---

## License

GPL-3.0-or-later. See [LICENSE](LICENSE) and [docs/asset-policy.md](docs/asset-policy.md).
