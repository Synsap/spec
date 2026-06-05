# Agent Compatibility List

This file defines the canonical list of AI agent platform IDs used in the `platform_target` and `platform_versions` fields of Synsap manifests. It is maintained via RFC — new platforms are added by opening an RFC.

---

## Registered agents

| Agent ID | Product | Vendor | Skill directory | Prompts directory | Agents directory | Rules path | Commands directory | MCP config file | Min version tested |
|---|---|---|---|---|---|---|---|---|---|
| `claude-code` | Claude Code | Anthropic | `.claude/skills/` | `.claude/prompts/` | `.claude/agents/` | `.claude/rules/` (dir) | `.claude/commands/` | `.mcp.json` | 1.0 |
| `codex-cli` | Codex CLI | OpenAI | `.codex/skills/` | — | — | — | — | `~/.codex/config.toml` ¹ | 0.8 |
| `cursor` | Cursor | Anysphere | `.cursor/skills/` | — | `.cursor/agents/` | `.cursor/rules/` (dir) | `.cursor/commands/` | `.cursor/mcp.json` | 0.40 |
| `gemini-cli` | Gemini CLI | Google | `.gemini/skills/` | — | — | — | `.gemini/commands/` | `.gemini/settings.json` ² | 1.0 |
| `copilot` | GitHub Copilot | Microsoft | — | `.github/prompts/` | — | `.github/instructions/` (dir) | — | `.vscode/mcp.json` | * |
| `cline` | Cline | Community | `.cline/skills/` | — | — | `.clinerules` (file) ³ | — | — ⁴ | * |
| `aider` | Aider | Community | `.aider/skills/` | — | — | — | — | — | * |
| `opencode` | OpenCode | SST | `.opencode/skills/` | — | `.opencode/agent/` | — | `.opencode/command/` | `opencode.jsonc` ⁵ | * |
| `kiro` | Kiro | AWS | `.kiro/skills/` | — | — | `.kiro/steering/` (dir) ⁶ | — | — ⁷ | * |
| `junie` | JetBrains Junie | JetBrains | `.junie/skills/` | — | — | `.junie/guidelines.md` (file) ³ | — | — | * |
| `generic` | Generic (`.agents/`) | — | `.agents/skills/` | `.agents/prompts/` | `.agents/agents/` | `.agents/rules/` (dir) | `.agents/commands/` | `.agents/mcp.json` | — |


`*` = any version; compatibility not formally tested

**Rules path notation:**
- `(dir)` — Synsap drops one file per rule package into the directory. Clean install and uninstall.
- `(file)` — Synsap appends a fenced block per rule package into the file on install and removes it on uninstall. The CLI must treat these as append-targets, not drop-in destinations.

**Footnotes:**
1. Codex CLI stores MCP config in `~/.codex/config.toml`. Project-level override path not yet confirmed.
2. Gemini CLI stores MCP config in `.gemini/settings.json` under the `mcpServers` key.
3. File-based rules path — see `(file)` notation above.
4. Cline manages MCP servers via VS Code extension settings. No project-level MCP config file is currently supported.
5. OpenCode stores MCP config in `opencode.jsonc` at the project root under the `"mcp"` key.
6. Kiro's persistent context mechanism is called "steering". `.kiro/steering/*.md` files are injected into every session — the direct equivalent of Synsap rules.
7. Kiro supports MCP servers but the project-level config file path is not yet confirmed in public documentation.

---

## How the CLI uses this list

When `synsap install` runs, it detects which agent directories exist in the current project and home directory. It maps detected directories against this list and installs packages to all selected targets simultaneously.

Detection order:
1. `--platform <id>` flag (explicit override, skips platform prompt)
2. `platforms:` in `.synsap/config.yaml` (project-level preference, skips platform prompt)
3. Auto-detect from known directories (table above), including `.agents/` → `generic`
4. If multiple platforms are detected and neither of the above applies, the CLI prompts the user to select which platforms to install to before proceeding

`generic` (`.agents/`) is a co-equal detected platform, not a special fallback. If `.agents/` exists alongside `.claude/`, both are offered in the platform prompt and both are installed to if selected.

---

## Adding a new agent

To add a new agent runner to this list, open an RFC with:

- The agent ID (lowercase, hyphen-separated)
- The product name and vendor
- The skill directory path (project-scoped preferred; note if global-only)
- The prompts directory path, if the platform supports a prompt library directory (use `—` if not)
- The agents directory path, if the platform supports named subagents (use `—` if not)
- The rules path, marked `(dir)` or `(file)` — see notation above (use `—` if not supported)
- The commands directory path, if the platform supports installable command scripts (use `—` if not)
- The MCP config file path, if the platform supports MCP server configuration (use `—` if not)
- Evidence of the agent reading SKILL.md or a compatible format
- The minimum version that supports skills

The agent does not need to implement the full Synsap CLI — it only needs to read skill files from its skill directory. Agents that implement `synsap` as a native command may add themselves to the **first-class** section below once verified.

---

## First-class CLI integrations

These agents expose `synsap` commands natively within their interface:

| Agent | Command | Notes |
|---|---|---|
| *(none yet — to be added as integrations ship)* | | |

---

*Last updated: May 2026 (Gap 6 — capability matrix research). RFC required to modify this file.*
