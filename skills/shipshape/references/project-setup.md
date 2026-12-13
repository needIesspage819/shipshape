# Set up the development workspace

Inspect the project root and existing instructions, manifests, engine version, git status, working files, and available tools using narrow reads. Do not replace existing instructions or initialize a new repository over user work. For a new project with no filesystem access, provide the layout and ask for only truly missing material requirements.

## Persistent memory (opt in)

When the user requests setup or agrees to persistent project-wide guidance, create `.shipshape/PROJECT.md` (or reuse existing equivalent documentation), and add only the small block in `references/project-instructions.md` to the correct root instruction file: `AGENTS.md` for hosts that read it (including Codex), `CLAUDE.md` for Claude Code, `GEMINI.md` for Gemini CLI, or the documented project-instruction file for the current host. For a multi-agent project, prefer the existing shared instruction file when supported; otherwise add the short marked block to only the host-specific files the user authorizes. Preserve all existing text and avoid duplicate blocks. If the user already uses an Obsidian vault or other docs, reference it as the source of truth rather than copying the vault. Never automatically sync or upload files. If the directory is not writable, show the exact block and template for manual setup.

Keep memory to verified current facts and decisions: goals, core loop, platforms, style, systems, constraints, test commands, major decisions and current next step. Distinguish proposed from accepted. Update after material changes, not every tool call; avoid storing secrets or personal data. Link longer design docs instead of expanding the instruction file. Read only applicable sections during new sessions.

## Tool integration

Identify which capabilities are necessary: engine editor/CLI, project build and test commands, screenshot/viewport access, Blender/background rendering, source control, profiling, audio, asset import. Discover installed tools and versions before writing integration code. Prefer local official interfaces or existing integrations; use project-local scripts with structured outputs and reproducible commands if helpful. Do not require ForgeGUI, paid speech tools, or external servers. Do not promise a CLI can inspect scenes if it cannot. For a missing integration, propose the smallest safe adapter, document dependencies and provide a smoke test. Avoid broad access, downloads, secret exposure, or machine-wide configuration without permission.

## Agent coordination and unattended work

Use a coordinator with explicit file/system ownership only when independent tasks justify overhead and subagents exist. Give each worker a bounded task, shared style/contract, acceptance criteria, and permitted tools. Separate art, gameplay, testing and research when useful; avoid concurrent edits to the same files. Coordinator reconciles interfaces and runs integration tests. For small tasks use one agent.

For long runs, identify checkpoints, rollback strategy, allowed project-local actions, stop conditions and user-review gates. Preapprove only known safe operations through the host's normal mechanisms; never disable security, bypass approvals, or silently expand permissions. Do not claim unattended progress unless actually supported by the environment. Stop on destructive changes, spending, publishing, credential access or repeated failure.

## Reusable workflows

If a task repeats, record its inputs, commands, validation, failure handling and expected output in an existing project script/task or propose a focused reusable skill. Avoid premature automation. If the user asks to create a skill, use the host's skill-creation mechanism when available. Keep useful templates and concise runbooks rather than stuffing them into every prompt.

## Finish

Report the selected engine and platform, actual tool availability, existing docs reused, any added instruction blocks, how to invoke project checks, and unverified prerequisites. Never claim installations or engine actions that did not occur.
