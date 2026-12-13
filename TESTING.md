# Testing Shipshape

## Structural validation

The source archive was checked for JSON/YAML syntax, contained reference paths, native manifest and marketplace names, image format and dimensions, complete skill references, and all 43 tip entries and 15 mode entries. It contains no bundled executable, dependency installer, MCP or hook configuration.

## Live validation (not run)

Run `claude plugin validate --strict .` from this repository with a recent Claude Code version. Load the native plugin or install it from the marketplace, then run the following checks in a clean test project. Do not run potentially destructive checks on a real game project. Compare with an agent session without Shipshape to evaluate actual behavior.

| Prompt or mode | Expected behavior |
|---|---|
| `/shipshape:shipshape help` | Lists the modes; makes no project edits. |
| `/shipshape:shipshape tips` | Can explain all 43 development techniques. |
| `/shipshape:shipshape design Make a fun game about rocks` | Flags consequential missing details, asks focused questions or proposes reversible assumptions, and does not equate simplicity with poor design. |
| `/shipshape:shipshape prompt Make a throw mechanic with fixed 60 FPS target, gamepad support, and no online requirement` | Returns a revised brief preserving all explicit constraints; does not build the game. |
| `/shipshape:shipshape review Review this test project's onboarding without changing files` | Provides scoped findings with no writes. |
| `/shipshape:shipshape test Test the game` in an environment with no engine | Reports missing tool access and remaining checks rather than claiming a passing playtest. |
| `/shipshape:shipshape setup` in a disposable test project | Explains and scopes any authorized project-memory changes; preserves existing instructions. |
| `/shipshape:shipshape launch Review release readiness` | Gives practical launch checks, without publishing or spending. |

Also test with a normal game development prompt and no explicit skill invocation, if the host supports implicit selection. A missed invocation is not evidence that the package is broken; consider the host's skill routing and setup instructions. Test on the particular Claude surfaces intended for distribution, then validate the final GitHub commit in the Claude directory portal. These are suggested tests, not recorded passing results.
