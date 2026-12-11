# Blender Anime Workflow — Research Notes

Complete research record for a solo cel-shaded (NPR) anime pipeline in Blender EEVEE.

**Last updated:** 2026-12-12
**Reference scene:** `190e ANIME ANIMATION Scene 5.blend`
**Hardware:** Apple M3 Pro · 18-core GPU · 36 GB unified memory · macOS 26.6
**Software:** Blender 4.0.2 (legacy EEVEE) and Blender 5.3.1 (EEVEE Next)

> Every number in this document was measured on the machine above. Render times
> are scene- and frame-specific: the same scene varied 0.52 s to 0.92 s per frame
> depending on camera angle. **Re-measure before trusting these figures on
> different hardware.**

---

## Contents

0. [Methodology](#0-methodology)
1. [Procedural vs baked textures](#1-procedural-vs-baked-textures)
2. [Project profiling](#2-project-profiling)
3. [Scene 5 deep anatomy](#3-scene-5-deep-anatomy)
4. [Render benchmarks](#4-render-benchmarks)
5. [Cost drivers ranked](#5-cost-drivers-ranked)
6. [Shader decisions](#6-shader-decisions)
7. [Nano Banana 3](#7-nano-banana-3)
8. [Cleanup checklist](#8-cleanup-checklist)
9. [Corrections log](#9-corrections-log)
10. [Sources](#10-sources)
11. [Appendix: reproducer script](#11-appendix-reproducer-script)

---

## 0. Methodology

### How the data was produced

| What | How |
|---|---|
| Scene structure | Headless Blender 4.0.2 (`-b file.blend --python script.py`), walking `bpy.data.*` |
| Render visibility | Walked the view-layer collection tree, inheriting `collection.hide_render` **and** `lc.exclude` |
| Evaluated geometry | `obj.evaluated_get(depsgraph).to_mesh()`, summing `polygon.loop_total - 2` |
| Render timing | `bpy.ops.render.render(write_still=True)` inside `time.perf_counter()`, PNG to `/tmp` |
| Warm-up | One unmeasured render before the measured frames, to absorb shader compilation |
| Source verification | Direct `curl` of primary URLs where possible; flagged where gated |

### Rules learned the hard way

1. **Never benchmark frame 1.** It carries 18–21 s of shader compilation.
2. **Never trust `obj.hide_render` alone.** Objects in collections with
   `collection.hide_render = True` *still appear* in `view_layer.objects`. Ignoring
   this overstated renderable geometry by 3.6× in an early pass.
3. **`levels` ≠ `render_levels`.** Subdivision Surface has separate viewport and
   render values. Reading the wrong one produced phantom optimisation advice.
4. **Discard a warm-up frame** before timing, or sample-count comparisons are
   dominated by first-frame cost.
5. **Nothing was ever saved.** All scripts opened files read-only; every ablation
   mutated datablocks in memory only.

---

## 1. Procedural vs baked textures

### 1.1 The controlled Cycles study

The best available evidence is a 2026 controlled comparison in *J. Imaging* —
480 renders, Blender Cycles 5.2, GTX 1050 Ti, geometry/lighting/camera/sampling
held constant, comparing four procedural Base Color graphs against their own
2048² baked bitmaps.

| Material | Fastest | Gap |
|---|---|---|
| Checker (parity test) | **Procedural** | 0.65% faster |
| Noise (fBm, Detail 8) | Baked | 1.73% |
| Multifractal (15 octaves + distortion) | Baked | 3.53% |
| Ambient Occlusion node | Baked | **67.74%** |

**Memory** (Cycles internal peak, constant across all 480 renders):
433 MB procedural vs 449 MB baked — a flat 16 MiB for one 2048² RGBA8 map.
Resolution sweep: 1 MiB @ 512², 4 MiB @ 1024², 64 MiB @ 4096².

**Bake break-even:** ~2 frames (AO), ~15 (multifractal), ~30 (noise), **never** (checker).

Caveats stated by the authors: near-Lambertian BSDF, Base Color only, no
normal/roughness/displacement maps, pre-RTX Pascal GPU, CUDA, no EEVEE.
So the percentages are a **floor** — real procedural materials feeding bump and
displacement cost more.

### 1.2 Mechanism

- **Cycles** evaluates the shader per shading point, per sample, per bounce.
  Procedural cost scales with samples × bounces; image textures route through GPU
  texture units and the texture cache.
- **Node identity beats node count.** Brick/checker/gradient are near-free.
  Noise is expensive, and the `Detail`/octaves parameter is the dominant
  multiplier — 4D noise multiplies again. Ambient Occlusion is a different
  beast: it fires rays into the BVH per shading point.

### 1.3 EEVEE specifics

Runtime cost is *better* than Cycles for procedurals, because EEVEE evaluates
base color once per pixel rather than once per sample. Image textures still
consume VRAM and bandwidth.

The real problem is **compile time and memory**. Blender 5.3.1's corrective
release notes state verbatim:

- *"EEVEE shader compiliation stuck on complex procedural Textures. (#166511)"*
- *"Vulkan: Compiling EEVEE shaders for blender-5.3-splash.blend uses a lot of
  RAM, can can lead to a crash. (#166640)"*

The EEVEE Shader Compilation tracker issue (#146340) adds: *"The noise texture
nodes are very complex and adds a lot to the compilation time."*

Measured on the reference scene: first render after launch costs **18–21 s** in
shader compilation, cached by Metal per machine thereafter (~1.3 s).

### 1.4 Viewport modes

| Mode | Engine | Procedural cost |
|---|---|---|
| **Solid** | Workbench | **Zero** — *"simplified shading and lighting without the use of shader nodes"*. Procedurals don't display; Solid's Texture colour mode only reads the active Image Texture node. |
| **Material Preview** | EEVEE + HDRI | **Real, per-pixel.** This is where FPS drops from noise. |
| **Rendered** | Session engine | Whatever Cycles or EEVEE costs. |

So "procedurals are faster in the viewport" is true only in that **Solid mode
ignores them entirely**. Blender's mitigation for image textures is
*Preferences → Viewport → Textures → Limit Size*.

### 1.5 Practical rules of thumb

**Bake when:** animated sequences (saving × N frames), AO or any ray-query node,
high-octave noise, EEVEE compile stalls, or VRAM pressure. Note a bake is welded
to geometry and scene at bake time — it won't follow deformation.

**Keep procedural when:** single stills, resolution independence for close-ups,
deforming/animated geometry, or simple patterns (baking a checker is a
measurable loss).

**Hybrid** — image textures for base albedo, procedural for masks and variation —
is what the benchmarks actually support.

---

## 2. Project profiling

### 2.1 Files inspected

34 `.blend` files found in `~/Documents`. All uncompressed, Blender 4.0 format
(except `Entorno_3D.blend`, 3.0). Eight profiled in depth across two clusters.

### 2.2 190e anime scenes (cel-shaded, ShaderToRGB)

| File | MB | Objects | Mesh | Base tris | Evaluated tris | Mats | S2RGB | Mat nodes | Images | Img MB | Frames |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Scene 1 V2 | 47 | 381 | 343 | 642,012 | 4,939,023 | 63 | 8 | 321 | 20 | 26.2 | 121 @12fps |
| Scene 2 | 187 | 903 | 852 | 659,671 | — | 88 | 27 | 439 | 39 | 230.2 | 121 @12fps |
| Scene 3 INTERNAL V2 | 224 | 951 | 872 | 965,948 | — | 129 | 46 | 717 | 54 | 398.4 | 108 @12fps |
| Scene 4 NORMALMAP | 190 | 902 | 851 | 667,327 | — | 87 | 34 | 453 | 39 | 258.2 | 40 @12fps |
| **Scene 5** | 189 | 964 | 877 | 972,892 | 5,568,332 raw / **799,910 renderable** | 128 | 48 | 710 | 45 | 314.4 | 86 @12fps |

Total unique frames across the five scenes: **476 @ 12 fps ≈ 40 seconds of film.**

Modifier stack, Scene 5: `SUBSURF:140, MIRROR:118, SHRINKWRAP:74, BEVEL:58,
WELD:53, SOLIDIFY:50, ARRAY:27` (559 total).

### 2.3 szenmonoxid storyboards (photoreal, **zero** ShaderToRGB)

| File | MB | Objects | Mesh | Base tris | Evaluated tris | Mats | S2RGB | Mat nodes | Images | Img MB | Frames |
|---|---|---|---|---|---|---|---|---|---|---|---|
| storyboardB | 240 | 180 | 133 | 214,902 | 1,037,037 | 58 | **0** | 328 | 78 | 921.8 | 250 @24fps |
| storyboardD | 249 | 214 | 141 | 241,809 | — | 67 | **0** | 349 | 84 | 977.7 | 250 @24fps |
| storyboard (root) | 239 | 171 | 127 | 193,248 | — | 63 | **0** | 341 | 78 | 929.7 | 250 @24fps |

These carry **922–978 MB** of packed PBR map sets (including a 4096² cornea) on a
133-mesh previs scene with no cel materials at all. Every normal/metallic/
roughness map there is dead weight under a cel shader.

### 2.4 Texture duplication

| File | Total | Deduplicated | Wasted | % |
|---|---|---|---|---|
| Scene 5 | 314.4 MB | 245.2 MB | **69.2 MB** | 22.0% |
| Scene 1 V2 | 26.2 MB | 25.2 MB | 1.0 MB | 3.8% |
| storyboardB | 921.8 MB | 757.8 MB | **164.0 MB** | 17.8% |

Cause: the same texture stored as multiple datablocks (`name`, `name.001`,
`name.002`, `name.003`). Example: `GWC Basic Steel_BaseColor.jpg` at 2048²
exists as `.002` and `.003`, 16 MB each.

### 2.5 Other files (inventory only)

| File | Size | Note |
|---|---|---|
| `lakas.blend` | 204 MB | 2026-03, most recent Blender work |
| `paper.blend` | 916 KB | 2026-04 |
| `KlimaComp.blend` | 10 MB | 2025-04 |
| `KEI CAR RIGGED.blend` | 33 MB | 2024-07 |
| `rear projection test/Entorno_3D.blend` | 21 MB | 3.0 format; camera-projection experiment |
| `short 2 - horror/SHORT HORROR OPENING SHOT.blend` | 6.9 MB | 2025-03 |
| `assets/models/*` | 7 files | Downloaded store assets (pen, notebook, phone, bottles, glass) |

`ANIMATION RENDER/` holds **1,567 rendered frames, 2.6 GB → 5.7 MB/frame.**

---

## 3. Scene 5 deep anatomy

Corrected figures. Renderable counts respect `collection.hide_render`.

### 3.1 Geometry

| Metric | Value |
|---|---|
| Objects (total) | 964 |
| Mesh objects (total) | 877 |
| **Mesh objects actually rendered** | **238** |
| Triangles, base mesh | 972,892 |
| Triangles, all meshes evaluated | 5,568,332 |
| **Triangles, renderable evaluated** | **799,910** |

The 5.57M figure is misleading: **85.6% of it is hidden backup geometry.** Three
objects — `Body.001`, `Body.002`, `Body.003`, `Body.Save` — carry viewport
Subsurf level 4 producing 815,104 / 726,528 / 698,624 tris, but their
`render_levels` is already **2**, and they sit in hidden collections
(`Guide Body`, `Environment`) with `hide_render = True`.

**Zero renderable objects use Subsurf level 4 at render time.**

### 3.2 Materials

| Metric | Value |
|---|---|
| Materials | 128 |
| With ShaderToRGB | 48 |
| S2RGB used by renderable objects | 43 |
| Cel materials fed by **Diffuse BSDF** | **43** |
| Cel materials fed by Principled | 3 (incl. `ANIME Car Body`) |
| Cel materials fed by Emission | 1 |
| Cel materials with unlinked S2RGB input | 1 |
| Cel materials whose ColorRamp goes **straight to Surface** (implicit emission) | **34** |
| Cel materials with MixShader at surface | 6 |
| Cel materials with a **normal or bump input** | **0** |
| S2RGB material node count — mean | **6.92** (5.58 excluding 3 outliers, median 4, max 39) |
| All node-based materials — mean | 5.59 |

Blend modes: **122 OPAQUE, 5 BLEND, 1 HASHED.**
→ migrates to `DITHERED: 123, BLENDED: 5` in 5.3.1.

### 3.3 The scene is a hybrid

54 renderable materials use Principled **outside** ShaderToRGB:

| Material | Objects | Notable content |
|---|---|---|
| `black` | 20 | — |
| `Glass clean.001` | 18 | — |
| `Steel.005` | 17 | 4 image maps + 1 normal map |
| `Black plastic PL` | 15 | node group |
| `Car_Plastic_Detail` | 11 | 2 bump nodes |
| `Steel.001` | 10 | 4 image maps + 1 normal map |
| `headlights_chrome` | 10 | — |
| `plastic` | 9 | 1 image map |
| `Car_frame`, `intlighty`, `Car paint.002`, `Steel` | 8 each | `intlighty` uses Anisotropic |

Applied to: `body`, `wheel.Bk.L`, `wheel.Bk.R`, the cockpit and interior meshes.

**This is a deliberate photoreal-body / cel-world split. It is correct. Leave it.**

Surface-node histogram across the 68 non-S2RGB renderable materials:
`BsdfPrincipled: 54, Emission: 6, Group: 5, BsdfGlass: 1, BsdfAnisotropic: 1, MixShader: 1`.

### 3.4 Lights

| Metric | Value |
|---|---|
| Lights (total) | 27 |
| With `use_shadow` enabled | 26 |
| Shadowed **and** renderable | **17** |
| Shadowed, renderable, **nonzero energy** | **15** |
| Renderable lights with contact shadows | 7 |
| Types | 9 AREA, 8 SPOT, 8 POINT, 1 SUN |

9 shadowed lights sit in hidden collections (`Render Tools`, `Collection 10`) or
have `hide_render = True`. Two renderable lights have `energy = 0.0` on all frames.

### 3.5 Textures and assets

| Metric | Value |
|---|---|
| Image datablocks (FILE) | 45 |
| Uncompressed footprint | 314.43 MiB |
| Duplicate datablocks | 7, totalling 69.25 MiB (22.02%) |
| Packed | 41 of 45 |
| Missing on disk (0×0) | 4 |

**Missing:** `190EVO_022.jpg`, `License plate.png`, `palette.png.002`,
`UNBLURREDLicense plate.png`.

**Broken external references:** a dead Windows font path
(`C:/Users/Mátyás/Desktop/FE-FONT.TTF`), and unpacked `.dds` textures in
`~/Downloads` that fail Metal GPU compression and fall back to uncompressed at
render time.

**Largest single image:** `lod.png`, 2048², 16 MB, unpacked.

### 3.6 Collections and render visibility

| Collection | Objects | Renderable meshes | State |
|---|---|---|---|
| `WGTS_rig` | 231 | 0 | hidden — **Rigify custom bone shapes** |
| `190e IMPORTED` | 187 | 177 | renderable |
| `Environment` | 63 | 33 | renderable |
| `Dashboard` | 26 | 25 | renderable |
| `BODY and Clothing` | 17 | 6 | renderable |
| `Duplicate` | 14 | 0 | hidden |
| `Render Tools` | 13 | 0 | hidden |
| `Collection 5` | 13 | 1 | renderable |
| `Collection 10` | 12 | 0 | hidden |
| `Shadow planes` | 11 | 0 | hidden |
| `Body Parts SAVE.001` | 11 | 11 | renderable |
| `Body Parts SAVE.002` | 11 | 0 | hidden |

> ⚠️ **230 of the 231 `WGTS_rig` objects are actively referenced as Rigify
> pose-bone `custom_shape`s.** Purging that collection breaks rig controls.

### 3.7 EEVEE settings as authored (4.0.2)

```text
taa_render_samples        100
use_gtao                  True   (gtao_distance 0.20)
use_ssr                   True   (use_ssr_halfres True)
use_shadow_high_bitdepth  True
use_soft_shadows          False
shadow_cube_size          1024
shadow_cascade_size       1024
use_bloom                 True
use_volumetric_lights     True
use_motion_blur           False
film_transparent          True
resolution                1920 × 1080 @ 100%
frame range               40 – 125 @ 12 fps
volume shaders in scene   none
```

---

## 4. Render benchmarks

### 4.1 Group A — primary comparison

Protocol: 1920×1080, headless EEVEE, PNG output, **one warm-up frame discarded**,
median of frames **60, 86, 110** (all inside the authored 40–125 range).

| Configuration | Blender 4.0.2 | Blender 5.3.1 |
|---|---|---|
| TAA 100 · baseline (Diffuse → S2RGB → Ramp) | 1.42 s | 3.07 s |
| TAA 16 · baseline | 0.82 s | 0.81 s |
| TAA 16 · Principled → ShaderToRGB (47 swapped) | 0.88 s | 0.73 s |
| TAA 16 · ShaderToRGB bypassed → Emission (43 converted) | 0.86 s | — |

**Conclusions**

1. **The cel shader is not a cost driver.** Substituting the entire
   Diffuse → S2RGB → ColorRamp chain for a flat Emission moved a frame from
   0.82 s to 0.86 s. Within noise.
2. **Diffuse vs Principled is not a cost decision.** Principled is +7% on legacy
   EEVEE and **−11% (faster)** on EEVEE Next. Not measurable enough to matter.
3. **TAA is the lever.** 1.42 → 0.82 s on 4.0.2 = **1.73×**. 3.07 → 0.81 s on
   5.3.1 = **3.8×**.
4. **The EEVEE Next penalty is per-sample, not per-frame.** At TAA 100, 5.3.1 is
   **2.16×** slower. At TAA 16 the two engines are identical (0.81 vs 0.82 s).

### 4.2 Group B — shadow ablation and cold-start

Protocol: frames **43 and 86**, no warm-up discard. Comparable to each other;
**not** directly comparable to Group A.

| Configuration | Frame 43 | Frame 86 | Steady avg |
|---|---|---|---|
| 4.0.2 · TAA 100 (as authored) | — | — | 1.47–1.60 s |
| 5.3.1 · TAA 100 | 4.56 s | 3.19 s | 3.88 s |
| 5.3.1 · TAA 16, shadows ON | 0.74–0.95 s | 0.68–1.02 s | ~0.85 s |
| **5.3.1 · TAA 16, all 26 shadows OFF** | 0.52 s | 0.52 s | **0.52 s** |
| **4.0.2 · TAA 16, shadows ON** | 0.63 s | 0.54 s | **0.58 s** |
| 4.0.2 · TAA 16, all shadows OFF | 0.50 s | 0.45 s | 0.47 s |

**Conclusions**

- **4.0.2 at TAA 16 with every shadow kept (0.58 s) is already as fast as 5.3.1
  with every shadow disabled (0.52 s).**
- Shadow cost on 4.0.2: **1.23×** (0.58 → 0.47 s). Not worth losing shadows.
- Shadow cost on 5.3.1: **~1.7×** (0.85 → 0.52 s). This is an EEVEE Next
  regression, not a general principle.
- Keeping just 4 key shadowed lights in 5.3.1 gave **no speedup** (0.88–1.14 s)
  and **higher variance** than keeping all 17 (0.83 s).

### 4.3 Cold start

| Event | Cost |
|---|---|
| First render after process launch, 4.0.2 TAA 100 | 21.36 s |
| First render after process launch, 5.3.1 TAA 100 | 18.16 s |
| First render, subsequent launches (Metal cache warm) | ~1.3 s |
| Warm-cache launch, 5.3.1 TAA 100 | 2.81 s |
| Warm-cache launch, 4.0.2 TAA 100 | 3.12 s |

The 18–21 s is EEVEE shader compilation, cached per machine by the Metal driver.
Subsequent process launches drop to ~1.3 s at TAA 16.

### 4.4 Overheads beyond the GPU

| Component | Cost at TAA 16 |
|---|---|
| GPU render | 0.38–0.43 s |
| PNG encode + disk write | 0.09–0.15 s (**15–20% of a fast frame**) |
| `frame_set` depsgraph evaluation | 0.03–0.08 s |

### 4.5 Cross-version fidelity

Cel shading was verified **visually intact** across the 4.0.2 → 5.3.1 migration
by rendering frame 86 in both and comparing. Same 2–3 band quantisation, same
flat colours. Only the background walls shift slightly, from bloom removal and
EEVEE Next AO changes.

### 4.6 Film-scale projection

| Target | Unique frames | @ 0.58 s | @ 0.82 s | @ 3.07 s |
|---|---|---|---|---|
| Existing 190e (476 frames, 40 s) | 476 | 4.6 min | 6.5 min | 24 min |
| 3-min film, animated on twos @ 24 fps | 2,160 | **21 min** | 30 min | 1.8 h |
| 3-min film, full 24 fps | 4,320 | 42 min | 59 min | 3.7 h |

Storage from own evidence: 5.7 MB/frame PNG → ~12 GB for 2,160 frames.

---

## 5. Cost drivers ranked

1. **TAA sample count.** 100 → 16 is the only large, free win. 1.73× on 4.0.2,
   3.8× on 5.3.1.
2. **Frame content and geometry.** 0.52 s to 0.92 s spread *within the same
   scene*. Camera angle matters more than any shader setting.
3. **Shadow-casting lights — on EEVEE Next only.** 1.7× on 5.3.1, 1.23× on 4.0.2.
4. **Texture memory — never speed.** 314 MB of images does not slow a frame. It
   only matters when unified memory runs out.

**Not cost drivers despite appearances:**
- Volumetrics are enabled but there are **zero volume shaders** — no cost, no effect.
- The "5.57M triangle" figure is 86% hidden backup geometry.
- The cel shader itself is free (see §4.1).

---

## 6. Shader decisions

### 6.1 Diffuse vs Principled as the ShaderToRGB feeder

**Keep Diffuse.**

The feeder node has one job: hand the colour ramp a single, view-stable scalar.
A Diffuse BSDF gives exactly `n·l` plus cast shadow, and nothing else.

Principled defaults to **Specular IOR Level 0.5**, Fresnel and IOR. Those leak
view-dependent terms into the ramp, so the band boundary moves when the
**camera** moves, not just when the light moves. On a car driving through frame
this reads as the shadow line swimming.

Current state: **43 of 48** cel materials already do this correctly. Switching
would be a 47-material refactor for zero measurable gain and a real control
regression.

### 6.2 If you want specular highlights

Do **not** route Principled into the same ramp. Add a **second ShaderToRGB
branch** — a Glossy BSDF into its own ShaderToRGB into its own ramp — then
composite the two.

One ramp can only produce one boundary. Anime needs shadow band, highlight band
and rim driven independently, each art-directed.

### 6.3 Keep or drop ShaderToRGB

| Situation | Node | Why |
|---|---|---|
| Geometry lit by scene lights | **Diffuse → ShaderToRGB → Ramp** | Only way to quantise real multi-light illumination in EEVEE |
| Pre-lit painted card / background plate | **Emission** | Light is already painted in; ShaderToRGB would re-light it |
| Realistic glass, steel, chrome, clearcoat | **Principled, no ShaderToRGB** | Roughness/metallic/normal maps need to take effect |
| Cycles target | No ShaderToRGB available | Documented EEVEE-only |

**Performance is not a reason to drop it** — measured 0.86 s vs 0.82 s baseline.

### 6.4 Structural finding

**34 of 48 cel materials already wire the ColorRamp straight into the Surface
output**, which Blender treats as implicit emission. The pipeline is therefore
already *real light → quantise → flat emission*. It is structurally most of the
way to a card-based approach already.

**0 of 48 cel materials have a normal or bump input** on the feeding BSDF.
Normal maps are absent from cel chains entirely.

### 6.5 Toon BSDF

`ShaderNodeBsdfToon` exists in Blender 5.3.1 and a material using it builds
successfully. However it is a Cycles-oriented BSDF: it does not give
art-directed per-light ramps, and it is not a ShaderToRGB substitute.
Not the right move for this pipeline.

---

## 7. Nano Banana 3

### 7.1 What it is

`gemini-nano-banana-3`, released **December 2026** (8th, rolling out through the
9th). Zero-shot promptable dense perception through the Gemini image-generation
endpoint:

| Task | Output | Controls |
|---|---|---|
| Instance segmentation | Separate masks per object, including overlaps | Target category or natural-language description |
| Monocular metric depth | Per-pixel real-world distance | Through-glass vs first-surface depth |
| Camera-space surface normals | Per-pixel 3D orientation as RGB | Natural-language guidance for ambiguous geometry |

Pixel-aligned **lossless PNG** at 1K / 2K / 4K / 8K. Google recommends the high
thinking setting for dense perception. Downstream code must preserve source
dimensions and pixel alignment — resizing, lossy conversion or colour-profile
changes corrupt the values.

Reported results: 88.7% mBIoU on DIS-VD, 81.9% gIoU on ReasonSeg — a claimed
zero-shot lead across six segmentation benchmarks. An independent Roboflow test
recorded 71.3% Mask F1@50 at 61 s and ~$0.12/image: third on accuracy, but the
fastest and cheapest in that small comparison. Photoroom's dedicated segmentation
API returned all foreground objects in 0.5 s where NB3 took 13.5 s.

### 7.2 The PBR wrapper

A third-party endpoint, **Nano Banana 3 PBR** (Layer.ai, released December 2026),
produces from a texture/render/photo: base colour with shadows and highlights
removed, normal, roughness, metalness and height — plus AO, both normal
conventions (OpenGL/DirectX), and channel-packed maps for glTF, Unreal and Unity.
Price 0.0588 Creative Units per 1K tokens.

Its own description is important: it paints the maps **"one map at a time."**

### 7.3 What the demos actually do

Google's own demo — the `nano-banana-parallax` skill in `google-gemini/demolab` —
does **not** use PBR maps or parallax occlusion mapping.

Its description: *"Builds scroll-driven 4K **multi-plane 2.5D parallax**
storytelling websites using Gemini Nano Banana 3's **native transparency**."*

Term frequency in the full 459-line spec:

| Term | Mentions |
|---|---|
| `layer` | 37 |
| `plane` | 11 |
| `depth` | 7 |
| `transparency` / `alpha` | 3 |
| **`normal`** | **0** |
| **`parallax-occlusion`** | **0** |
| `pbr` | 0 |

The mechanism is `--background transparent` clean RGBA cut-outs stacked as three
depth planes (`z-scene`, `z-mid`, `z-near`) drifting at 1× / 2× / 3× speeds.

**It is the Disney multiplane camera, rebuilt with generated PNGs.** It looks 3D
because of motion parallax *between layers*, not because of shading. No normal
maps. No height maps. No PBR.

### 7.4 Three blockers for the PBR-map hypothesis

**Blocker 1 — normals are in the wrong space.**
Google documents **camera-space** normals: view-relative, correct for one camera
position. Blender's Normal Map node expects **tangent-space**. Camera-space
normals break the instant the object or camera moves, and converting requires the
exact view transform used at generation.

**Blocker 2 — Blender has no native POM.**
Open feature request #68477. The real options are community add-ons (POMster,
Parallax Node). And POM's hard limit, from Tatarchuk's original GPU Gems paper:
**silhouettes never change** — *"a flat wall cannot grow a silhouette because the
rasterizer emits no fragments beyond its polygon edge; relief can only bite
inward."* Plus strong aliasing at grazing angles and stair-stepping with
insufficient height precision.

In anime, **the silhouette is the primary read.** A cel-shaded object that stays
a rectangle from the side is not a 3D-looking asset.

**Blocker 3 — map fidelity is the model's weak point.**
arXiv 2512.15110 (*Is Nano Banana Pro a Low-Level Vision All-Rounder?*, 14 tasks,
40 datasets, zero-shot vs specialists):

| Task | Nano Banana Pro | SOTA specialist |
|---|---|---|
| Shadow removal (SRD) · PSNR / SSIM | **20.67 / 0.682** | HomoFormer 35.37 / 0.972 |
| Super-res (DIV2K-Val) · PSNR | **20.29** | BSRGAN 24.58 |
| Deraining (Rain200H) · PSNR | **21.10** | NeRD-Rain 32.40 |
| Super-res · NIQE (lower better) | **3.52** (best) | 4.68–6.02 |

The paper's summary: *"superior subjective visual quality, often **hallucinating
plausible high-frequency details**… lags behind in traditional reference-based
quantitative metrics."*

Documented failure modes include **unintended field-of-view expansion** (it
invents content past the image border) and, in one shadow case, *"the model
erroneously synthesizes a new hand to fill the void."*

A texture stack is a strict-pixel-fidelity artefact. That is the one thing this
model is measurably worst at — and "albedo with the lighting removed" *is* shadow
removal.

### 7.5 Where it does fit

| Role | Approach |
|---|---|
| **A — Background cards / parallax plates** | Alpha cut-outs on staggered planes with **Emission**. No Diffuse, no ShaderToRGB — the light is painted in. Matches anime background practice. |
| **B — Textures on cel geometry** | Keep Diffuse → ShaderToRGB, but feed the normal map into the **Diffuse** Normal input so it perturbs the band edge rather than adding specular. Blocked until normals are tangent-space. |
| **C — Restyling Blender passes** | Feed it clean passes, not crushed two-tone blocks. Keep ShaderToRGB out of what you hand over. |

**Never per-frame.** Across 2,160 frames, generative restyling flickers. Keep
Blender authoritative for animated frames; confine the model to static
backgrounds, parallax layers and UV textures.

### 7.6 What the hypothesis got right

Multi-plane 2.5D cards are a legitimate, standard technique — matte painting and
camera projection are *"part of every matte artist's bread and butter."* The
existing `rear projection test/Entorno_3D.blend` and the `Shadow planes`
collections show the instinct was already correct.

The error was in the mechanism: the demos achieve depth through **layer parallax
with alpha mattes**, not through PBR maps on a POM plane.

---

## 8. Cleanup checklist

| Do? | Action | Why |
|---|---|---|
| ✅ YES | Drop TAA to 16–32 | 1.73×–3.8×, no visible cost for this look |
| ✅ YES | Deduplicate image datablocks | 69.25 MB / 22.0% is the same texture stored twice |
| ✅ YES | Fix the 4 missing images | `190EVO_022.jpg`, `License plate.png`, `palette.png.002`, `UNBLURREDLicense plate.png` |
| ✅ YES | Fix the dead font path | `C:/Users/Mátyás/Desktop/FE-FONT.TTF` is a Windows path |
| ✅ YES | Repack the `.dds` textures | Unpacked DDS fails Metal compression, falls back to uncompressed at render |
| ⚠️ MAYBE | Change output format | PNG write is 15–20% of a fast frame |
| ❌ NO | Purge `WGTS_rig` | 230 of 231 objects are Rigify custom bone shapes |
| ❌ NO | Reduce Subsurf 4 → 2 | Nothing to reduce; level-4 bodies already have `render_levels = 2` |
| ❌ NO | Disable shadows on most lights | 1.23× on 4.0.2; on 5.3.1 keeping 4 key lights was no faster and less stable |
| ❌ NO | Switch to 5.3.1 at TAA 100 | 2.16× slower. At TAA 16 it is free — engine choice does not matter |

### Recommended next step, in order

1. Purge genuinely orphaned backup collections (`Duplicate`, `Render Tools`,
   `Body Parts SAVE.002`, `Collection 10`) — **but not** `WGTS_rig`.
2. Dedupe image datablocks. Save ~69 MB.
3. Drop TAA from 100 to 16.
4. Re-render a short sequence at TAA 16 and inspect **temporal stability** — thin
   anime lines, the `WATER` ripples, `CigSmoke` metaballs, and the 5 BLEND / 1
   HASHED transparent materials are the likely aliasing risk.

---

## 9. Corrections log

Earlier passes of this analysis were wrong in five places. Recorded so the bad
figures are not re-quoted from memory.

| Wrong | Correct | Cause |
|---|---|---|
| 605 renderable meshes, 2.91M renderable tris | **238 meshes, 799,910 tris** | Filtered on `obj.hide_render` but ignored `collection.hide_render`. 3.6× overstatement |
| 26 shadow-casting lights | **17 renderable, 15 with energy** | Counted file-wide instead of per view layer |
| Reduce Subsurf 4 → 2 on hero objects | **Nothing to reduce** | Read viewport `levels`, not `render_levels` (already 2) |
| Cel materials average 5.6 nodes | **6.92 nodes** (5.59 across all materials) | Quoted the global mean as the cel-shader mean |
| 5.3.1 is ~1.5× slower than 4.0.2 at TAA 16 | **They are equal** (0.81 vs 0.82 s) | Measured a cold frame. The penalty only exists at TAA 100 |
| ScanNet normal MAE 16.6° attributed to arXiv 2512.15110 | **Wrong paper, wrong model** | That figure is Nano Banana **3** from Google AI Studio; the arXiv paper evaluates Nano Banana **Pro** and never tests surface normals |

### Also corrected during the process

- **Cutting PBR maps from cel materials is not absolute.** Normal and bump maps
  *do* affect ShaderToRGB — they perturb normals *before* quantisation, shaping
  cel shadow boundaries. That is exactly what
  `Scene 4 NORMAL MAP SHADING CAR INTERIOUR.blend` was exploring. The accurate
  statement is: *don't adopt PBR map stacks for the ShaderToRGB assets.*
- **"Disable shadows to speed up rendering" was overreaching.** It was measured
  only on 5.3.1, where it is an EEVEE Next regression. On legacy EEVEE it buys
  1.23×.
- **"Their whole look is procedural cel" was too strong.** 61% of Scene 5's
  renderable materials are non-ShaderToRGB.

---

## 10. Sources

### Texture and rendering

- [Procedural Versus Baked Textures in Path-Traced Rendering](https://www.mdpi.com/2313-433X/12/10/471) — *J. Imaging* 2026, 12(10), 471. Controlled Cycles comparison.
- [Blender Manual — Shader To RGB Node](https://docs.blender.org/manual/en/latest/render/shader_nodes/color/shader_to_rgb.html) — documented EEVEE-only.
- [Blender Manual — Viewport Shading](https://docs.blender.org/manual/en/latest/editors/3dview/display/shading.html) — Solid uses no shader nodes; Material Preview is EEVEE.
- [Blender Manual — Preferences: Viewport](https://docs.blender.org/manual/en/latest/editors/preferences/viewport.html) — texture Limit Size.
- [Blender 5.3 Corrective Releases](https://developer.blender.org/docs/release_notes/5.3/corrective_releases/) — 5.3.1 fixes EEVEE shader compilation stalling on complex procedural textures (#166511, #166640).
- [Blender — EEVEE Shader Compilation task #146340](https://projects.blender.org/blender/blender/issues/146340) — noise nodes dominate compile time.
- [Optimize Blender Cycles & EEVEE — CGVerse](https://www.cgverse.com/blog/optimize-blender-cycles-eevee-fastest-render-settings-performance-guide/) — per-node cost table.
- [Procedural materials and computing resources — Blender Artists](https://blenderartists.org/t/procedural-materials-and-computing-ressources/1484668) — image textures fastest to render, highest memory.
- [Performance impact with complex procedural materials — Blender StackExchange](https://blender.stackexchange.com/questions/250816/performance-impact-with-complex-procedural-materials-vs-image-textures) — "noise textures are notoriously slow".
- [Do procedural textures save render time and memory? — Blender StackExchange](https://blender.stackexchange.com/questions/139068/do-procedural-textures-save-render-time-and-memory) — uncontrolled 3× anecdote, for contrast.

### Stylised shading

- [A Custom Normals Workflow for Clean, Stylized Toon Shading](http://www.aversionofreality.com/blog/2022/4/21/custom-normals-workflow) — uneven topology breaks toon thresholds; painted static shading is often better than bad dynamic shading.
- [Toon Shading Fundamentals — Panthavma](https://panthavma.com/articles/shading/toonshading/) — shadow-shape control is the real difficulty in cel shading.

### Nano Banana 3

- [Promptable Visual Perception with Nano Banana 3 — Google AI Studio](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3) — segmentation, metric depth, camera-space normals. *JS-rendered SPA; not directly fetchable — the ScanNet figure in §7.4 comes from a search-index snippet and is unconfirmed by direct read.*
- [nano-banana-parallax SKILL.md — google-gemini/demolab](https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/SKILL.md) — **fetched and verified**: 0 mentions of `normal`, `parallax-occlusion`, `pom` or `pbr`.
- [Nano Banana 3 PBR — Layer.ai](https://layer.ai/models/google-nano-banana-3-pbr) — "one map at a time", both normal conventions, engine-packed output.
- [Is Nano Banana Pro a Low-Level Vision All-Rounder? — arXiv 2512.15110](https://arxiv.org/html/2512.15110v1) — 14 tasks, 40 datasets. Evaluates **Pro**, not NB3.
- [Google's Nano Banana 3 Adds Pixel-Perfect Depth and Segmentation — AlphaSignal](https://alphasignal.ai/news/google-s-nano-banana-3-adds-pixel-perfect-depth-and-segmentation-maps) — release detail, latency, cost.

### Parallax occlusion mapping

- [Practical Parallax Occlusion Mapping — Tatarchuk, GPU Gems 3 (2006)](https://advances.realtimerendering.com/s2006/Chapter5-Parallax_Occlusion_Mapping_for_detailed_surface_rendering.pdf) — aliasing at grazing angles, 8-bit stair-stepping, silhouette limits.
- [Blender — Parallax Occlusion Mapping feature request #68477](https://projects.blender.org/blender/blender/issues/68477) — still open. Corroborated by enumerating all 108 `ShaderNode*` types in the installed 5.3.1 build: no POM node exists.
- [POMster — Blender POM add-on](https://github.com/DreamSpoon/POMster) — works in EEVEE and Cycles.
- [Parallax mapping vs real displacement — mfagerlund](https://github.com/mfagerlund/parallax-mapping-demo) — "they cannot change the outline… relief can only ever happen *inside*".

### 2.5D and matte painting

- [Matte painting — Wikipedia](https://en.wikipedia.org/wiki/Matte_painting) — camera projection mapping, 2.5D; "part of every matte artist's bread and butter".

---

## 11. Appendix: reproducer script

The core profiler, with the collection-visibility fix that mattered. Run with:

```bash
blender -b "190e ANIME ANIMATION Scene 5.blend" --python prof.py
```

```python
import bpy, json
from array import array
from collections import Counter

M = "ZPROF::"
out = {}

# ---- resolve TRUE render visibility (inherits collection.hide_render) ----
vl = bpy.context.view_layer

def walk(lc, parent_hidden=False, parent_excluded=False):
    h = parent_hidden or lc.collection.hide_render
    e = parent_excluded or lc.exclude
    yield lc.collection, h, e
    for c in lc.children:
        yield from walk(c, h, e)

state = {c.name: (h, e) for c, h, e in walk(vl.layer_collection)}

def renderable(ob):
    if ob.type != 'MESH' or ob.hide_render:
        return False
    for c in ob.users_collection:
        h, e = state.get(c.name, (False, False))
        if h or e:
            return False
    return True

rend = [o for o in vl.objects if renderable(o)]
out["mesh_renderable"] = len(rend)

# ---- evaluated geometry (post-modifier) ----
dg = bpy.context.evaluated_depsgraph_get()
tris = 0
for ob in rend:
    eo = ob.evaluated_get(dg)
    me = eo.to_mesh()
    if me is None:
        continue
    n = len(me.polygons)
    if n:
        a = array('i', [0]) * n
        me.polygons.foreach_get("loop_total", a)
        tris += sum(v - 2 for v in a if v >= 3)
    eo.to_mesh_clear()
out["evaluated_tris_renderable"] = tris

# ---- ShaderToRGB chain anatomy ----
feeder = Counter()
for ma in bpy.data.materials:
    nt = ma.node_tree
    if not nt:
        continue
    for s in (n for n in nt.nodes if n.bl_idname == "ShaderNodeShaderToRGB"):
        for inp in s.inputs:
            if inp.is_linked:
                feeder[inp.links[0].from_node.bl_idname] += 1
out["s2rgb_feeders"] = dict(feeder)

# ---- textures and duplication ----
import re
groups = {}
footprint = 0
for im in bpy.data.images:
    if im.type != 'IMAGE':
        continue
    w, h = im.size
    mb = w * h * 4 * (4 if im.is_float else 1) / 1048576.0
    footprint += mb
    groups.setdefault(re.sub(r"\.\d{3}$", "", im.name), []).append(mb)
out["image_mb"] = round(footprint, 1)
out["image_mb_deduped"] = round(sum(max(v) for v in groups.values()), 1)
out["image_mb_wasted"] = round(footprint - out["image_mb_deduped"], 1)

print(M + json.dumps(out))
```

For timing, render to `/tmp`, discard one warm-up frame, and measure
`bpy.ops.render.render(write_still=True)` inside `time.perf_counter()`.

---

*End of notes.*
