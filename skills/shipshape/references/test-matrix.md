# Select only relevant checks

- Build/compile/import: exact command, exit code, warnings, missing dependencies, asset references.
- Gameplay: fresh start, nominal input, edge input, success/failure, reset, progression, no softlocks.
- Physics: boundaries, repeated trials, collision, tunneling, frame-rate independence, reproducibility when required.
- UI: scale/aspect, keyboard/mouse/gamepad/touch as applicable, readable text, focus, back/escape, disabled/loading/empty states.
- Persistence: new save, previous-version save, restart/rejoin, settings change, interrupted save, missing/corrupt data, isolated fixtures.
- Multiplayer: authority, latency/rejoin, disconnect, concurrent interactions; do not use live production data for destructive tests.
- Assets: scene collision, normals, UVs, materials, alignment, Z-fighting, clipping, texture and triangle budgets, import/export; inspect actual renders when possible.
- Performance: baseline and after change, representative hardware/device, frame time/memory/load time, avoid fabricated measurements.
- Regression: verify the closest existing feature, run broader tests only when changes cross system boundaries.
- Evidence log: expected vs observed; command or reproduction steps; result pass/fail/not run; screenshot/log location; remaining limitation.
