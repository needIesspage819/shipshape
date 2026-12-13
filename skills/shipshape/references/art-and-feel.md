# Art direction and game feel

Before asset work, inspect accepted references and engine constraints. Establish a compact visual style guide (silhouette/shape language, palette, materials, texture detail, lighting, typography, scale, camera, animation style) when missing. Avoid generic template visuals, mixed styles, and unmotivated detail. If the user has delegated creative direction, choose a coherent style; if a material style choice would cause expensive rework, ask a focused question.

## Build real editable assets

Use native scene/model/UI asset formats, with source files when appropriate. Prefer reusable prefabs/widgets/materials to one-off runtime-generated static assets. Use authorized available tools such as Blender and engine editor/CLI, validate versions and import settings, and check actual render/capture where possible. For maps, verify navigation, reachable interactables, scale, collisions, placement, intersections, Z-fighting, lighting, occlusion and performance. For models, check topology/triangles, normals, UVs, texture quality, pivots, LODs and deformation as relevant. For animation, inspect contact, joint motion, timing, transitions, clipping and root motion. Use a small sample asset first before generating a batch.

## UI kit rather than individual screens

Create or reuse shared design tokens and components: spacing, typography, palette, button states, panels, menus, sliders, inputs, focus, disabled/loading states, transition timing and layout rules. Keep all screens consistent and editable. Avoid unnecessary effects or overly busy generic layouts. Verify layouts at target aspect ratios and sizes, with touch targets and input focus where appropriate. Respect intentional aesthetics; improve usability without inventing a new style. Do not require phone tests for desktop-only titles; do test intended input and target hardware. For Roblox/mobile, use device emulator and real device if available.

## Sound, motion and feedback

Every meaningful player action should communicate outcome. Choose a suitable combination of sound, animation, UI change, particles, subtle screen shake or numbers; avoid adding all effects to every action. Give success, failure, reward, and unavailable actions distinguishable feedback. Keep audio levels consistent, allow controls and reduced motion, avoid flashing or excessive camera shake. Use original, licensed, or engine-provided sound assets; do not misstate usage rights. For placeholder assets, label them and keep replaceable paths. Do not assume paid generation is available.

## Bounded visual refinement

Compare captures to references and intended art style, describe concrete defects, fix the highest-impact ones and re-check. Use 1–3 focused passes by default; stop at acceptance criteria or document missing tools. For new assets verify editability and import. If there is no viewport access, say visual QA is not performed and provide a precise manual check. Never describe an unseen render as verified.
