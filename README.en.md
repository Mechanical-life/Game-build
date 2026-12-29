# Game-build

A skill library that helps AI agents build games fast, reliably, and well.

This is not a game repository. It is a set of game-building skills for AI agents: real pitfalls from shipped prototypes — characters that do not look human, inverted joystick axes, stiff animation, frame drops, missing combat feedback, portraits cropped to half-body — turned into reusable specs, checklists, and templates so the next game avoids them in version one.

中文版：[README.md](README.md)

## Goals

- **Fast**: data-driven characters/skills, template skeletons, scope-cutting for a playable first version.
- **Reliable**: a fundamentals delivery check (character, controls, animation, frame rate, feedback) gates new systems; numeric verification plus screenshot self-checks instead of vibes.
- **High quality**: quantified standards for combat feel, animation, performance budgets, and multi-device adaptation.

## Layout

```
skills/      the skills themselves (one SKILL.md per directory)
templates/   project skeletons and config templates
cases/       real project cases (pitfalls and fixes)
docs/        roadmap and contribution notes
```

## Skills (v1)

| Skill | Purpose |
|---|---|
| game_build_workflow | End-to-end build workflow: scope, core loop, first version, iteration |
| mobile_action_game_delivery_check | Fundamentals delivery check |
| game_character_animation | Procedural character animation |
| procedural_character_modeling | Human-looking low-poly characters from primitives |
| game_portrait_art_direction | Character-select portraits |
| threejs_game_performance | Three.js performance budgets and adaptive quality |
| combat_feel | Hit detection, telegraphs, hit-stop, feedback |
| multi_device_adaptation | Safe areas, foldables, touch layout, quality tiers |
| packaging_delivery | APK builds, signing, versioning, honest reporting |

## Usage

Copy the skill directories you need into your agent's skill folder, or have the agent read the relevant SKILL.md before building. Skills are plain-document specs with no executable scripts and no paid-service dependency.

## License

See [LICENSE](LICENSE).
