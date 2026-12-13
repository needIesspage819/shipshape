# Diagnose and reduce wasted work

## Bug handling

Do not guess from "broken". Inspect narrow relevant files, recent diffs, logs and reproduction steps with available tools. Ask only for missing essentials: expected vs actual behavior, steps, engine/version, exact errors or video/screenshots when useful. If logs exist, do not ask the user to paste them again. Reproduce with a minimal case; form a hypothesis; change one cause; re-run and check nearby regression. A screenshot helps visual defects; structured values, traces and exact errors are better for math/technical issues. Do not request unrelated private data.

Where useful, add a project-controlled debug flag or log categories (off or appropriately quiet in normal gameplay) with useful context: subsystem, operation, relevant state/IDs, expected vs actual, error and timing. Avoid logging credentials, sensitive player data or huge per-frame dumps. Use sampling/rate limits for noisy events. Keep dev-only overlays and debug actions separate from release behavior. Verify toggling debug does not change save data or gameplay logic. Use engine-supported logging and profiling, not invented interfaces. Give short evidence excerpts and path to full logs. If two attempts fail with the same cause, change the investigation or stop and explain the blocker rather than looping.

## Token and effort discipline

- Start from the relevant file, symbol, error or memory section; use targeted searches, diff summaries, and bounded log slices rather than reading every file or repeatedly dumping full source.
- Keep a short stable decision log and current task state, not a transcript of everything. Reuse known facts. Store large references on disk and load only the needed part. Do not repeatedly invoke all skills.
- For long prompts, compress repetition, group constraints, preserve exact requirements, paths, examples and acceptance criteria. Use separate concise sections for goals, non-goals, constraints, deliverables and checks; do not silently discard nuance.
- Match reasoning effort to risk: quick for obvious reversible fixes, normal for ordinary features, deeper for physics, animation, architecture, save migrations, concurrency and hard-to-reproduce bugs. If the host cannot change model/effort, suggest the right setting only when useful; never claim to set it. Do not spend time theorizing over a one-line fix.
- Parallelize only independent substantive tasks where benefits exceed coordination/context cost. Pass concise contracts and evidence, not full history. Avoid duplicate work and broad file rewrites.
- Use explicit budgets/stopping rules for repetitive polish, searches, retries and tests. Measure actual runtime/token usage only if supported; otherwise describe expected savings qualitatively. Never bypass usage limits, permissions or billing.

## Speech-to-text and repeatability

If the user needs to communicate a large creative brief, suggest built-in OS or host dictation first; organize spoken context into a prompt without losing details. If requested, plan/build a local speech-to-text utility with a suitable speech model and clear dependencies; avoid always-on microphone capture or sending audio elsewhere without permission. A local tool is optional, not installed by this plugin. Convert repeated tasks into scripts/skills only after establishing reliable inputs and validation.

## Result

For bugs: cause or best-supported hypothesis, patch, reproduction/test evidence, remaining uncertainty. For optimization: identify actual waste, make the smallest improvement, and give measured before/after results when possible. Do not add unrelated complexity.
