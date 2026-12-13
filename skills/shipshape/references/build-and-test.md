# Build, verify, and protect the game

Read relevant project memory and code before changing anything. Respect existing engine conventions. Confirm the current baseline and preserve user edits. For major or risky changes, identify a reversible checkpoint (existing version control, local backup or editor version history) and record rollback instructions; obtain approval if making commits or actions outside granted scope. Never reset, overwrite, delete, or clean unrelated work. For small changes, avoid unnecessary backup duplication.

## Implementation loop

1. Define one coherent feature slice and acceptance criteria; establish required interfaces, dependencies, engine/editor versions, target platforms and constraints. Split large batches into independently testable increments. If a critical decision is unclear, apply Shipshape's intervention rubric.
2. Make the smallest coherent change. Separate gameplay, UI, persistence, and tuning; use the engine's established configuration/data asset mechanism for speeds, prices, difficulty, rewards and thresholds. Centralize editable values, not all behavior in a giant script. Avoid premature abstractions.
3. Prefer persistent editable scenes, prefabs, maps, widgets, models, animations, materials and data assets over spawning static content entirely from opaque runtime code. Runtime generation is appropriate for genuine procedural or dynamic content. Keep import/source assets and editability where practical. Use engine APIs that actually exist for the installed version.
4. Add appropriate player feedback, error handling, accessibility and debug instrumentation. Validate changes with a build/lint/unit check where available, then test actual game behavior. Use realistic playtest scenarios, not just code inspection. For visually dependent work, capture and inspect the scene/UI at relevant scales when tools support it. Do not treat a screenshot as evidence of unrelated runtime behavior.
5. Use bounded quality passes: inspect, name concrete defects, fix, re-test against the references and acceptance criteria. Default to 1–3 focused refinement passes; continue only while useful, with explicit scope or budget. Stop when criteria pass or further progress is blocked. Do not run indefinite self-improvement loops.
6. Record material design decisions, known issues and verified results in existing project docs. Keep final report concise: changed files/features, exact checks and outcomes, unverified checks and remaining risks.

## Save data and regression

Treat saves and unlocks as critical. Use stable identifiers, versioned schema as appropriate, defaults and migrations, atomic writes or engine/platform-supported durable persistence. Avoid unrelated settings overwriting progress. Test new save, reload/rejoin/restart, existing save, interrupted/failing save, invalid/missing fields, settings changes, unlocks, and multiplayer conflict where applicable. Use isolated test data; never test destructive operations on live player data. Avoid promising perfect durability.

## Verification rules

If a tool can launch the game, run it and observe outcomes; if not, verify what you can and list exact manual steps. Use appropriate checks from `references/test-matrix.md`. A feature is done only when the relevant evidence meets its criteria or explicitly marked unverified/partial. Never invent test output or claim a successful playtest based solely on a build. Use specialized subagents only if supported and non-overlapping; the coordinator owns final integration checks.

## Maintainability
For significant code, provide a short map of the changed system and how to tune, inspect or debug it. Prefer readable names, modular interfaces, comments for non-obvious behavior and tests; do not hide logic in opaque generated code. Teach relevant engine/programming basics when asked.
