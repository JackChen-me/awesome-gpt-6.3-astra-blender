# Abandoned Railway Terminal in Golden Morning Light

By [Max7](https://x.com/max7dev) · [View on X](https://x.com/max7dev/status/2131820088084906209) · posted Dec 12, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-videos/gpt-6-3-astra/abandoned-railway-terminal-threejs/?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6.3-astra-blender)**

## Prompt

Copied word for word from [where the creator shared it](https://x.com/max7dev/status/2131824568675213817). It belongs to Max7.

```text
Build a photorealistic, playable first-person browser experience from scratch in an empty repository. Work entirely clean-room, without inspecting other projects.

## Art Direction

Create a hauntingly beautiful, abandoned railway terminal reclaimed by nature years after humanity disappeared. Capture the loneliness of I Am Legend. Golden morning sunlight through broken glass, overgrown vegetation, rusted trains, wet surfaces, suspended dust and subtle traces of former human life.

Prioritize photographic realism, environmental storytelling and cinematic composition from every walkable angle.

## Technical Architecture

- Three.js r185 and WebGL 2 as the foundation for a custom rendering engine.
- Seeded procedural geometry, spatial batching, collision and worker-based debris distribution.
- Original image-generated photorealistic textures, custom GLSL materials, micro-normals, roughness, weathering and wetness.
- Implement a custom offline C++ path tracer with BVH acceleration, 768 samples per texel and 5 diffuse bounces. Generate irradiance lightmaps and directional volumetric probes from the same scene definition used by the renderer.
- Combine baked GI with real-time sunlight, filtered soft shadows, SSAO, ray-marched volumetric lighting and planar reflections.
- Temporal accumulation, adaptive exposure, bloom, cinematic color grading and optional WebGPU HDR output.
- Physically grounded first-person movement with subtle bodycam inertia, head motion and lens distortion.

## Production

Generate an original visual target first. Build the environment in modular layers, capture actual gameplay at eye height, compare against the target and iterate aggressively.

Target native 4K rendering and 60 FPS at 1080p on Apple Silicon. Measure real performance.

Deliver a clean, documented repository with reproducible lighting and asset pipelines, offline tests and a 20-second cinematic 4K gameplay trailer.

No pre-rendered backgrounds, fake gameplay or flashlight-dependent lighting. Let the world itself be the spectacle.
```

[All videos in this collection](../README.md)
