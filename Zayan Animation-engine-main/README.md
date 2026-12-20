# Zayan Animation Engine — Enhanced Edition

A creator-focused upgrade to the Animation Engine project, with a retention-first content pipeline, richer character and environment direction, cinematic visual standards, and a staged production workflow for Claude Code and Codex.

**Enhanced edition and workflow direction: Zayan.** This repository is a derivative enhancement of the upstream Animation Engine. The rendering engine and its existing implementation are retained as the technical foundation; this edition does not claim authorship of that upstream code.

## What's upgraded

- **Niche → topic → title → script:** a deliberate content strategy pipeline with approval gates.
- **First-three-second hook:** open with a bold claim, contradiction, shock or question that makes the viewer think.
- **Retention structure:** context, escalation every 2–4 seconds, payoff and end-to-start loop.
- **Advanced characters:** varied proportions, poses, expressions, gestures, natural movement and multi-character continuity.
- **Richer environments:** layered sets, props, spatial depth and coherent interactive scene direction.
- **Cinematic realism:** motivated lighting, believable shadows, atmospheric depth, haze/fog, selective depth of field, reflections and consistent cinematic grading.
- **Professional animation:** anticipation, follow-through, weight, smooth camera movement and measurable review.
- **Production discipline:** hardest-shot-first testing, draft reviews, approval gates and honest reporting of unsupported renderer features.

## Install / use

The existing installation scripts and Python engine are retained. Follow [installation](docs/installation.md), then use the skill from the repository root.

- Claude Code: `/animation-engine`
- Codex: ask it to use the `animation-engine` skill.

Read:
- [Content strategy and retention](docs/content-strategy.md)
- [Cinematic realism](docs/cinematic-realism.md)
- [Production workflow](docs/workflow.md)
- [Scene API](engine/SCENE_API.md)

## Important technical note

The current renderer already documents light presets, shadow maps, rim lighting, camera focus behaviour, particles, shader hooks and motion-blur sampling. It does not automatically guarantee every advanced effect requested in a creative brief. In particular, physically accurate reflections or a fully controllable depth-of-field/fog system may require renderer/shader development. The skill requires the agent to inspect the API, distinguish existing capabilities from proposed work, and test any new implementation instead of pretending an effect exists.

## Attribution and licensing

This enhanced edition is a derivative work. The upstream engine's Apache License 2.0, original `NOTICE`, and required attribution notices are retained. See [LICENSE](LICENSE), [NOTICE](NOTICE), and [DERIVATION.md](DERIVATION.md). Zayan is credited for this enhanced edition's workflow, prompts and modifications—not as the original author of the upstream engine.
