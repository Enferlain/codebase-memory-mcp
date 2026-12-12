# Using the Local Fork from Other Agent Environments

This is the living setup guide for exposing the locally built
`codebase-memory-mcp` fork to Codex, Claude Code, Antigravity/`agy`, Hermes, and
other MCP clients on the same WSL/Linux account.

Last installed and verified: **2026-12-12**

- Binary: `/home/imi/.local/bin/codebase-memory-mcp`
- Expected SHA-256: `a364cffe94d2f624d5aff55c9c6add4e2c26b16316ea44b36c13e1078a7ee3f9`
- Version: `0.13.0-fork.2`
- Source checkout: `/home/imi/Projects/codebase-memory-mcp`
- Source branch: `fork/v0.13.0-patches`
- Source baseline: upstream v0.13.0 (`297cc707`) with three local changes

See [FORK_UPSTREAM_GAPS.md](FORK_UPSTREAM_GAPS.md) for the fixes and known
limitations carried by this build.

## Important model

This is a local stdio MCP server, not an HTTP URL. Each agent launches the same
absolute executable. Those frontends coordinate through one per-account daemon
and the same graph cache, normally `~/.cache/codebase-memory-mcp`.

All active clients must use the exact same binary bytes, coordination ABI, and
canonical `CBM_CACHE_DIR`. A client pointed at an old build will be refused
rather than silently sharing incompatible state.

The `/home/imi/...` path works only for clients running as this user inside the
same WSL/Linux environment. A native Windows client, container, remote host, or
different account needs a compatible binary and its own absolute path. Do not
expect a Windows process to execute this Linux ELF directly or a remote client
to see this account's graph cache automatically.

## Verify the installed build

```bash
command -v codebase-memory-mcp
sha256sum /home/imi/.local/bin/codebase-memory-mcp
/home/imi/.local/bin/codebase-memory-mcp --version
/home/imi/.local/bin/codebase-memory-mcp daemon status
```

The checksum should match the value at the top of this file. At this snapshot,
the installed executable reports `0.13.0-fork.2`; the daemon build fingerprint
starts with `a364cffe94d2`.

## WSL client setup

The six harnesses share one skill body. Each harness has its own discovery
path. The managed instruction contains one line.

> For structural codebase exploration, use the installed `codebase-memory` skill.

| Client | Global pointer | Skill directory under home |
| --- | --- | --- |
| Codex | `.codex/AGENTS.md` | `.agents/skills` |
| Claude Code | `.claude/CLAUDE.md` | `.claude/skills` |
| OpenCode | `.config/opencode/AGENTS.md` | `.config/opencode/skills` |
| OMP | `.omp/agent/AGENTS.md` | `.omp/agent/skills` |
| Antigravity CLI and VS Code extension | `.gemini/AGENTS.md` | `.gemini/config/skills` |
| Hermes | Existing `pre_llm_call` context hook | `.hermes/skills` |

Refresh the WSL setup with the installed fork. Preview without writes by
adding `--dry-run` to the first command. Check for local skill edits before
using `--force`. The second command refreshes only the Hermes skill, preserving
its existing MCP alias and hook. Run it only after the first command succeeds.

```bash
codebase-memory-mcp install --skip-binary --hooks --force \
  --clients=claude,codex,opencode,antigravity,omp -y &&
install -Dm600 "$HOME/.agents/skills/codebase-memory/SKILL.md" \
  "$HOME/.hermes/skills/codebase-memory/SKILL.md"
```

Keep the client list explicit. Auto-detection can find Gemini CLI via PATH
or its settings file. Selecting `gemini` installs its own integration and
writes full guidance to `~/.gemini/GEMINI.md`. The `vscode` token targets
Copilot. Use `antigravity` for Google's VS Code extension.

Restart clients after installation. Codex may require re-trusting changed
commands in `/hooks`. Use `opencode mcp list` to check OpenCode. The
`OMP_PROFILE` and `PI_CODING_AGENT_DIR` settings can select a different OMP
agent directory.

## Generic JSON configuration

Use this in clients whose MCP configuration has an `mcpServers` object:

```json
{
  "mcpServers": {
    "codebase-memory-mcp": {
      "command": "/home/imi/.local/bin/codebase-memory-mcp",
      "args": []
    }
  }
}
```

Merge the entry into the existing object; do not replace other servers. Start a
new agent session after changing the file. Existing sessions generally do not
discover newly configured tools dynamically.

## Codex

User config: `$CODEX_HOME/config.toml`, normally `~/.codex/config.toml`.

```toml
[mcp_servers.codebase-memory-mcp]
command = "/home/imi/.local/bin/codebase-memory-mcp"
args = []
```

This machine is already configured at `/home/imi/.codex/config.toml`. Restart
Codex after editing or replacing the binary.

## Claude Code

Use the generic JSON entry in either:

- `~/.claude.json` for this user's sessions; or
- `.mcp.json` in a repository for project-local configuration.

This machine's `~/.claude.json` is already pointed at the local binary. Restart
Claude Code, then use `/mcp` to confirm the server and its graph tools are
present.

An `hcom claude` launch does not proxy MCP itself: the launched Claude client
still needs to read a Claude configuration containing this entry.

## Antigravity in VS Code and agy

Both use the effective user's `~/.gemini/config/mcp_config.json`. The WSL
extension and CLI use the Linux executable. Native Windows has a separate
home and executable. A worker launched by `hcom agy` needs access to the
same WSL home to see the same settings.

The fork writes its pointer to `~/.gemini/AGENTS.md`. It leaves Gemini CLI
settings and `GEMINI.md` alone when only Antigravity is selected. If migrating
an older install, remove the old CBM marker block in `GEMINI.md` once. Preserve
any surrounding instructions.

On POSIX, the installer adds a `codebase-memory-mcp` group to
`~/.gemini/config/hooks.json`. The `SessionStart` command supplies project
identity and graph guidance via `injectSteps` when the CBM daemon is available.
It does not reindex on edit or intercept searches. The
[Antigravity hook contract](https://antigravity.google/docs/hooks/?tab=cli)
defines this event for new conversations. Check coverage again after edits.
Use `--no-hooks` to remove the matching command. That flag also changes the
saved hook preference for later installs.

## Hermes

This account has an enabled `codebase-memory` alias in
`~/.hermes/config.yaml` and a `pre_llm_call` hook. Keep that alias. The
upstream YAML editor cannot reconcile this particular configuration.
Hermes reads project-level `AGENTS.md` files. Keep the skill under its
profile's `skills/` directory and leave `SOUL.md` alone.

## Other MCP clients

For a JSON-based client, start with the generic entry above and use the client's
documented user or project MCP file. The upstream README lists common locations,
including:

| Client | Typical configuration |
| --- | --- |
| Gemini CLI | `~/.gemini/settings.json` |
| OpenCode | `$OPENCODE_CONFIG` or its global config |
| VS Code Copilot | platform `Code/User/mcp.json` |
| Cursor | `~/.cursor/mcp.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Kiro | `$KIRO_HOME/settings/mcp.json` |
| Qwen Code | `~/.qwen/settings.json` |
| GitHub Copilot CLI | `$COPILOT_HOME/mcp-config.json` |
| Kimi Code CLI | `$KIMI_CODE_HOME/mcp.json` |

Client schemas differ. Preserve the surrounding file format and existing
servers; only the executable path and empty argument list are universal.

For an ephemeral container or remote worker, mounting only the host socket is
not a supported substitute for installing a compatible binary. Either run the
agent in this same environment or copy/build the fork for the target and let it
use a separate cache.

## Give agents a useful operating policy

MCP registration exposes tools, but it does not guarantee that an agent will
prefer them. Put a short policy in that client's durable instruction file:

1. At session start, use `list_projects` or `index_status` to identify the
   current project and generation.
2. Prefer `search_graph`, then `trace_path`, then `get_code_snippet` for
   structural code discovery.
3. Use exact qualified names after resolving ambiguity.
4. Call `check_index_coverage` for every material evidence path before negative
   or exhaustive claims; inspect any reported gaps in source.
5. Fall back to `rg` for literals, non-code files, or graph gaps.

The complete maintained policy lives in this repository's integration
templates. Manual MCP registration does not install those skills, hooks, or
agent definitions automatically.

## Index and query without an agent

The one-shot CLI is useful for confirming that a new environment sees the same
binary and graph data:

```bash
codebase-memory-mcp cli list_projects
codebase-memory-mcp cli index_repository --repo-path /absolute/path/to/repo
codebase-memory-mcp cli search_graph \
  --project project-name \
  --name-pattern '.*Handler.*' \
  --label Function
codebase-memory-mcp cli trace_path \
  --project project-name \
  --function-name exact.qualified.name \
  --direction both
```

For list-valued CLI arguments, repeat the flag:

```bash
codebase-memory-mcp cli trace_path \
  --project project-name \
  --function-name exact.qualified.name \
  --edge-types CALLS \
  --edge-types OVERRIDE
```

## Installing a newer local build

After validating the release, save a rollback copy of the current executable.
Preview the binary upgrade and inspect the target directory and index policy.

```bash
build/c/codebase-memory-mcp install --force --skip-config --dir="$HOME/.local/bin" --dry-run
build/c/codebase-memory-mcp install --force --skip-config --dir="$HOME/.local/bin" -y
```

Check the installed checksum and version, compare project registrations, and
refresh indexes used for validation. Reconnect MCP clients after the swap.
Keep each client pointed at the same installed path.

## Environment variables

Usually no environment block is needed. If one is added, keep daemon-wide
values consistent in every client:

| Variable | Use |
| --- | --- |
| `CBM_CACHE_DIR` | Moves graph/config storage from `~/.cache/codebase-memory-mcp`; all active clients must resolve to the same canonical directory. |
| `CBM_RUNTIME_DIR` | Moves the private daemon rendezvous directory when the default `/tmp` ancestry is unsuitable; use the same value everywhere. |
| `CBM_ALLOWED_ROOT` | Restricts a particular MCP session to repositories below one root; this may intentionally differ per client. |
| `CBM_LOG_LEVEL` | Controls logging; daemon-owned settings come from the client that starts the daemon. |

When changing daemon-owned values, close all clients, stop the daemon, update
every relevant config, and start a fresh session.

## Troubleshooting

### The client shows no tools

- Confirm the absolute binary exists and is executable.
- Validate the client's JSON/TOML/YAML rather than replacing the whole file.
- Restart the entire client, not only the conversation.
- Run `daemon status` and inspect
  `~/.cache/codebase-memory-mcp/logs/cbm-daemon.log`.

### The build is rejected as incompatible

Another client or CLI command is using different binary bytes or a different
cache root. Close every CBM-backed client, wait for commands to finish, stop the
daemon, verify that no old CBM process remains, and restart from the one intended
binary. Do not delete rendezvous files while a live daemon exists.

### The repository is missing

Run `list_projects`, then index the absolute repository path once. Auto-sync and
watchers maintain a known project after that. A clean coverage result means only
that no gap was recorded; it is not proof of complete extraction.

### Different environments see different projects

Check the effective user, `HOME`, `CBM_CACHE_DIR`, and platform. Clients in the
same WSL account normally share the default cache. Containers, native Windows,
SSH hosts, and isolated profiles normally do not.

## Maintenance checklist

When a new client is added or the fork build changes:

1. Verify its effective home and MCP config path.
2. Point it at the one installed absolute binary.
3. Preserve existing servers and environment settings.
4. Restart and confirm tool discovery.
5. Run `list_projects` and one exact `search_graph` query.
6. Confirm `daemon status` reports the expected build.
7. Record the client and any special profile path in this document.
