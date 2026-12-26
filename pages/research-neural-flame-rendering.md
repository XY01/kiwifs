---
title: "Research: open source neural flame rendering"
type: research
tags: [research, geoterrain, fire, smoke, neural]
date: 2026-12-26
---

# Open source neural flame rendering (for GeoTerrain fire and smoke)

**Short answer:** nothing is production-ready. The best evidence says that a learned detail network does not pay off in 3D, and that simulation-carried detail does better. Neural methods for fire are mostly research code.

## Closest to "neural, real-time"
- **[JohnRiceML/neural-vfx](https://github.com/JohnRiceML/neural-vfx)** (MIT, Python, updated 2026-11-10). It uses a cheap 64³ GPU solver plus learned detail. In 2D a learned 4× upscaler works (79% lower spectrum error than bicubic, about 1.8 ms GPU on an RTX 5080). In 3D a learned upscaler is too slow, or only sharpens edges. What worked in 3D was detail carried by the sim (a 128³ smoke field, particles and advected noise), at about 2 ms per frame. Fire is its weak spot (speckled grain, flames shorter than the reference). It is Python only, has no engine integration, and was tested on one GPU. Its D3D12/DirectML native runtime is on a branch and unverified. **Most useful finding for us:** a negative result with a cost table.
- **[Far-Beyond-Pulsar/Plugin_NeuralFluids](https://github.com/Far-Beyond-Pulsar/Plugin_NeuralFluids)** (MPL-2.0, Rust, active 2026-12-25). It has GPU gas, smoke and liquid solvers. A learned pressure projection (3D U-Net) does not beat multigrid at equal GPU time. A small MLP supplies multiple scattering in the volume renderer. This is the only neural idea that may be worth testing: learned lighting for smoke.
- **[Accelerating Eulerian Fluid Simulation With Convolutional Networks](https://sungsoo.github.io/2017/01/09/neural-network-learns-the-physics-of-fluids-and-smoke.html)** is the foundational paper (learned pressure solve). Old, and classical solvers have since caught up.

## Neural reconstruction of real flames (not real-time simulation)
- **[Gaussians on Fire](https://github.com/jna-358/gaussians_on_fire)** (ECCV 2026, Python, licence "other" so check it). It reconstructs real flames with 3D Gaussian splats from three calibrated cameras. It is an offline capture pipeline, so it does not suit simulated bushfire.
- **FieryGS** (ICLR 2026) puts physics-driven fire into 3DGS scenes. No code release confirmed. **FlameGS** covers static flames only, with no code link.
- No dedicated NeRF flame repo turned up.

## Non-neural GPU baselines (likely a better fit)
- [olliep24/firesim](https://github.com/olliep24/firesim): Rust and wgpu, 128³ Eulerian fire. No licence stated, so we can't reuse its code.
- [lrntz/spectrum-gen](https://github.com/lrntz/spectrum-gen): Rust GPU volumetrics, 3D stable fluids with raymarching.
- [dgreenheck/threejs-fire-pro](https://github.com/dgreenheck/threejs-fire-pro) and [lethehaiau/firewraith](https://github.com/lethehaiau/firewraith): browser fire, firewraith has low-res render plus upsampling.
- [lianaaliei/fluid-fire-rs](https://github.com/lianaaliei/fluid-fire-rs): 64³ stable fluids in WGSL.
- [andrewkchan/fire-simulation](https://github.com/andrewkchan/fire-simulation): 2D thermal fire model in WebGL.

## Fit for GeoTerrain
- Our plan already matches the neural-vfx lesson: a coarse sim with detail carried by particles and noise, plus Unity upscaling as the fill-rate fallback.
- Nothing here has Unity integration or handles landscape scale. All are single-box demos.
- Recommendation: do not adopt a neural renderer. Read neural-vfx's `MODES.md` and `EXPERIMENTS.md` for the particle and advected-noise detail technique, which we can reimplement in Unity compute. Optionally test the learned smoke-scattering MLP later.
- Searches covered GitHub and arXiv listings only. Claims are from the repos' own READMEs, not tested by us.
