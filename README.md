# Bevy Solari: RCPG V9 Experiment (Radiance Cascades Path Guiding)

*[Leer en español](README.es.md)* · **[Full technical write-up on calinrus.com](https://calinrus.com/en/item/bevy-solari-rcpg-v9)** · [Bevy Show and Tell #26878](https://github.com/bevyengine/bevy/discussions/26878)

[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT) ![Status: Archived experiment](https://img.shields.io/badge/status-archived%20experiment-lightgrey.svg)

> **Status:** Archived experiment. **No PR opened against `bevyengine/bevy`.**
>
> **Bottom line:** The implementation is unbiased (`< 0.01%` furnace bias), race-free, within `wgpu`'s `128 MiB` buffer limit, and **byte-for-byte identical in SPIR-V when turned off**. Even so, in pure `f32` WGSL on top of Bevy Solari it loses at equal GPU time against stock `control` on general interiors (*The Modern Living Room*) and adds too much frame cost next to ReSTIR (`+5.35 ms` in `living-evening` for `-0.18%` RMSE). Leaving the code, patch, and all 180 raw Vulkan runs public here so anyone looking at RCPG for Solari has real numbers to start from.

- **Fork branch:** [`calinrus-dev/bevy@explore/solari-rcpg-v9`](https://github.com/calinrus-dev/bevy/tree/explore/solari-rcpg-v9)
- **Audited code commit:** [`7fc0f55`](https://github.com/calinrus-dev/bevy/commit/7fc0f55) (based on `bevyengine/bevy` `main` `f346067` + multi-camera pathtracer fix `#26748` `29d7319`).
- **Reference paper:** *RCPG: Real-Time Product Path Guiding Using Radiance Cascades* (Ikkala, Jääskeläinen & Mäkitalo, *ACM TOG* 2026, `10.1145/3840291`).
- **Self-contained patch:** [`solari-rcpg-v9.patch`](solari-rcpg-v9.patch) (`git apply solari-rcpg-v9.patch` on Bevy `main` + `#26748`).
- **Raw GPU benchmark data (180 Vulkan runs, RTX 3070 Ti Laptop GPU, driver `621.40`):** [`benchmarks/metrics.csv`](benchmarks/metrics.csv) · [`benchmarks/summary.json`](benchmarks/summary.json).

---

## Summary Charts and Visual Comparison

![RCPG V9 benchmark summary](benchmarks/v9_r3_benchmark_summary.png)

![RCPG V9 visual comparison](benchmarks/v9_r3_renders_comparison.png)

---

## Independent Blind Audit Verdict (4 Gates)

An independent audit evaluated commit `7fc0f55`, the SPIR-V output from `wesl 0.6.0` + `naga 30.0.2`, and all 180 Vulkan runs (`172` timed/image runs + `8` WDDM VRAM runs):

| Gate | Verdict | Evidence |
|---|---|---|
| **1. Math and unbiasedness** | **PASS** | `< 0.01%` relative luminance bias across all 4 furnace scenes (`-0.009%` to `-0.001%`), `< 0.05%` vs `control` on synthetic and *Living Room* Pathtracer scenes, `0` NaN/Inf pixels across 172 runs. |
| **2. Concurrency, memory, OFF parity** | **PASS** | `180/180` clean exits (`exit=0`), `0` Vulkan errors, `0` panics; `23/23` unit tests and `clippy -D warnings` pass; **7/7 shaders in OFF mode are byte-for-byte identical in SPIR-V** to `29d7319`; max storage buffer `31.0 MiB` (`24.2%` of the `128 MiB` limit). |
| **3. Quality and convergence** | **CONDITIONAL PASS** | Clear win on heavily occluded indirect transport (`bounce-card`: `-65.1%` dRMSE at equal spp and **`-53.7%` dRMSE at equal GPU time** vs 106 spp `control`) and improves non-ReSTIR Realtime (`bounce-card`, `glossy`, `living-overcast`, `living-evening`). Loses at equal GPU time on 5/6 Pathtracer scenes (all 3 *Living Room* views, `aperture`, `glossy`), regresses on `aperture` Realtime (`p99 +60.2%`, `dRMSE +9.5%`), and barely shifts ReSTIR (`< 1.2%`). |
| **4. GPU performance** | **FAIL** | Building the cascades only takes `0.167–0.319 ms` (`32³`) / `0.614–0.814 ms` (`64³`), but **per-pixel consumer evaluation accounts for 85–95% of total overhead**: `1.46x–3.93x` in Pathtracer, `1.29x–2.54x` in non-ReSTIR Realtime, and **`2.77x` (`3.26 -> 9.03 ms`) in `living-evening` ReSTIR**. |

---

## What V9 Implements

Shared guiding module under `crates/bevy_solari/src/guiding/` wired into both `Pathtracer` and `SolariLighting` (with/without ReSTIR and DLSS-RR `@group(3)` compatibility):

- **Sparse cascades `32³ -> 4³` (`g5`, `15.43 MiB`/camera) and `64³ -> 4³` (`g6`, `127.43 MiB`/camera):** lifetime-based active probe compaction, bottom-up propagation, and 2D indirect dispatch (`32768 x 2` at `64³` so active probes are never truncated).
- **3-parameter analytic LTC product sampling in pure `f32` WGSL:** octahedral mapping with exact Jacobian, branchless edge integration (Tauray cubic), unrolled 7-neighbor octant probe visibility selection (`0 / 50,000` mismatches vs 26-neighbor search).
- **Race-free multi-bounce build:** exact `R5` quasi-random sequence ($\phi_5 = 1.1347241384015195$), `RAY_FLAG_NONE` tracing (respects `double_sided` backfaces), C0 recursion reading `ema_lum` without an artificial floor, and split `bootstrap_c*` + `gather_c*` passes with temporal EMA and anti-zero floor `L_avg * gamma`.
- **Consumer integration:**
  - `Pathtracer`: workgroup-coherent 75/25 defensive MIS, guided bounces `0..2`, occluded NEE skip, and **albedo-driven Russian Roulette (`rr_throughput`)** (stock RR via `saturate(luminance(throughput))` algebraically cancels `p_mix` on bounce 0).
  - `SolariLighting`: workgroup-coherent 85/15 defensive MIS, World Cache termination evaluated with `brdf_pdf` instead of `p_rcpg`, `RCPG_MIN_GUIDING_ROUGHNESS = 0.07 > 0.0625` (no overlap with PSR), per-leaf stochastic `diffuse_selected`, and consistent MIS across `temporal_guided` and `spatial_and_shade_guided`.

---

## Benchmarks (RTX 3070 Ti Laptop GPU · Vulkan · `7fc0f55`)

### 1. Furnace (unbiasedness, 256 spp, `384x256`, `grid_log2=5`, `seed=0`)

| Scene | `control` Mean Y | `guided-g5` Mean Y | Y Bias | Rel. Bias | RMSE Y | Display RMSE | Steady ms (`ctrl -> g5`) | Build `c/t/g` ms (`C0`) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `furnace` | 0.58824 | 0.58819 | `-0.00005` | `-0.009%` | 0.0014 | 0.00039 | `0.492 -> 0.472` | `0.026 / 0.073 / 0.069` (`16`) |
| `furnace-tilt` | 0.82248 | 0.82243 | `-0.00004` | `-0.005%` | 0.0028 | 0.00053 | `0.251 -> 0.473` | `0.026 / 0.083 / 0.068` (`18`) |
| `furnace-shift` | 0.78569 | 0.78566 | `-0.00003` | `-0.004%` | 0.0040 | 0.00081 | `0.260 -> 0.488` | `0.026 / 0.075 / 0.069` (`16`) |
| `gradient` | 0.87954 | 0.87954 | `-0.00001` | `-0.001%` | 0.0045 | 0.00115 | `0.254 -> 0.476` | `0.027 / 0.083 / 0.069` (`18`) |

### 2. Synthetic Scenes vs 512 spp References (`384x256`, 4 interleaved seeds `0..3`)

| Scene | Variant | RMSE Y ± std | MAE Y | p99 \|dY\| | Display RMSE | Steady ms | Outcome vs base / equal time |
|---|---|---:|---:|---:|---:|---:|---|
| `bounce-card` | PT `control` (64 spp) | 0.4385 ± 0.0010 | 0.3458 | 1.2535 | 0.25387 | 0.400 | baseline |
| `bounce-card` | PT **`guided-g5` (64 spp)** | **0.2543 ± 0.0007** | **0.1826** | **0.8959** | **0.08870** | 0.664 | **`-65.1%` dRMSE** (`1.66x` ms) |
| `bounce-card` | PT `control-eq` (106 spp) | 0.3539 ± 0.0005 | 0.2789 | 0.9676 | 0.19150 | 0.307 | **`guided-g5` wins `-53.7%` dRMSE at equal time** |
| `card-rotated` | PT `control` (64 spp) | 0.4400 ± 0.0010 | 0.3469 | 1.2536 | 0.25443 | 0.309 | baseline |
| `card-rotated` | PT **`guided-g5` (64 spp)** | **0.2598 ± 0.0006** | **0.1839** | **0.9409** | **0.08788** | 0.675 | **`-65.5%` dRMSE** (`2.19x` ms) |
| `aperture` | PT `control` (64 spp) | 0.1478 ± 0.0006 | 0.1143 | 0.4691 | 0.32550 | 0.745 | baseline |
| `aperture` | PT `guided-g5` (64 spp) | 0.1292 ± 0.0003 | 0.0966 | 0.4190 | 0.25267 | 1.690 | `-22.4%` dRMSE equal spp (`2.27x` ms) |
| `aperture` | PT **`control-eq` (145 spp)** | **0.1046 ± 0.0001** | **0.0807** | **0.3081** | **0.24110** | 0.829 | `control-eq` wins `-4.6%` dRMSE |
| `glossy` | PT `control` (64 spp) | 0.0482 ± 0.0002 | 0.0320 | 0.1864 | 0.07476 | 0.570 | baseline |
| `glossy` | PT `guided-g5` (64 spp) | 0.0428 ± 0.0002 | 0.0275 | 0.1634 | 0.06434 | 2.239 | `-13.9%` dRMSE equal spp (`3.93x` ms) |
| `glossy` | PT **`control-eq` (251 spp)** | **0.0280 ± 0.0002** | **0.0197** | **0.0922** | **0.04761** | 0.698 | `control-eq` wins `-26.0%` dRMSE |
| `bounce-card` | RT `realtime` | 2.8683 ± 0.0199 | 0.8844 | 18.1131 | 0.43037 | 0.648 | baseline (`max=19.05`) |
| `bounce-card` | RT `realtime-guided-g5` | **1.4054 ± 0.0963** | **0.5990** | **3.0295** | **0.36567** | 1.006 | `-51.0%` RMSE, `-83.3%` p99 (`max=112.1`) |
| `aperture` | RT `realtime` | 0.5150 ± 0.0175 | 0.1343 | **0.6017** | **0.28754** | 0.780 | baseline (`max=9.13`) |
| `aperture` | RT `realtime-guided-g5` | **0.4164 ± 0.0641** | 0.1299 | 0.9639 | 0.31484 | 1.480 | `-19.1%` RMSE, but `p99 +60.2%`, `dRMSE +9.5%` |
| `glossy` | RT `realtime` | 0.1023 ± 0.0005 | 0.0516 | 0.4566 | 0.13220 | 0.657 | baseline (`max=3.40`) |
| `glossy` | RT **`realtime-guided-g5`** | **0.0833 ± 0.0011** | **0.0434** | **0.3293** | **0.11836** | 1.848 | **`-18.5%` RMSE, `-27.9%` p99** (`max=3.17`) |

### 3. *The Modern Living Room* (`768x512`, vs `2x512` spp References)

#### Pathtracer (64 spp, 4 seeds; `g6` and `control-eq` 2 seeds)

| Scene | Variant | RMSE Y ± std | MAE Y | p99 \|dY\| | Display RMSE | Steady ms | Build ms (`C0`) |
|---|---|---:|---:|---:|---:|---:|---|
| `living-day` | `control` (64 spp) | 2.3601 ± 1.8486 | 0.3809 | 3.3989 | 0.06593 | 3.355 | - |
| `living-day` | `guided-g5` (64 spp) | 2.3321 ± 1.3881 | 0.3831 | 3.4591 | 0.06575 | 4.892 (`1.46x`) | 0.295 (`2,604`) |
| `living-day` | `guided-g6` (64 spp) | 2.8157 ± 1.9829 | 0.3819 | 3.4311 | 0.06573 | 5.604 (`1.67x`) | 0.724 (`10,553`) |
| `living-day` | **`control-eq` (93 spp)** | 2.3635 ± 1.7777 | **0.3472** | **2.8186** | **0.06099** | 3.151 | - |
| `living-overcast` | `control` (64 spp) | 0.4994 ± 0.0906 | 0.0997 | 0.4034 | 0.05401 | 3.143 | - |
| `living-overcast` | `guided-g5` (64 spp) | 0.5708 ± 0.1066 | 0.1026 | 0.4324 | 0.05390 | 4.751 (`1.51x`) | 0.274 (`2,601`) |
| `living-overcast` | `guided-g6` (64 spp) | 0.5691 ± 0.1259 | 0.1044 | 0.4463 | 0.05418 | 5.344 (`1.70x`) | 0.728 (`10,530`) |
| `living-overcast` | **`control-eq` (97 spp)** | 0.5016 ± 0.0768 | **0.0841** | **0.3416** | **0.04475** | 3.064 | - |
| `living-evening` | `control` (64 spp) | 0.4713 ± 0.1400 | 0.1455 | 0.6663 | 0.06777 | 4.177 | - |
| `living-evening` | `guided-g5` (64 spp) | 0.5520 ± 0.2234 | 0.1447 | 0.7059 | 0.06660 | 7.435 (`1.78x`) | 0.304 (`2,611`) |
| `living-evening` | `guided-g6` (64 spp) | 0.6562 ± 0.2885 | 0.1442 | 0.7033 | 0.06645 | 8.409 (`2.01x`) | 0.814 (`10,518`) |
| `living-evening` | **`control-eq` (114 spp)** | 1.7257 ± 1.7977* | **0.1183** | **0.5108** | **0.05518** | 4.090 | - |

*\*A single firefly (`1866.6`) in `s0` inflates the linear RMSE of `control-eq` on `living-evening`; on `s1` its RMSE was `0.4546`.*

#### Realtime Solari Non-ReSTIR and ReSTIR (`64 frames`, `denoiser=none`)

| Scene | Variant | RMSE Y | MAE Y | p99 \|dY\| | Display RMSE | Steady ms | `lighting` / `wc` ms | Build ms |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `living-day` | `realtime` | 2.1209 | 0.4807 | 2.0732 | 0.13292 | 3.205 | `0.869 / 0.218` | - |
| `living-day` | `realtime-guided-g5` | 2.1295 | 0.4795 | 2.0676 | 0.13330 | 4.143 (`1.29x`) | `1.802 / 0.214` | 0.252 |
| `living-day` | `realtime-restir` | 1.0757 | 0.4489 | 2.0794 | 0.10903 | 3.741 | `1.630 / 0.218` | - |
| `living-day` | `realtime-restir-guided-g5` | 1.0803 | 0.4484 | 2.0744 | 0.10904 | 5.569 (`1.49x`) | `3.073 / 0.220` | 0.266 |
| `living-overcast` | `realtime` | 0.5898 | 0.3039 | 1.4935 | 0.17321 | 1.818 | `0.828 / 0.229` | - |
| `living-overcast` | `realtime-guided-g5` | **0.5588** | **0.2678 (-11.9%)** | 1.4969 | **0.16782** | 2.970 (`1.63x`) | `1.686 / 0.218` | 0.266 |
| `living-overcast` | `realtime-guided-g6` | **0.5529** | **0.2575 (-15.3%)** | 1.4930 | **0.16702** | 3.500 (`1.92x`) | `1.805 / 0.218` | 0.614 |
| `living-overcast` | `realtime-restir` | 0.4888 | 0.1860 | 1.1989 | 0.10487 | 2.631 | `1.506 / 0.214` | - |
| `living-overcast` | `realtime-restir-guided-g5` | 0.4853 | 0.1839 | 1.1672 | 0.10400 | 4.219 (`1.60x`) | `2.844 / 0.216` | 0.256 |
| `living-evening` | `realtime` | 0.4530 | 0.2401 | 1.2335 | 0.14849 | 2.056 | `0.961 / 0.242` | - |
| `living-evening` | `realtime-guided-g5` | **0.4269** | 0.2356 | **1.0536 (-14.6%)** | **0.14411** | 4.456 (`2.17x`) | `3.042 / 0.214` | 0.267 |
| `living-evening` | `realtime-guided-g6` | **0.4204** | **0.2293** | **1.0074 (-18.3%)** | **0.14222** | 5.219 (`2.54x`) | `3.315 / 0.215` | 0.665 |
| `living-evening` | `realtime-restir` | 0.3518 | 0.1574 | 0.7573 | 0.09807 | 3.257 | `1.939 / 0.226` | - |
| `living-evening` | `realtime-restir-guided-g5` | 0.3512 | 0.1563 | 0.7555 | 0.09785 | **9.031 (`2.77x`)** | **`7.291 / 0.227`** | 0.278 |

### 4. Memory (const-asserts + WDDM VRAM) and Dynamic Scenes

- **Per-camera buffer allocation:** `1.80 MiB` (`g4`), **`15.43 MiB`** (`g5`, largest buffer `3.75 MiB`), **`127.43 MiB`** (`g6`, largest buffer `31.00 MiB`, always `<= 128 MiB`).
- **Process local WDDM VRAM (`living-day` `768x512`):** `+0 MiB` on `guided-g5` (`597.27 MiB`) and `realtime-restir-guided-g5` (`875.27 MiB`), `+2 MiB` on `guided-g6` (`599.27 MiB`) and `realtime-guided-g5` (`615.27 MiB`), `+258 MiB` on `realtime-guided-g6` (`871.27 MiB`) due to Vulkan/NVIDIA allocator block granularity.
- **Dynamic scenes (`moving` and `camera`, 12 runs):** `0` errors, `0` NaN/Inf, Pathtracer means within `0.15%` of `control`, lower `max_y` peaks in guided ReSTIR (`3.33` vs `4.03` on `moving`; `1.92` vs `2.30` on `camera`).

---

## Key Takeaways (Why I Stopped Here)

1. **Throughput-driven Russian Roulette cancels path guiding:** in `pathtracer.wesl`, terminating rays with `rr = saturate(luminance(throughput))` on guided bounces kills high-`p_mix` rays proportionally and collapses the bounce-0 estimator back to unguided BRDF weighting (`p_mix * brdf / p_mix = brdf`). Tracking reflectance separately (`rr_throughput`) restores guiding gains without introducing bias or extra ray depth.
2. **The bottleneck in Bevy/`wgpu` is per-pixel `f32` traversal, not cascade construction:** cascade building is cheap (`~0.27 ms`), but without `f16vec2` SIMD or `textureGather` over `texture_2d_array`, evaluating 7 LTC quads in `f32` (`+1.2–2.9 ms` in PT, `+4.3–5.3 ms` in ReSTIR) outweighs the `0.2%–1.7%` equal-spp improvement on interiors already covered by NEE + World Cache + ReSTIR.
3. **What a V10 revisit would need:** `shader-f16` + `textureGather`, midpoint evaluation on coarse cascades (`c >= 2`), and keeping ReSTIR bounce 0 unguided (applying guiding only to secondary bounces or `world_cache_update`).

---

## Notes and License

- **Scene credit:** *The Modern Living Room* by Wig42 (Tungsten conversion by Benedikt Bitterli, CC BY 3.0), adapted for Bevy Solari.
- **License:** Dual MIT / Apache-2.0, matching Bevy.
- **AI Disclosure:** Used Gemini 4 Neon to assist with shader iteration, benchmark automation, and independent auditing; all numbers come from local Vulkan runs on an RTX 3070 Ti Laptop GPU and the raw files are published unfiltered under [`benchmarks/`](benchmarks/).
