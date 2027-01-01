---
title: "Research: Explosion VFX System & Shaders (Unity BiRP/URP asset)"
type: research
tags: [research, graphics, vfx, explosions, smoke, fire, unity, shaders, asset]
date: 2027-01-01
source: https://miuwang.itch.io/3d-procedual-explosion-system-for-unity-built-in-rp
---

# Explosion VFX System & Shaders (itch.io asset)

**Verdict: a possible reference or buy-for-inspection for fire and smoke, not a drop-in solution for GeoTerrain. Nothing on the page is independently verified.**

Source: https://miuwang.itch.io/3d-procedual-explosion-system-for-unity-built-in-rp (page read 2027-01-01 via a summarising fetch, not a full copy of the page).

## What it is
- A Unity asset pack: explosion, smoke and fire shaders plus C# scripts. The page title is "Explosion VFX System & shaders (for Unity BiRP/URP)". The URL slug says "3d procedual explosion system for unity built-in rp".
- Free and full versions are listed. Both download as 4.9 MB `.rar` files.

## Author
- The page credits **keebar** (miuwang.itch.io). The URL is under the miuwang.itch.io account. The page does not explain the difference, so the name shown on the page is the one recorded here.

## Price and licence
- Price: "name your own price" (itch.io pay-what-you-want). Category is tagged "$5 or less".
- The pack is also listed in a "Winter Sale 2026" bundle: "Get this asset pack and 3 more for $20.00 USD."
- A note says "if you pay $6.99 USD or more" follows the file list. Its scope is unclear; it may apply to the full version only.
- **Licence: not stated.** The page only says "No generative AI was used" (a content tag). Check the licence before any use in a shipped project.

## Technique (as described by the page)
- An "optimized volumetric raymarcher" with a "coarse volume-conservation algorithm".
- Optical thickness is integrated over adaptive step sizes (described as Beer-Lambert extinction), with early ray termination and "safe airspace leaping".
- Smoke density uses a 6-ray or 12-ray "skeleton" density, selected by material keywords.
- Explosion elements run under a lifecycle manager with an object pool.
- **How the explosion itself is generated (timing, spawn logic, shockwave/debris shape) is not explained.** Treat the procedural part as unknown until the scripts are inspected.

## Features
- **Free:** `BlastSmoke.shader` (standalone smoke and fire volumes); `GlobalTimeController.cs` plus a core spawner (slow-motion, freezes and custom timelines independent of `Time.timeScale`); smoke that "flattens against walls and obstacles"; toggle between 6-ray and 12-ray quality.
- **Full (adds):** `ShockWave.shader` (moisture Mach cones, ground dust kick-up); `CraterParallax.shader` (long-lived ground decals with parallax); a 2D multi-layer noise generator (editor tool); a smoke mutual-exclusion switch (one material raymarching shockwave and smoke); Chemical, Plasma and Nuclear presets.

## Unity version and render pipeline
- **Unity version: not stated.**
- **Pipelines:** the title and page say Built-in RP (BiRP) and URP. The page says "URP suppoted!" dated (2026.10.23), the only absolute date on the page.
- **HDRP: not mentioned.** Any HDRP project would need a separate check.
- **What "Built-in RP" means for us (general Unity knowledge, not from the page):** the shaders are written for the legacy pipeline. They will not work in HDRP, and a URP project depends on the page's URP claim and the shader files. Check that the shaders compile and look right in the project's own pipeline and Unity version before relying on them.

## Performance claims (the author's, unverified)
- Volumetric rendering gives depth "at a low GPU cost". No figures.
- The noise generator is said to improve mobile and low-end GPU performance by "30%–50%" when it replaces 3D Simplex noise.
- The mutual-exclusion switch is said to cut "translucent mesh workloads in half".
- Presets are "tested to maintain 80+ FPS with 20 concurrent instances" on a GTX 1050 Ti. Scene size, resolution and settings are not given.
- The pool is said to "reduce memory fragmentation". No figures.

## Limitations
- None listed on the page. No requirements, known issues or support statements.

## Possible relevance to the fire and smoke work in GeoTerrain (inferred, not stated by the source)
- GeoTerrain is the Unity bushfire terrain project named in the knowledge base. See [[pages/research-neural-flame-rendering]] for the fire and smoke plan, which uses a coarse sim with detail carried by particles and noise, plus upscaling as a fill-rate fallback.
- The raymarched smoke with early termination and airspace leaping could be a reference for the fill-rate problem that note describes. Inferred only; needs profiling.
- Smoke that "flattens against walls and obstacles" could suit terrain smoke that spreads along ridges and gullies. Inferred only.
- The ShockWave and CraterParallax shaders cover events other than a bushfire (blasts, ground dust). Ground scorch or ash decals could be a loose analogy. Inferred only.
- The time controller (slow-motion/timeline scaling independent of `Time.timeScale`) might help with fire spread timing. Inferred only.
- The asset is built for explosions. Fire spread, fuel, wind and burn-out are not mentioned, so it would not replace a fire simulation.

## Next steps (suggested)
1. Check the licence on the itch.io page or in the download before any use.
2. Confirm the Unity version and pipeline by importing into a test project (URP and, if needed, BiRP).
3. Profile the smoke raymarcher against the GeoTerrain fill-rate budget before adopting any of it.
