# Bevy Solari · Experimento RCPG V9 (Path Guiding con Radiance Cascades)

*[Read in English](README.md)* · **[Análisis técnico completo en calinrus.com](https://calinrus.com/es/item/bevy-solari-rcpg-v9)** · [Discusión en Bevy (#26878)](https://github.com/bevyengine/bevy/discussions/26878)

[![Licencia: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT) ![Estado: Experimento archivado](https://img.shields.io/badge/status-archived%20experiment-lightgrey.svg)

> **Estado:** Experimento cerrado y archivado — **no se abre PR a `bevyengine/bevy`**.  
> **Conclusión directa:** La implementación es matemáticamente insesgada (`< 0,01 %` en furnace), libre de carreras de datos, segura bajo el límite de `128 MiB` de `wgpu` y **100 % idéntica byte a byte en SPIR-V cuando está desactivada**. Sin embargo, en WGSL `f32` puro sobre Bevy Solari pierde a igual tiempo GPU frente a `control` en interiores generales (*The Modern Living Room*) y resulta redundante/costosa combinada con ReSTIR (`+5,35 ms` en `living-evening` por `-0,18 %` de RMSE). Se publica aquí como experimento documentado con el código, el parche y todos los benchmarks crudos sin filtrar.

- **Rama experimental en el fork de Bevy:** [`calinrus-dev/bevy@explore/solari-rcpg-v9`](https://github.com/calinrus-dev/bevy/tree/explore/solari-rcpg-v9)
- **Commit auditado:** [`7fc0f55`](https://github.com/calinrus-dev/bevy/commit/7fc0f55) (sobre `bevyengine/bevy` `main` `f346067` + PR multicámara `#26748` `29d7319`).
- **Paper de referencia:** *RCPG: Real-Time Product Path Guiding Using Radiance Cascades* (Ikkala, Jääskeläinen & Mäkitalo, *ACM TOG* 2026, `10.1145/3840291`).
- **Parche completo:** [`solari-rcpg-v9.patch`](solari-rcpg-v9.patch) (`git apply solari-rcpg-v9.patch` sobre Bevy `main` + `#26748`).
- **Datos crudos de las 180 ejecuciones GPU (RTX 3070 Ti Laptop, Vulkan, driver `621.40`):** [`benchmarks/metrics.csv`](benchmarks/metrics.csv) · [`benchmarks/summary.json`](benchmarks/summary.json).

---

## Resumen gráfico y comparativa visual

![Resumen de benchmarks RCPG V9](benchmarks/v9_r3_benchmark_summary.png)

![Comparativa visual RCPG V9](benchmarks/v9_r3_renders_comparison.png)

---

## Veredicto de auditoría ciega independiente (4 Puertas)

Una auditoría adversarial independiente evaluó el commit `7fc0f55`, el SPIR-V generado por `wesl 0.6.0` + `naga 30.0.2` y las 180 corridas Vulkan (`172` medidas + `8` de VRAM WDDM):

| Puerta | Resultado | Evidencia |
|---|---|---|
| **1 · Matemáticas e insesgamiento** | **PASS** | Sesgo `< 0,01 %` en las 4 escenas furnace (`-0,009 %` a `-0,001 %`), `< 0,05 %` frente a `control` en Pathtracer sintético y *Living Room*, `0` píxeles/canales NaN o Inf en 172 corridas. |
| **2 · Concurrencia, memoria y paridad OFF** | **PASS** | `180/180` salidas con `exit=0`, `0` errores Vulkan, `0` panics; `23/23` tests unitarios y `clippy -D warnings` limpios; **7/7 shaders en modo OFF idénticos byte a byte en SPIR-V** a `29d7319`; buffers `<= 31,0 MiB` (`24,2 %` del límite de `128 MiB`). |
| **3 · Calidad y convergencia** | **CONDITIONAL PASS** | Gana con claridad en transporte indirecto muy ocluido (`bounce-card`: `-65,1 %` dRMSE a igual spp y **`-53,7 %` dRMSE en igual tiempo GPU** frente a `control` a 106 spp) y mejora Realtime no-ReSTIR (`bounce-card`, `glossy`, `living-overcast`, `living-evening`); **pierde en igual tiempo GPU en 5/6 escenas de Pathtracer** (las 3 *Living Room*, `aperture` y `glossy`), regresa en `aperture` Realtime (`p99 +60,2 %`, `dRMSE +9,5 %`) y apenas mueve ReSTIR (`< 1,2 %`). |
| **4 · Rendimiento GPU** | **FAIL** | Construir las cascadas cuesta solo `0,167–0,319 ms` (`32³`) / `0,614–0,814 ms` (`64³`), pero **la evaluación por píxel en el consumidor supone el 85–95 % del sobrecoste**: `1,46×–3,93×` en Pathtracer, `1,29×–2,54×` en Realtime no-ReSTIR y **`2,77×` (`3,26 → 9,03 ms`) en `living-evening` ReSTIR**. |

---

## Qué implementa V9

Módulo compartido en `crates/bevy_solari/src/guiding/` integrado tanto en `Pathtracer` como en `SolariLighting` (con y sin ReSTIR y soporte DLSS-RR `@group(3)`):

- **Cascadas dispersas `32³ → 4³` (`g5`, `15,43 MiB`/cámara) y `64³ → 4³` (`g6`, `127,43 MiB`/cámara):** compactación activa por vida + propagación bottom-up + dispatch indirecto 2D (`32768 × 2` en `64³`, sin recortar sondas).
- **Muestreo de producto LTC analítico de 3 parámetros en WGSL `f32` puro:** mapeo octaédrico con Jacobiano exacto, integración sin ramas de aristas (cúbico de Tauray), selección de sonda visible desenrollada de 7 vecinos por octante (`0 / 50 000` discrepancias vs búsqueda de 26 vecinos).
- **Construcción sin carreras y multi-rebote:** secuencia cuasialeatoria `R5` exacta ($\phi_5 = 1.1347241384015195$), trazado con `RAY_FLAG_NONE` (respeta backfaces `double_sided`), recursión C0 leyendo `ema_lum` sin piso artificial, y dos pases disjuntos `bootstrap_c*` + `gather_c*` con EMA temporal y piso anti-cero `L_avg · gamma`.
- **Consumidores blindados:**
  - En `Pathtracer`: MIS defensivo 75/25 coherente por workgroup, rebotes guiados `0..2`, salto de NEE ocluido, y **Ruleta Rusa guiada por albedo (`rr_throughput`)** — durante las pruebas se detectó que la Ruleta Rusa de stock (`rr = saturate(luminance(throughput))`) cancelaba algebraicamente `p_mix` en el rebote 0 (`p_mix · brdf / p_mix = brdf`).
  - En `SolariLighting`: MIS defensivo 85/15 coherente por workgroup, terminación de World Cache evaluada con `brdf_pdf` (en vez de `p_rcpg`), `RCPG_MIN_GUIDING_ROUGHNESS = 0.07 > 0.0625` (sin solapar PSR), `diffuse_selected` estocástico por hoja y MIS consistente en `temporal_guided` y `spatial_and_shade_guided`.

---

## Benchmarks transparentes (RTX 3070 Ti Laptop · Vulkan · `7fc0f55`)

### 1. Furnace (insesgamiento, 256 spp, `384×256`, `grid_log2=5`, `seed=0`)

| Escena | `control` Mean Y | `guided-g5` Mean Y | Sesgo Y | Sesgo Rel. | RMSE Y | Display RMSE | Steady ms (`ctrl -> g5`) | Build `c/t/g` ms (`C0`) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `furnace` | 0.58824 | 0.58819 | `-0.00005` | `-0.009 %` | 0.0014 | 0.00039 | `0.492 -> 0.472` | `0.026 / 0.073 / 0.069` (`16`) |
| `furnace-tilt` | 0.82248 | 0.82243 | `-0.00004` | `-0.005 %` | 0.0028 | 0.00053 | `0.251 -> 0.473` | `0.026 / 0.083 / 0.068` (`18`) |
| `furnace-shift` | 0.78569 | 0.78566 | `-0.00003` | `-0.004 %` | 0.0040 | 0.00081 | `0.260 -> 0.488` | `0.026 / 0.075 / 0.069` (`16`) |
| `gradient` | 0.87954 | 0.87954 | `-0.00001` | `-0.001 %` | 0.0045 | 0.00115 | `0.254 -> 0.476` | `0.027 / 0.083 / 0.069` (`18`) |

### 2. Escenas sintéticas vs referencias convergidas de 512 spp (`384×256`, 4 semillas intercaladas `0..3`)

| Escena | Variante | RMSE Y ± std | MAE Y | p99 \|dY\| | Display RMSE | Steady ms | Resultado vs base / igual tiempo |
|---|---|---:|---:|---:|---:|---:|---|
| `bounce-card` | PT `control` (64 spp) | 0.4385 ± 0.0010 | 0.3458 | 1.2535 | 0.25387 | 0.400 | base |
| `bounce-card` | PT **`guided-g5` (64 spp)** | **0.2543 ± 0.0007** | **0.1826** | **0.8959** | **0.08870** | 0.664 | **`-65,1 %` dRMSE** (`1,66×` ms) |
| `bounce-card` | PT `control-eq` (106 spp) | 0.3539 ± 0.0005 | 0.2789 | 0.9676 | 0.19150 | 0.307 | **`guided-g5` gana `-53,7 %` dRMSE en igual tiempo** |
| `card-rotated` | PT `control` (64 spp) | 0.4400 ± 0.0010 | 0.3469 | 1.2536 | 0.25443 | 0.309 | base |
| `card-rotated` | PT **`guided-g5` (64 spp)** | **0.2598 ± 0.0006** | **0.1839** | **0.9409** | **0.08788** | 0.675 | **`-65,5 %` dRMSE** (`2,19×` ms) |
| `aperture` | PT `control` (64 spp) | 0.1478 ± 0.0006 | 0.1143 | 0.4691 | 0.32550 | 0.745 | base |
| `aperture` | PT `guided-g5` (64 spp) | 0.1292 ± 0.0003 | 0.0966 | 0.4190 | 0.25267 | 1.690 | `-22,4 %` dRMSE igual spp (`2,27×` ms) |
| `aperture` | PT **`control-eq` (145 spp)** | **0.1046 ± 0.0001** | **0.0807** | **0.3081** | **0.24110** | 0.829 | `control-eq` gana `-4,6 %` dRMSE |
| `glossy` | PT `control` (64 spp) | 0.0482 ± 0.0002 | 0.0320 | 0.1864 | 0.07476 | 0.570 | base |
| `glossy` | PT `guided-g5` (64 spp) | 0.0428 ± 0.0002 | 0.0275 | 0.1634 | 0.06434 | 2.239 | `-13,9 %` dRMSE igual spp (`3,93×` ms) |
| `glossy` | PT **`control-eq` (251 spp)** | **0.0280 ± 0.0002** | **0.0197** | **0.0922** | **0.04761** | 0.698 | `control-eq` gana `-26,0 %` dRMSE |
| `bounce-card` | RT `realtime` | 2.8683 ± 0.0199 | 0.8844 | 18.1131 | 0.43037 | 0.648 | base (`max=19,05`) |
| `bounce-card` | RT `realtime-guided-g5` | **1.4054 ± 0.0963** | **0.5990** | **3.0295** | **0.36567** | 1.006 | `-51,0 %` RMSE, `-83,3 %` p99 (`max=112,1`) |
| `aperture` | RT `realtime` | 0.5150 ± 0.0175 | 0.1343 | **0.6017** | **0.28754** | 0.780 | base (`max=9,13`) |
| `aperture` | RT `realtime-guided-g5` | **0.4164 ± 0.0641** | 0.1299 | 0.9639 | 0.31484 | 1.480 | `-19,1 %` RMSE, pero `p99 +60,2 %`, `dRMSE +9,5 %` |
| `glossy` | RT `realtime` | 0.1023 ± 0.0005 | 0.0516 | 0.4566 | 0.13220 | 0.657 | base (`max=3,40`) |
| `glossy` | RT **`realtime-guided-g5`** | **0.0833 ± 0.0011** | **0.0434** | **0.3293** | **0.11836** | 1.848 | **`-18,5 %` RMSE, `-27,9 %` p99** (`max=3,17`) |

### 3. *The Modern Living Room* (`768×512`, vs referencias `2×512` spp)

#### Pathtracer (64 spp, 4 semillas; `g6` y `control-eq` 2 semillas)

| Escena | Variante | RMSE Y ± std | MAE Y | p99 \|dY\| | Display RMSE | Steady ms | Build ms (`C0`) |
|---|---|---:|---:|---:|---:|---:|---|
| `living-day` | `control` (64 spp) | 2.3601 ± 1.8486 | 0.3809 | 3.3989 | 0.06593 | 3.355 | — |
| `living-day` | `guided-g5` (64 spp) | 2.3321 ± 1.3881 | 0.3831 | 3.4591 | 0.06575 | 4.892 (`1,46×`) | 0.295 (`2 604`) |
| `living-day` | `guided-g6` (64 spp) | 2.8157 ± 1.9829 | 0.3819 | 3.4311 | 0.06573 | 5.604 (`1,67×`) | 0.724 (`10 553`) |
| `living-day` | **`control-eq` (93 spp)** | 2.3635 ± 1.7777 | **0.3472** | **2.8186** | **0.06099** | 3.151 | — |
| `living-overcast` | `control` (64 spp) | 0.4994 ± 0.0906 | 0.0997 | 0.4034 | 0.05401 | 3.143 | — |
| `living-overcast` | `guided-g5` (64 spp) | 0.5708 ± 0.1066 | 0.1026 | 0.4324 | 0.05390 | 4.751 (`1,51×`) | 0.274 (`2 601`) |
| `living-overcast` | `guided-g6` (64 spp) | 0.5691 ± 0.1259 | 0.1044 | 0.4463 | 0.05418 | 5.344 (`1,70×`) | 0.728 (`10 530`) |
| `living-overcast` | **`control-eq` (97 spp)** | 0.5016 ± 0.0768 | **0.0841** | **0.3416** | **0.04475** | 3.064 | — |
| `living-evening` | `control` (64 spp) | 0.4713 ± 0.1400 | 0.1455 | 0.6663 | 0.06777 | 4.177 | — |
| `living-evening` | `guided-g5` (64 spp) | 0.5520 ± 0.2234 | 0.1447 | 0.7059 | 0.06660 | 7.435 (`1,78×`) | 0.304 (`2 611`) |
| `living-evening` | `guided-g6` (64 spp) | 0.6562 ± 0.2885 | 0.1442 | 0.7033 | 0.06645 | 8.409 (`2,01×`) | 0.814 (`10 518`) |
| `living-evening` | **`control-eq` (114 spp)** | 1.7257 ± 1.7977* | **0.1183** | **0.5108** | **0.05518** | 4.090 | — |

*\*Un único firefly (`1866,6`) en `s0` eleva el RMSE lineal de `control-eq` en `living-evening`; en `s1` su RMSE fue `0,4546`.*

#### Realtime Solari No-ReSTIR y ReSTIR (`64 frames`, `denoiser=none`)

| Escena | Variante | RMSE Y | MAE Y | p99 \|dY\| | Display RMSE | Steady ms | `lighting` / `wc` ms | Build ms |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `living-day` | `realtime` | 2.1209 | 0.4807 | 2.0732 | 0.13292 | 3.205 | `0.869 / 0.218` | — |
| `living-day` | `realtime-guided-g5` | 2.1295 | 0.4795 | 2.0676 | 0.13330 | 4.143 (`1,29×`) | `1.802 / 0.214` | 0.252 |
| `living-day` | `realtime-restir` | 1.0757 | 0.4489 | 2.0794 | 0.10903 | 3.741 | `1.630 / 0.218` | — |
| `living-day` | `realtime-restir-guided-g5` | 1.0803 | 0.4484 | 2.0744 | 0.10904 | 5.569 (`1,49×`) | `3.073 / 0.220` | 0.266 |
| `living-overcast` | `realtime` | 0.5898 | 0.3039 | 1.4935 | 0.17321 | 1.818 | `0.828 / 0.229` | — |
| `living-overcast` | `realtime-guided-g5` | **0.5588** | **0.2678 (-11,9 %)** | 1.4969 | **0.16782** | 2.970 (`1,63×`) | `1.686 / 0.218` | 0.266 |
| `living-overcast` | `realtime-guided-g6` | **0.5529** | **0.2575 (-15,3 %)** | 1.4930 | **0.16702** | 3.500 (`1,92×`) | `1.805 / 0.218` | 0.614 |
| `living-overcast` | `realtime-restir` | 0.4888 | 0.1860 | 1.1989 | 0.10487 | 2.631 | `1.506 / 0.214` | — |
| `living-overcast` | `realtime-restir-guided-g5` | 0.4853 | 0.1839 | 1.1672 | 0.10400 | 4.219 (`1,60×`) | `2.844 / 0.216` | 0.256 |
| `living-evening` | `realtime` | 0.4530 | 0.2401 | 1.2335 | 0.14849 | 2.056 | `0.961 / 0.242` | — |
| `living-evening` | `realtime-guided-g5` | **0.4269** | 0.2356 | **1.0536 (-14,6 %)** | **0.14411** | 4.456 (`2,17×`) | `3.042 / 0.214` | 0.267 |
| `living-evening` | `realtime-guided-g6` | **0.4204** | **0.2293** | **1.0074 (-18,3 %)** | **0.14222** | 5.219 (`2,54×`) | `3.315 / 0.215` | 0.665 |
| `living-evening` | `realtime-restir` | 0.3518 | 0.1574 | 0.7573 | 0.09807 | 3.257 | `1.939 / 0.226` | — |
| `living-evening` | `realtime-restir-guided-g5` | 0.3512 | 0.1563 | 0.7555 | 0.09785 | **9.031 (`2,77×`)** | **`7.291 / 0.227`** | 0.278 |

### 4. Memoria (const-asserts + WDDM VRAM) y escenas dinámicas

- **Memoria asignada por cámara:** `1,80 MiB` (`g4`), **`15,43 MiB`** (`g5`, buffer máximo `3,75 MiB`), **`127,43 MiB`** (`g6`, buffer máximo `31,00 MiB`, siempre `<= 128 MiB`).
- **WDDM proceso local (`living-day` 768×512):** `+0 MiB` en `guided-g5` (`597,27 MiB`) y `realtime-restir-guided-g5` (`875,27 MiB`), `+2 MiB` en `guided-g6` (`599,27 MiB`) y `realtime-guided-g5` (`615,27 MiB`), `+258 MiB` en `realtime-guided-g6` (`871,27 MiB`) por granularidad de bloque del asignador Vulkan/NVIDIA.
- **Escenas dinámicas (`moving` y `camera`, 12 corridas):** `0` fallos, `0` NaN/Inf, medias PT dentro del `0,15 %` de `control`, picos `max_y` inferiores en ReSTIR guiado (`3,33` vs `4,03` en `moving`; `1,92` vs `2,30` en `camera`).

---

## Lecciones aprendidas (por qué se cierra aquí)

1. **La Ruleta Rusa por `throughput` anula el path guiding:** en `pathtracer.wesl`, matar rayos por `saturate(luminance(throughput))` en rebotes guiados mata proporcionalmente los rayos con alta densidad `p_mix` y devuelve el peso exacto de BRDF. Rastrear la reflectancia (`rr_throughput`) restaura el beneficio sin sesgo ni profundidad extra.
2. **El cuello real en Bevy/wgpu no es construir las cascadas (`~0,27 ms`), sino la travesía por píxel en `f32`:** sin `f16vec2` SIMD ni `textureGather` sobre `texture_2d_array`, el coste de evaluar 7 quads LTC en `f32` (`+1,2–2,9 ms` en PT, `+4,3–5,3 ms` en ReSTIR) supera la ganancia de `0,2 %–1,7 %` a igual spp en interiores bien iluminados por NEE + World Cache + ReSTIR.
3. **Posibles vías futuras si se retoma (V10):** (a) `shader-f16` + `textureGather`, (b) evaluación de punto medio en cascadas superiores `c >= 2`, y (c) desacoplar el rebote 0 en ReSTIR (guiando únicamente rebotes secundarios o el pase `world_cache_update`).

---

## Notas de transparencia y licencia

- **Asistencia con IA:** El desarrollo iterativo de los shaders, la automatización de benchmarks y la auditoría adversarial ciega se realizaron con asistencia de agentes de IA; todas las mediciones proceden de ejecuciones reales locales en Vulkan sobre RTX 3070 Ti y los archivos crudos se incluyen sin filtrar en [`benchmarks/`](benchmarks/).
- **Créditos de escena:** *The Modern Living Room* de Wig42 (conversión Tungsten de Benedikt Bitterli, licencia CC BY 3.0) adaptada para Bevy Solari.
- **Licencia del parche:** Dual MIT / Apache-2.0, coherente con Bevy.
