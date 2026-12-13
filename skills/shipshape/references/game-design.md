# Design a game worth playing

First infer the user's intent from their own words and existing project context. Do not equate "simple" with "bad" or insist on added complexity. Look for a distinctive hook, legible goal, interesting repeated action, feedback, skill or discovery, meaningful progression, and a reason to retry or continue. Flag concrete weaknesses, not a subjective score presented as fact.

## Make the concept specific

Write a one-line player promise and a core loop in at most two sentences: the player does X, earns/learns Y, and unlocks or attempts Z. Identify the very first meaningful action within roughly ten seconds where appropriate; make instructions discoverable through play. Define the intended platform, input, audience, session length, scope, and target experience only where necessary. Keep the user's preferred idea intact unless asked for alternatives. Study references for their design principles, not assets or exact replicas. For underdefined concepts ask 1–3 high-value questions (up to five for a new broad concept); avoid reasking known facts. If the user delegates creativity, choose coherent defaults and label them.

## Make features implementable

For each feature, specify player-facing behavior, inputs/outputs, scale and placement, states, feedback, dependencies, failure cases, performance constraints, and 2–5 observable acceptance criteria. Use exact dimensions or relative scale only when justified; inspect engine units and target device. Ask for visual references when the result is subjective or expensive and no existing art direction exists. Preserve reference intent without copying protected assets.

## Prototype, then expand

Choose the smallest playable vertical slice of the core loop. Use a cheap prototype or artifact for uncertain interaction, UI flow or progression, then port validated ideas rather than prototype code blindly. Prefer real engine testing for physics, controls, networking and performance. Do not promise an external prototyping surface that is unavailable. Backlog nice-to-have features; cut or defer systems that do not strengthen the core loop. Define a success/failure criterion and test with a player if possible. Prototype quality is intentionally limited; do not confuse it with final art.

## Prompt refinement

When the user requests a prompt for another agent, retain every explicit requirement, resolve contradictions or ask only material questions, remove repetition, structure priorities and acceptance criteria, and keep references attached by path. Offer a concise copy-ready prompt and only note important assumptions outside it. Do not omit quality constraints to save tokens. For dictation-heavy briefs, separate intent, requirements, preferences, and unknowns. Do not require paid dictation; built-in voice typing or a user-requested local tool is enough.

## Deliverable

For a concept review: recommend a direction, explain the main design risk and proposed fix, provide core loop, first playable slice, and observable success criteria. For a clear feature, skip the full concept review and execute/plan only that feature.
