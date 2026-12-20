# Cinematic realism and visual direction

## Visual treatment before scene code

For every location and sequence, define:
1. Time of day and motivated light source.
2. Key, fill and rim direction/intensity.
3. Shadow softness, direction and contact.
4. Atmospheric depth: clear air, haze, fog, mist, dust, steam or smoke.
5. Lens/framing and camera movement.
6. Focus target and background separation.
7. Material response and reflections.
8. Colour palette, contrast and exposure continuity.

## Lighting and shadows

Keep light direction consistent across adjacent shots. Use soft fill to preserve detail, physically plausible shadows and contact shadows under feet/props. Avoid clipped highlights, crushed blacks, unexplained rim glow and sudden exposure changes. Match the environment's light source to the scene (window, sun, street lamp, fire, practical fixture).

## Depth and atmosphere

Build depth from foreground, midground and background layers, perspective, scale and parallax. Use atmospheric perspective so distant elements become subtly less contrasty. Haze/fog should have a motivated source and density; avoid covering story-critical faces or props. Use selective focus rather than blurring the whole image.

## Reflections and materials

Reflections should match the material and environment. Water, glass and polished metal need different roughness and reflection behaviour. Check reflection direction, scale and intensity. If the current renderer lacks a suitable reflection implementation, document the gap and propose a renderer/shader change rather than claiming a prompt alone creates it.

## Colour grading

Choose a palette and exposure reference for the sequence. Keep skin/material colours natural, preserve highlight detail, and make shot-to-shot white balance and contrast coherent. Apply grading to support mood without destroying visual information.

## Existing engine capabilities and gaps

Consult `engine/SCENE_API.md` and source before coding. The documented engine includes light presets, shadow maps, rim lighting, camera focus behaviour, particle types (flakes, powder, steam and smoke), shader hooks and motion-blur sampling. More advanced volumetric fog, controllable depth-of-field and physically based reflections may require new renderer work. Verify any implementation with before/after frames and a repeatable test.

## Final visual QC

- Does the key light have a visible motivation?
- Do shadows agree with the light direction?
- Are feet and props grounded?
- Is the subject separated from the background without artificial halos?
- Is haze/fog layered by distance and restrained?
- Is focus placed on the story-critical subject?
- Are reflections plausible for the material?
- Is grading consistent between cuts?
- Does every camera move help reveal information or emotion?
