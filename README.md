# Shipshape

<p align="center"><img src="assets/listing-icon.png" width="220" alt="Shipshape lighthouse logo"></p>

**Build better games, not just more code.**

Shipshape is a game-development skill for Claude that helps developers turn an idea into a playable, maintainable game. It challenges consequential weaknesses, asks targeted questions, guides implementation and testing, improves art direction and game feel, and avoids unnecessary context and repeated work. It uses a single entry point with 15 modes and 43 practical development techniques, loading focused guidance only when relevant. The user stays in creative control.

Designed for developers working with engines such as Unreal Engine, Unity, Godot and Roblox Studio. It works with the capabilities your AI host and project actually provide. It does not require ForgeGUI, a paid asset generator, or an additional AI API.

## Install

### Claude directory

If Shipshape becomes available in the Claude directory, install it from the listing in Claude. The directory version is subject to Anthropic's review. This repository is an independent project, not an official Anthropic product.

### Claude Code — GitHub marketplace

Run these commands in a terminal:

```sh
claude plugin marketplace add needIesspage819/shipshape
claude plugin install shipshape@shipshape-marketplace
```

In an open Claude Code session, use:

```text
/shipshape:shipshape help
/shipshape:shipshape design a physics-based arcade game
/shipshape:shipshape build the upgrade system
```

### Load from a local checkout

From a terminal in your game project, point Claude Code at the downloaded or cloned Shipshape folder:

```sh
claude --plugin-dir /path/to/shipshape
```

The plugin exposes the namespaced command `/shipshape:shipshape`. To use the exact `/shipshape` command instead, install **only** the `skills/shipshape` folder as a standalone skill under `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`). Preserve its `references` directory. Do not enable a second copy as a native plugin at the same time.

The standalone skill also follows the Agent Skills directory structure and can be used in compatible agents through their supported skill installation process. This repository is specifically packaged for Claude's native plugin format.

## What Shipshape does

- **Creative judgment:** challenges generic ideas, identifies missing player motivation, establishes a core loop and asks only consequential unanswered questions. Clear, small edits proceed without unnecessary interviews.
- **Implementation:** promotes playable feature slices, modular systems, editable assets, sensible configuration, backups and save reliability.
- **Art and game feel:** establishes a consistent visual direction, UI kit, animation, sound design and responsive feedback. Inspects real assets when the host has the necessary tools.
- **Debugging and efficiency:** prioritizes reproducible evidence, targeted file reads, optional diagnostic logs, bounded retries and context-conscious workflows. It can help compress prompts without dropping requirements.
- **Project continuity:** optionally maintains compact project memory and a short standing guidance block when authorized. It never replaces unrelated project instructions.
- **Release readiness:** covers onboarding, accessibility, real playtesting, promotional assets and measured marketing recommendations. It does not spend money or publish projects on its own.

## Modes

Use `Use Shipshape: <mode> <task>` in a compatible chat, or pass the same arguments to the native Claude Code command. A standalone Claude skill uses `/shipshape <mode> <task>`.

| Mode | Purpose |
|---|---|
| `help` | Show the command menu without editing anything. |
| `setup` | Inspect project structure, discover tools and configure authorized project memory. |
| `design` | Refine the concept, progression, core loop and scope. |
| `prototype` | Plan or build a small, testable mechanic. |
| `build` | Implement, verify and refine a feature. |
| `art` | Improve visuals, editable models, UI, animations and sound. |
| `debug` | Diagnose and fix problems using evidence. |
| `optimize` | Reduce context, token, performance or workflow waste. |
| `prompt` | Rewrite a brief without dropping requirements. |
| `test` | Run available checks and report actual results. |
| `review` | Identify weaknesses and recommend improvements. |
| `launch` | Review release, onboarding and marketing readiness. |
| `status` | Review project progress and identify next steps. |
| `tips` | Explain the 43 techniques. |
| `auto` | Select appropriate workflows from natural language. |

See [coverage](skills/shipshape/references/coverage.md) for the complete mapping of the 43 tips. The [main skill](skills/shipshape/SKILL.md) includes the full routing and intervention rules. Supporting files are loaded selectively, rather than injecting the whole manual into each task.

## Privacy, permissions and limitations

Shipshape is an instructions-only plugin. It bundles Markdown files and static artwork. It has no executable, background hooks, MCP server, dependency installer, telemetry, API key, or independent network service. Installing the bundle does not by itself run an external program, read your game project, transmit its files, or change permission settings.

When invoked, the skill can guide Claude to inspect the current project, use connected tools, or make changes requested by the user. The optional setup workflow can write a small project guidance block and `.shipshape/PROJECT.md` (or reuse existing documentation), which stay wherever the user's project is stored. Project memory is intended to contain durable development decisions, not secrets or personal data. Remove these optional files or their marked guidance block to stop using that local memory. Shipshape itself does not set a retention period or upload project memory elsewhere. Claude's and any connected tool's own permissions, data handling and retention policies still apply.

Shipshape cannot force a model to invoke a skill on every prompt, control the model's token limits or reasoning effort, access unconnected tools, or guarantee test results. Actual behavior depends on the model, engine, project and granted permissions. It is not affiliated with any game engine or asset generator. Report problems using this repository's Issues page if enabled; do not include private project files, credentials or personal information in public reports.

## Validation and development

The public source bundle preserves the workflow files of the earlier universal edition. See [testing notes](TESTING.md) for structural checks and suggested live checks. From the repository root, use a recent Claude Code version and run:

```sh
claude plugin validate --strict .
```

Anthropic's directory runs its own checks during submission. Local validation is not proof of directory approval or model performance.

## License

See [LICENSE](LICENSE) for the proposed MIT license in this release source. The repository owner should confirm the license before publishing the repository.
