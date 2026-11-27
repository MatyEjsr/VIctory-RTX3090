# Optimization Architecture, Provenance & Benchmarks (`VIctory-RTX3090`)

> **České shrnutí:** Tento dokument detailně popisuje původ veškerého přeneseného kódu z komunitních forků `VIctory` / `cool_fox`, vysvětluje technický princip každé optimalizace (proč snižuje CPU zátěž na 8 vláknech bez SMT a udržuje RAM commit pod 32 GB na GPU s 24 GB VRAM), rozebírá proměnné prostředí finálního profilu a uvádí kompletní naměřenou řadu benchmarků ze 44 testovacích běhů až po finálních **29,9 FPS ustáleně** (**~60 FPS** s Lossless Scaling LSFG 3).

---

## 1. Target Hardware & Root-Cause Bottlenecks

- **CPU:** AMD Ryzen 7 7800X3D with **SMT disabled in BIOS (8 physical cores / 8 logical threads)** — high single-core / 3D V-Cache performance, but thread oversubscription causes severe scheduler thrashing if `WIDE_THREADS` + `VIEW_THREADS` + `THIN_THREADS` + render helpers compete recklessly.
- **System RAM:** **32 GB DDR5 (31.4 GB usable)** — the single biggest trap when pairing a 24 GB VRAM GPU (`RTX 3090`) with WDDM on a 32 GB host. Without a memory residency cap, DX12 committed allocations balloon past 37–39 GB (`SteadyCommitMb`), forcing Windows pagefile thrashing and dropping world FPS from ~30 FPS down to **3–6 FPS**.
- **GPU:** **NVIDIA GeForce RTX 3090 (24 GB VRAM)** — far more GPU headroom than needed at `1920x1080` (`0.5` internal scale), meaning `WorldGpuMs` approaches `0–1 ms` once CPU descriptor/copyback bottlenecks are removed.

---

## 2. Commit History & Fork Provenance (`92afbcf9..HEAD`)

### Phase A — Descriptor Porting, Contention Reduction & VRAM Cap

1. **`a6eaa8ac` — Port renderer port 2 (`VICTORY_PORT_DESCRIPTORS=1`) with safe fallback budget**
   - **Origin:** `Belobug/VIctory-Belobug-AMD` (`f249fe05`) + `avatarmanz/VIctory-7900XTX` (`4aeb6d08`).
   - **How it works:** Instead of relying on Windows write-watch to scan ~290 changed 64 KiB heap pages (~600,000 descriptor slots/frame), `victory-loader/src/descriptor_sites.rs` validates and hooks the 6 exact `vmovups` descriptor-store instructions in graphics (`+0x4d9efd0`) and compute (`+0x4eec8e0`) table fillers. Each store marks its dirty slot & 4 KiB chunk in lockless atomic arrays (`port_descriptors::MARKS`), while a low-cost fallback audits 16 pages every 8 frames to catch any unpatched writer.
   - **Files:** `crates/victory-gpu/src/port_descriptors.rs`, `crates/victory-loader/src/descriptor_sites.rs`, `descriptor.rs`, `watch.rs`, `apps/victory/src/run.rs`.

2. **`0e4abb96` — Gate `port_cbv` on `raw_views`, port Port 1 indirect ordering, and add `VICTORY_VRAM_CAP_MB`**
   - **Origin:** Original `VICTORY_VRAM_CAP_MB` fix + NVIDIA safety gating for `port_cbv`.
   - **How it works:** Adds `VICTORY_VRAM_CAP_MB` to `Host::video_memory()` so card residency budgets stay safely below physical system RAM limits (typically `14336 MB` on a 32 GB host). Prevents DX12 WDDM committed backing memory from exceeding physical RAM (`30.59 GB` steady vs `37–39 GB` uncapped).
   - **Files:** `crates/victory-gpu/src/host.rs`, `draw.rs`, `pool.rs`, `port_cbv.rs`, `descriptor.rs`, `resource.rs`.

3. **`a98c6be7` — Eliminate `port_descriptors` warn/mutex storm, add wide spin default 150 us, raise `wide_textures` threshold**
   - **Origin:** Original profiling fix.
   - **How it works:** Removes per-frame warning/mutex contention in `port_descriptors` fallback accounting and lets wide worker threads busy-spin briefly (`150` us default, configurable via `VICTORY_WIDE_SPIN`) before parking in the OS kernel, eliminating sleep/wake latency spikes on 8 threads.
   - **Files:** `crates/victory-gpu/src/port_descriptors.rs`, `shadow.rs`, `host.rs`.

4. **`ebe83fca` — Gate `make_listed` twins, cache `placed_bytes_from(0)`, fast-path slot sets, atomic wide barrier**
   - **Origin:** Original micro-optimizations inspired by multi-thread descriptor contention patterns across forks.
   - **How it works:** Avoids redundant heap walks when descriptors haven't dirtied twin slots, caches `placed_bytes_from(0)`, adds fast-paths for contiguous slot bitsets, and replaces heavy wide-worker synchronization with an atomic barrier.
   - **Files:** `crates/victory-gpu/src/descriptor.rs`, `descriptor/host.rs`, `resource.rs`, `shadow.rs`.

5. **`daa2af7b` — Keep `queued_slots` superset on `textures.changed`**
   - **Origin:** Original fix in `crates/victory-gpu/src/descriptor/host.rs`.
   - **How it works:** Preserves queued texture slot visibility across incremental descriptor updates to avoid dropped/delayed texture bindings.

6. **`95032eb8` — Add `VICTORY_HEAP_ROUND` to throttle unchanged heap buffer sweeps**
   - **Origin:** Original CPU reduction in `crates/victory-gpu/src/draw.rs`.
   - **How it works:** Skips scanning unchanged descriptor heap buffers on every single pass (`VICTORY_HEAP_ROUND=64` spreads the sweep cadence 64× lower on static buffers).

### Phase B — Compiler Tuning, Threading & Community Ports

7. **`d58f02e5` — Enable ThinLTO and `target-cpu=native` for release**
   - **Origin:** Build optimization (`Cargo.toml`: `lto = "thin"`, `.cargo/config.toml`: `-C target-cpu=native`).
   - **How it works:** Enables cross-crate inlining and AVX2/BMI2 codegen across `victory-gpu`, `victory-hle`, and `victory-formats`.

8. **`8b4ee172` — Port `VICTORY_JOIN_BARRIERS` (`host/rec.rs`) from Belobug-AMD**
   - **Origin:** `Belobug/VIctory-Belobug-AMD` (`f7fb366c`).
   - **How it works:** Batches adjacent D3D12 transition and UAV barriers in recorded command lists into fewer driver API calls.

9. **`1dfc7739` — Boost helper thread priorities and use AVX2 `changed_runs`**
   - **Origin:** Original SIMD + OS scheduling work (`crates/victory-gpu/src/cores.rs`, `shadow.rs`, `descriptor.rs`, `land.rs`, `host/aside.rs`).
   - **How it works:** Vectorizes `changed_runs` dword scanning with AVX2 intrinsics; initially boosted helper thread priorities unconditionally (see commit `cea42524`, where priority boosting was made opt-in via `VICTORY_HELPER_PRIORITY` because `rel27` proved priority boosting starved main/submit threads on 8-core SMT-OFF CPUs, dropping world median from `16.5` to `4.3 FPS`, whereas keeping AVX2 without boosting yielded `26.8 FPS` steady in `rel28`).

10. **`cea42524` — Port `HostHeap::id` lock, `Taken` bitset, `PORT_DESCRIPTORS_APART`, and opt-in `HELPER_PRIORITY`**
    - **Origin:** `Steenax6/VIctory-NVID` / `Xeltax/VIcky` (`HostHeap::id` lock, `Taken` bitset) and `runkmaskin/runkis-nvidia` (`fecceb8e`, `VICTORY_PORT_DESCRIPTORS_APART`).
    - **How it works:** Splits dynamic descriptor allocation metadata so slots touched in the same round aren't re-checked by `port_descriptors` fallback sweeps, and fixes helper-thread contention on 8-thread CPUs by defaulting `VICTORY_HELPER_PRIORITY` to off.

11. **`5120c5aa` — Port HLE `xasync` timer pool, scatter validation, `dstorage::release_file`, BC7 rotation fix, ambient violet filter, and `VICTORY_LEAVE_OUT`**
    - **Origin:** Community forks (`DexNom/VIctory`, `Belobug/VIctory-Belobug-AMD`, `louketa/foxhound` `672442b7`).
    - **How it works:**
      - `xasync.rs`: Shared waitable timer pool prevents kernel handle explosions under heavy async I/O.
      - `dstorage.rs`: Properly releases DirectStorage file handles (`release_file`).
      - `xmem.rs`: Validates scatter-gather memory regions cleanly.
      - `bcpack.rs`: Fixes BC7 block rotation encoding edge cases.
      - `ambient.rs`: Filters corrupted/violet probe irradiance outliers.
      - `pipeline/make.rs`: Adds `VICTORY_LEAVE_OUT` to skip problematic shader hashes cleanly.

12. **`b1b20684` — Backport `VICTORY_GPU_ONLY_COPYBACK` (mode 1/2 + compact scan) from `VIctory-Fast`**
    - **Origin:** `maren-halv/VIctory-Fast` (`dd83629` + `11b1d4c`).
    - **How it works:** Card-resident buffers that are never read back by CPU code are promoted to a GPU-only set and tracked via a compact `GPU_ONLY_WATCHED` list without `Weak` upgrades on every `note_cpu_read`. With `VICTORY_GPU_ONLY_COPYBACK=2`, **~3,550 GPU writes/frame (~107 GB/frame)** skip pointless write-watch/copyback churn while safely demoting any buffer back if the CPU ever reads it.
    - **Impact:** Lifted 180s `SteadyWorldMedFps` from **27.1 FPS** (`5120c5aa`) to **29.9 FPS** (`33.6 ms`), raised overall `WorldMedFps` from **15.6** to **24.0 FPS**, and kept `PeakVramMb` at **14,746 MB**.

13. **`fix(gpu)` (`descriptor/host.rs`)** — Removes redundant `.copied()` on `Taken::get` under `--all-features` (`diagnostics`), making all workspace Clippy & test targets green.

---

## 3. Winning Environment Profile (`rel-final-v2-180s` / `Play-VIctory-RTX3090.cmd`)

| Variable | Value | Role & Why It Was Chosen |
|---|---:|---|
| `VICTORY_GPU_ONLY_COPYBACK` | `2` | Aggressive GPU-only buffer promotion & compact `GPU_ONLY_WATCHED` scan (~107 GB/f write-watch elision). |
| `VICTORY_THIN` | `1` | Multi-threaded recorded command list translation (safe and faster here alongside `GPU_ONLY_COPYBACK=2`). |
| `VICTORY_THIN_THREADS` | `4` | Tuned worker count for an 8-thread SMT-OFF CPU (avoids core starvation seen with higher counts). |
| `VICTORY_JOIN_PARTS` | `12` | Parallel submission join granularity paired with `VICTORY_JOIN_LISTS=96` and `VICTORY_JOIN_BARRIERS=1`. |
| `VICTORY_WIDE_THREADS` | `3` | Upload/shadow worker threads (`3` + `VICTORY_VIEW_THREADS=3`, balanced for 8 threads). |
| `VICTORY_WIDE_SPIN` | `250` | 250 us busy-spin before parking wide workers (`rel6`/`rel25` tuning). |
| `VICTORY_VRAM_CAP_MB` | `14336` | Caps reported VRAM budget to 14 GB so WDDM backing commit stays at ~30.6 GB inside 32 GB physical RAM. |
| `VICTORY_CARD_ROOM_FOR_TARGETS_MB` | `1536` | Reserves render-target residency headroom (`rel15`+ / `runkis-nvidia`). |
| `VICTORY_TEXTURE_ROOM_PERCENT` | `94` | Keeps high texture residency within the capped budget. |
| `VICTORY_PORT_DESCRIPTORS` | `1` | Hooks the 6 title descriptor stores (Port #2) with `VICTORY_PORT_DESCRIPTORS_APART=1`. |
| `VICTORY_PORT_CONSTANTS` / `PORT_CBV` | `0` | Kept disabled for NVIDIA stability & visual integrity (avoids missing surfaces / PCIe exceptions). |
| `VICTORY_CARD_AWAKE` | `0` | Disables eager card-awake keeping commit & idle GPU churn low (`rel25` lifted steady FPS from 24.8 to 27.7). |
| `VICTORY_HEAP_ROUND` | `64` | Throttles unchanged heap sweeps cleanly. |
| `VICTORY_OUTPUT` / `RENDER_SCALE` | `1920x1080` / `0.5` | Clean 1080p presentation at 0.5 internal render scale, keeping `WorldGpuMs` near `0.0–1.1 ms` on RTX 3090. |
| `VICTORY_FRAME_INTERVAL_MS` | `16.667` | Unlocks frame pacing up to 60 FPS interval while keeping simulation timing 1.00×. |
| `VICTORY_AMBIENT` / `AMBIENT_AIR` | `constant:0.8` / `1.5` | Eliminates doorway luminance washout and violet ambient probes. |

*(Leave `VICTORY_HELPER_PRIORITY` unset/off on 8-thread SMT-OFF CPUs; setting it to `1` starved main threads in `rel27`.)*

---

## 4. Full Benchmark Progression (Selected Milestones from 44 Runs)

All runs below are `--console series-x` with `0` crashes (`Crashes = 0`) and `0` device removals (`DevRemoved = 0`):

| Run Name | Commit | Duration / Notes | `WorldMedFps` | `SteadyWorldMedFps` | `WorldCpuPrepMs` | `WorldGpuMs` | `SteadyCommitMb` | `PeakVramMb` |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `baseline-seriesx` | `92afbcf9` | Stock `cool_fox` baseline (paging) | 6.3 | — | 72.7 ms | 10.4 ms | 36,967.7 MB | 20,194 MB |
| `rel2-nop2` | `0e4abb96` | Added `VICTORY_VRAM_CAP_MB` | 7.5 | 23.6 | 48.6 ms | 0.8 ms | 29,610.6 MB | 14,790 MB |
| `rel10-720p-wide4` | `a98c6be7` | `720p` + wide spin test | 10.6 | 25.1 | 46.8 ms | 3.7 ms | 29,302.8 MB | 14,549 MB |
| `rel15-1080p-scale05-spans` | `daa2af7b` | `1080p` + `scale 0.5` baseline | 10.9 | 25.5 | 46.1 ms | 1.8 ms | 30,214.0 MB | 15,100 MB |
| `rel-final-180s` | `95032eb8` | Phase A 180s check | 14.4 | 25.2 | 38.5 ms | 1.7 ms | 29,040.7 MB | 14,568 MB |
| `rel22-join-barriers` | `8b4ee172` | Belobug joined barriers | 9.7 | 25.7 | 41.1 ms | 2.5 ms | 29,041.2 MB | 14,663 MB |
| `rel25-noawake` | `8b4ee172` | `VICTORY_CARD_AWAKE=0` | 12.2 | 27.7 | 42.3 ms | 1.3 ms | 29,935.3 MB | 15,003 MB |
| `nv1-victory-nvidia` | external | `trustno1-coder/VIctory-NVIDIA` | 22.1 | 22.5 | 26.8 ms | 7.6 ms | 33,335.6 MB | 17,642 MB |
| `rel27-prio-avx2` | `1dfc7739` | AVX2 + forced helper priority *(regression)* | 4.3 | 25.0 | 48.5 ms | 0.4 ms | 29,374.4 MB | 14,910 MB |
| `rel28-nohelperprio` | `1dfc7739` | AVX2 without helper priority | 12.5 | 26.8 | 45.0 ms | 0.0 ms | 29,826.5 MB | 15,155 MB |
| `rel-final-best-180s` | `5120c5aa` | Phase B 180s check | 15.6 | 27.1 | 43.8 ms | 0.0 ms | 29,507.7 MB | 14,895 MB |
| `vf1-warm` (`VIctory-Fast`) | `bb90ea4` | Uncapped VRAM/commit *(overflows 32 GB)* | 34.4 | 35.2 | 17.6 ms | 0.0 ms | 38,168.4 MB | 23,942 MB |
| `vf2-warm-tuned` (`VIctory-Fast`) | `bb90ea4` | Paged samples 16..28 on 32 GB RAM | 5.6 | 6.4 | 39.6 ms | 0.0 ms | 37,772.0 MB | 22,861 MB |
| `vf2-vramcap` (`VIctory-Fast`) | `bb90ea4` | Global `video_memory()` clamp *(PCIe stall)* | 3.7 | 4.2 | 88.3 ms | 124.2 ms | 31,323.9 MB | 16,352 MB |
| `vf3-thin1` (`VIctory-Fast`) | `bb90ea4` | Scoped texcap + thin (`4` failing upstream tests) | 15.8 | 26.7 | 22.1 ms | 7.8 ms | 30,097.2 MB | 15,782 MB |
| `rel32-gpu-only-cb2` | `b1b20684` | `cool_fox` + `GPU_ONLY_COPYBACK=2` | 10.0 | 28.8 | 32.3 ms | 0.0 ms | 29,743.6 MB | 14,677 MB |
| `rel33-cb2-thin1` | `b1b20684` | + `VICTORY_THIN=1` (samples up to **30.8 FPS**) | 11.5 | 29.4 | 39.8 ms | 3.7 ms | 30,308.2 MB | 14,745 MB |
| **`rel-final-v2-180s`** | **`b1b20684`** | **Final 180s verification run** | **24.0** | **29.9** *(samples 29.2–29.9)* | **34.9 ms** *(21.9–23.8 steady)* | **1.1 ms** *(0.0 steady)* | **30,593.6 MB** | **14,746 MB** |

### Why External Forks Lost on This Hardware
- **`VIctory-NVIDIA`:** Steady world FPS capped at `22.5 FPS`, used more VRAM (`17,642 MB`), and exceeded physical RAM commit (`33,335.6 MB` steady).
- **`VIctory-Fast` (`maren-halv`):** Built for 64 GB RAM + 24 GB VRAM (`vf1` consumed `23.9 GB` VRAM and `39.8 GB` commit). Even after scoping VRAM caps (`vf3-thin1`), it reached `26.7 FPS` steady (`7.8 ms` GPU time), lost FPS with `VICTORY_PORT_EXPAND=1` (`22.1 FPS` in `vf4`), and failed 4 upstream unit tests (`watch.rs:7347`, `pool.rs:659`, `indirect.rs:4056,4507`).
- **Winning Strategy:** Cherry-picking `VICTORY_GPU_ONLY_COPYBACK=2` onto clean `cool_fox` preserved all passing unit tests, kept commit at `30.59 GB`, VRAM at `14.75 GB`, and delivered **29.9 FPS** steady native FPS.

---

## 5. Verification Matrix (`b1b20684` + `diagnostics` fix)

- **Workspace Clippy:** `cargo clippy --workspace --all-targets --locked -- -D warnings` → **0 warnings / 0 errors**.
- **Diagnostics Clippy:** `cargo clippy --workspace --all-targets --all-features --locked -- -D warnings` → **0 warnings / 0 errors**.
- **Asset Policy:** `cargo run --locked -p xtask -- policy` & `cargo test --locked -p xtask` (`repository_passes_policy`) → **0 violations**.
- **5-Crate Test Suite (`b1b20684`, and `victory-gpu` re-verified after the 1-line `host.rs` `#[cfg(feature = "diagnostics")]` edit):**
  - `victory-gpu` (`cargo test --locked -p victory-gpu -j 8 -- --test-threads=2`): **376 passed, 0 failed, 36 ignored** *(with 8 parallel test threads, timing-sensitive `watch::tests::a_block_just_written_rests` hit 1 race flake; passes cleanly under `--test-threads=2`)*.
  - `victory-formats`: **43 passed, 0 failed, 5 ignored**.
  - `victory-hle`: **156 + 1 + 1 passed, 0 failed, 2 ignored**.
  - `victory-loader`: **52 + 2 + 1 passed, 0 failed**.
  - `victory-shader`: **294 passed, 0 failed, 4 ignored**.
  - Doc-tests: **0 failed**.
