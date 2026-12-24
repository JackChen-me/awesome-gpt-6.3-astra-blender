# An Empty Late-1980s Subway Car

By [Semichenko](https://x.com/semichenkko) · [View on X](https://x.com/semichenkko/status/2134801075806830611) · posted Dec 21, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-videos/gpt-6-3-astra/late-1980s-subway-car-blender/?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6.3-astra-blender)**

## Prompt

Copied word for word from [where the creator shared it](https://x.com/semichenkko/status/2134801503160345040). It belongs to Semichenko.

```text
Act as a senior environment artist, cinematographer and Blender technical director specializing in photorealistic real-time environments.

Build a fully 3D, physically believable cinematic first-person experience inside a moving late-1980s underground metro carriage.

Use Blender Python (bpy) to construct the environment, materials, lighting and camera animation.

The goal is to make the viewer question whether this was filmed in real life.

01. ENVIRONMENT

Create an authentic aging underground train carriage.

• Approximately 19 meters long and 2.7 meters wide.
• Warm ivory enamel wall panels.
• Dark brown upholstered vinyl seats.
• Polished stainless steel handrails.
• Rounded rectangular windows with thick rubber seals.
• Sliding mechanical doors.
• Aged fluorescent ceiling fixtures.
• Subtle English advertisements and safety instructions.
• Ventilation grilles, screws, hinges and electrical panels.

Every object must have realistic dimensions, thickness and construction.

Avoid perfectly repeated assets.

02. MATERIALS

Use physically based materials with 4K scanned textures wherever available.

Build materials using Principled BSDF with appropriate roughness, normal, displacement and metallic maps.

Suggested starting values:

• Chrome — metallic 1.0, roughness 0.14–0.26.
• Vinyl — roughness 0.38–0.55.
• Painted enamel — roughness 0.28–0.42.
• Linoleum — roughness 0.35–0.58.
• Glass — IOR 1.52, roughness 0.02–0.06.

Add imperfections at three different scales:

Macro: subtle deformation and uneven surfaces.
Medium: localized wear, discoloration and contact marks.
Micro: fingerprints, fine scratches and material grain.

Keep imperfections physically motivated and restrained.

03. SEAT GEOMETRY

Model each seat individually.

Use subdivision surfaces, rounded edges, subtle cushion compression, raised seams and realistic stitching.

Introduce small differences in cushion shape, roughness and color.

Simulate years of ordinary passenger use.

Avoid excessive damage, exaggerated wrinkles and uniform procedural noise.

04. LIGHTING

Use Blender Cycles with physically based global illumination and multiple light bounces.

Recreate late-night fluorescent lighting.

• Warm yellow-green interior lighting.
• Slightly inconsistent fixture temperatures.
• Soft indirect illumination.
• Deep contact shadows.
• Realistic light falloff.
• Occasional subtle fluorescent instability.

Use large area lights aligned with the actual ceiling fixtures.

Allow light to naturally bounce between the floor, walls and seats.

Preserve detail in both shadows and highlights.

05. EXTERIOR

Build a real three-dimensional underground tunnel outside the carriage.

Include concrete walls, cables, maintenance lights, pipes and structural supports.

Create a complete underground station with tiled walls, columns, benches, staircases and illuminated signage.

Animate the exterior moving past the train at approximately 45–60 km/h.

Maintain accurate parallax between nearby tunnel structures and distant station architecture.

As the train passes through the station, moving light should travel sequentially across the carriage interior.

06. GLASS AND REFLECTIONS

Create physically accurate window glass with real thickness.

Include:

• Fresnel reflections.
• Subtle secondary reflections.
• Fingerprints visible at grazing angles.
• Fine surface scratches.
• Reflections of seats and ceiling lights.

Inside the dark tunnel, the windows should behave almost like mirrors.

When passing a bright station, the exterior should become more visible.

07. CAMERA PHYSICS

Create a continuous 18-second first-person walking sequence.

Camera height: 1.65 meters.
Lens: 24–28mm full-frame equivalent.
Walking speed: approximately 0.75 m/s.

Simulate natural handheld smartphone footage.

Combine several independent motion layers:

• Vertical walking displacement.
• Subtle lateral body sway.
• Delayed head rotation.
• Low-amplitude rail vibrations.
• Occasional mechanical jolts.
• Natural acceleration and deceleration.

Use smooth continuous motion curves.

Avoid floating camera movement, excessive head bobbing and random frame-by-frame jitter.

08. CINEMATIC SEQUENCE

0–4 seconds:
Walk slowly through the empty carriage while the train moves through a dark tunnel.

4–8 seconds:
Gradually turn toward the windows and seats as a brightly illuminated station approaches.

8–13 seconds:
Pass through the station. Columns, lights and architectural details rapidly move outside.

13–18 seconds:
Return to darkness. Interior reflections become stronger as the camera slowly turns back toward the aisle.

No cuts. No transitions. One uninterrupted take.

09. RENDERING

• Cycles path tracing.
• Adaptive sampling.
• 128–512 samples depending on noise.
• OpenImageDenoise.
• 8–12 total light bounces.
• Physically accurate motion blur.
• 180-degree shutter angle.
• AgX color management.
• Subtle highlight bloom.
• Restrained film grain.
• Smooth exposure adaptation.
• 60 FPS.

Render at a higher resolution and downsample for improved anti-aliasing.

Avoid excessive sharpening, artificial bloom, crushed blacks and oversaturated colors.

10. ITERATIVE QUALITY CONTROL

Do not attempt to finish everything in a single generation.

Build the scene in stages:

1. Architecture and accurate proportions.
2. Detailed geometry.
3. Materials and surface imperfections.
4. Physical lighting.
5. Exterior environment.
6. Camera animation.
7. Reflections and atmosphere.
8. Final rendering.

After each stage, render preview frames from multiple camera positions.

Inspect them for clipping, floating geometry, incorrect scale, repeated textures, lighting inconsistencies and unrealistic reflections.

Identify the five biggest remaining sources of artificial-looking imagery and improve them before proceeding.

Never replace detailed geometry with flat images when the camera can observe its depth.

The final result should feel like an ordinary person recording an empty underground train late at night.

Quiet. Nostalgic. Slightly unsettling. Photographically believable.
```

[All videos in this collection](../README.md)
