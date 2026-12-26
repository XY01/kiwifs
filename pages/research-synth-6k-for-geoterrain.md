---
title: "Research: Synth-6K for GeoTerrain"
type: research
tags: [research, geoterrain, textures, pbr, unity]
date: 2026-12-26
source: https://github.com/IanCadle/synth-6k
---

# Synth-6K: could it help GeoTerrain?

**Verdict: not now. Worth watching, and possibly worth borrowing two ideas.**

## What it is
- WebGPU / Slang PBR material synthesizer and neural texture codec (`.s6k` files), v6.1.0, MIT licence, single author, 61 stars, active (pushed 2026-12-26).
- Three tiers: 5 KiB stochastic synthesis (a Neural Cellular Automaton that makes endless non-repeating lookalikes), 126 KiB "Blueprint", and ~523 KiB "NTC" (near-1:1 compression of 12-channel PBR sets). True-4K presets are 2.3–3.8 MiB.
- Bakes straight to BC7 or ASTC on the GPU. Has anti-repeat tiling and localized spot edits.
- 41 Slang kernels, also compiled to SPIR-V, GLSL and HLSL.

## Why it does not fit today
- **Only the WebGPU runtime works** (Dawn in Node, Chromium). The Unity and Godot adapters were removed in v6.1.0, and the SPIR-V/HLSL output is only checked at build time. GeoTerrain runs in Unity, so there is no way to use it as is.
- Not on npm. Training needs Python plus CUDA, and the Tier 1 trainer does not suit crisp or structured materials (6 of 34 rated unsuitable).
- Tested only on one RTX 3060 under Windows. AMD, Intel, Mac and phones are untested. ASTC on real phones is untested.
- Our bottleneck is terrain rendering and fill rate, not texture storage. Texture memory is not a problem we have.
- Standard NTC beats KTX2 ETC1S at the same size, but plain AVIF still wins albedo quality at equal bytes. It is no clear win for a single albedo map.

## Where it could help later
1. **Terrain ground texture variety.** Tier 1 synthesis plus `antiRepeat` (hex/tri stochastic blend, height-modulated) could stop visible tiling on large ground areas. This matters for Clifton Creek, and later for Queenstown, when many ground types are needed without big texture sets. The anti-repeat idea can be copied as a Unity shader without using the repo.
2. **Compact 12-channel PBR** (height, roughness, normal, emissive packed in one file) if we ever ship many materials, or want a web viewer or report artifact of GeoTerrain.
3. **Burn scar / ash surfaces.** "Living weathering" and spot edits (32×32 localized edits on compressed surfaces) could suit runtime ground changes after fire. This is a research idea only. It is unproven in Unity.

## Recommendation
- No action for now. Do not file a GeoTerrain issue.
- Revisit if (a) a Unity or native Vulkan runtime appears, or (b) we hit tiling or texture memory limits on Queenstown.
- Cheap option: steal the anti-repeat blend technique for the terrain shader when we reach production mode. That needs only a shader, not the library.
- Check the hard edges and tiling seams of any texture or blend from it first (Brad's standing rule).

## Source
- Repo README and file tree read 2026-12-26. Benchmark numbers are the author's own and not independently verified.
