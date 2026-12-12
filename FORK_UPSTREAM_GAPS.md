# Local changes on v0.13.0

Branch `fork/v0.13.0-patches` starts at upstream `297cc707`. The previous
fork and audit are available at `49685e79`. See [client setup](LOCAL_MCP_CLIENT_SETUP.md)
for the installed executable.

## Python call resolution

A weak short-name guess from outside a Python `tests/` directory can point to
a test double. Suppress that plain CALLS edge in both indexing paths. Keep
explicit imports and calls from tests. The guard deliberately matches a
directory component named `tests` only. It leaves `test/`, `spec/`, and
standalone `test_*.py` conventions alone.

The fork uses index semantics version 1000024. Refresh existing indexes
before using them to check the guard. On the archived sd-scripts snapshots
`9c4d7add` and `c6367d93`, the release comparison removed five and fourteen
calls respectively, all into tests directories. Neither snapshot gained calls.
The newer snapshot had eleven such edges from library code, all removed.

## Tracing implementations

Use upstream `include_overrides` for separate possible callees. To traverse
through an implementation, explicitly request both CALLS and OVERRIDE.
Calls follow the requested direction and overrides work in both directions.
Each edge costs one hop. The start is excluded from mixed results on cycles.
Ordinary CALLS traversal retains upstream recursion behavior.

Add `topology` to see typed edges touching the current page. Edges retain
their stored orientation. JSON includes parsed properties and confidence
when available. Tree output keeps the properties string. Tight budgets can
drop optional output.

```bash
codebase-memory-mcp cli trace_path --project home-imi-Projects-sd-scripts \
  --function-name _run_epoch_steps --direction outbound --depth 2 \
  --edge-types CALLS --edge-types OVERRIDE --topology --format json \
  --max-output-tokens 12000
```

Upstream covers the tested guarded-import and nested Python cases. The
older sibling-mixin inference remains out of scope. Tracing follows recorded
relationships and cannot recover a missing override.

## Harness configuration

The fork uses the short skill activation pointer for Claude Code, Codex,
OpenCode, OMP and Antigravity. Antigravity gets the shared skill in
`~/.gemini/config/skills`, an `AGENTS.md` pointer and a POSIX startup hook.
Its hook translates CBM session context into the Antigravity
`injectSteps` format. The installer preserves unrelated named hook groups
and refuses to overwrite a customized group. See the [WSL client setup](LOCAL_MCP_CLIENT_SETUP.md)
for the selected clients, migration and the Hermes alias.

## Rebuild on NixOS

```bash
nix-shell -p zlib --run 'make -f Makefile.cbm -j22 CFLAGS_EXTRA="-DCBM_VERSION=\\\"0.13.0-fork.2\\\"" cbm build/c/test-runner'
build/c/test-runner cli cli_b subprocess mcp graph_mem store_search pipeline_d
```

The subprocess tests check the exact native PATH separately because Nix's
shell can append directories during startup.
