# Persistent project instructions (opt-in)

Add this marked block to the existing host-supported project instruction file (AGENTS.md, CLAUDE.md, GEMINI.md, or equivalent) only when setup is authorized. Do not overwrite any existing instructions. The paths below are relative to project root; use an existing source of truth instead when appropriate.

```markdown
<!-- shipshape:start -->
## Shipshape game-development workflow
For game tasks, apply the Shipshape skill if available; it selects internal workflows automatically. Ask to "Use Shipshape: help" or use the host-specific skill command (`/shipshape help` in standalone Claude Code, `/shipshape:shipshape help` in native Claude plugin mode) for explicit modes. Read `.shipshape/PROJECT.md` for current decisions. Act directly on clear reversible requests; raise material design, scope, quality, safety or compatibility concerns with a concrete alternative. Ask only consequential unanswered questions; when creative control is delegated, decide and record assumptions. Work in playable slices; keep assets editable, systems modular and tuning centralized. Use actual tools and verify behavior before saying a feature is done. Preserve user edits, checkpoint major changes, use targeted context and bounded retries, and report unverified checks honestly. Never bypass approvals or invent test results. Update project memory only for durable changes.
<!-- shipshape:end -->
```

This block can be removed independently. It is lightweight persistent guidance, not a guarantee of skill invocation.
