# RFC-0002 — CLI Specification — `synsap`

| Field | Value |
|---|---|
| RFC | 0002 |
| Title | CLI Specification — `synsap` |
| Status | **Draft** |
| Depends on | RFC-0001 |
| Created | May 2026 |
| Discussion | [github.com/synsap/spec/discussions/2](https://github.com/synsap/spec/discussions/2) |

---

## Abstract

This RFC specifies `synsap` — the official command-line interface for the Synsap registry. The registry is the primary product; the CLI is one of three consumption paths alongside the web UI (RFC-0004) and the registry API (RFC-0003). Its specific value is automated wiring: resolving a package's full dependency tree and installing it into all detected local agent platforms in one command. This RFC covers the complete command surface, dependency resolution algorithm, lockfile format, agent auto-detection, permission UX, publish pipeline, configuration, authentication, and the plugin API for IDE and agent integrations.

---

## Motivation

Four specific problems exist in the current ecosystem that no existing tool addresses:

**GitHub is not a registry.** Existing CLIs install from GitHub shorthand. This means no versioning guarantees, no namespace isolation, no security scanning, no deprecation, and no integrity verification. You're fetching from a live branch — the package can change under you.

**No dependency resolution.** Every existing CLI installs one skill at a time. There is no concept of a skill depending on another skill, or an agent bundling multiple skills. Users assemble stacks manually.

**No permission review before install.** You run an install command, it copies files to disk. No review of what shell commands the skill will execute or what network domains it accesses.

**No multi-agent install coordination.** If you use Claude Code and Cursor, you run the install command twice and hope both receive identical files. No tool installs to all your active agents in one command.

---

## Install

```bash
# Install globally via npm
npm install -g synsap

# Or use without installing via npx
npx synsap <command>

# Example
synsap install @acme/fullstack-engineer
```

---

## Design principles

1. **Opinionated defaults, escapable everywhere.** The happy path requires zero flags. Every default can be overridden.
2. **Fail loudly, succeed quietly.** Errors are clear and actionable. Success is silent. `--verbose` for those who want it.
3. **No network calls without consent.** The CLI never calls the registry without the user initiating it. No background update checks.
4. **Deterministic by default.** Given the same lockfile and registry state, two installs on different machines produce identical files.
5. **Transparent about what it's doing.** Every file written, every permission granted is shown. `--dry-run` available on every mutating command.
6. **Never break existing setups.** The CLI detects agent skill directories and installs into them. It never moves, renames, or deletes existing skill files it didn't create.

---

## UX benchmark — the happy path

```
$ synsap install @acme/fullstack-engineer

Resolving @acme/fullstack-engineer@3.2.0...

  Detected platforms
  [1] claude-code  .claude/
  [2] cursor       .cursor/
  [3] generic      .agents/

Install to all? [Y] or enter numbers to deselect (e.g. 1,2): 1,2

  Dependencies
  ├── prompts/  @acme/code-reviewer@1.3.2
  │             @acme/commit-writer@2.0.1
  ├── skills/   @acme/react-expert@4.1.0
  │             @acme/docker-deployer@2.1.0
  │             @community/git-workflow@1.5.3
  └── mcp/      filesystem · github · postgres

  Permissions requested
  ◉ filesystem  read-write  ./  ~/.docker/
  ◉ shell       docker  kubectl  git  npm
  ◉ network     *.amazonaws.com  *.gcr.io

  Missing environment variables
  ✗ GITHUB_TOKEN  (required)  →  docs.github.com/en/authentication

Install 8 packages and grant 3 permissions? [Y/n] y

  ✓ @acme/code-reviewer@1.3.2       → .claude/skills/
  ✓ @acme/react-expert@4.1.0        → .claude/skills/
  ✓ @acme/docker-deployer@2.1.0     → .claude/skills/
  ✓ @acme/code-reviewer@1.3.2       → .cursor/skills/
  ✓ MCP: filesystem                 → .mcp.json
  ✓ MCP: github                     → .mcp.json

  ⚠ GITHUB_TOKEN not set — github MCP tool will be unavailable
    Set it with: export GITHUB_TOKEN=<token>

Done in 1.4s  ·  wrote synsap.lock
```

---

## Command reference

### Package management

#### `synsap install [packages...]`

Install one or more packages and their full dependency tree. With no arguments, installs everything declared in `synsap.json`.

| Flag | Description |
|---|---|
| `--platform <id>` | Install only to this platform (e.g. `claude-code`, `cursor`). Skips platform selection prompt. Comma-separate for multiple: `--platform claude-code,cursor`. |
| `--global, -g` | Install to global skill directory. |
| `--save` | Add to `synsap.json` dependencies (default when `synsap.json` exists). |
| `--frozen-lockfile` | Fail if `synsap.lock` would be modified. Use in CI. |
| `--yes, -y` | Skip both the platform selection prompt and the permission confirmation prompt. Installs to all detected platforms. |
| `--dry-run` | Show what would be installed without writing files. |
| `--pin` | Pin to exact version instead of semver range. |

```bash
synsap install @acme/fullstack-engineer
synsap install @acme/code-reviewer @community/git-workflow
synsap install @acme/skill@2.1.0          # exact version
synsap install                             # from synsap.json
```

#### `synsap remove <packages...>`

Remove installed packages. Also removes orphaned dependencies. For `bundle` packages, all inline skills installed by the bundle are removed alongside it unless another installed package also depends on them.

#### `synsap update [packages...]`

Update packages to their latest version within the declared semver range.

| Flag | Description |
|---|---|
| `--latest` | Update beyond declared range. Rewrites `synsap.json`. |
| `--interactive` | Confirm each update individually. |

#### `synsap list`

List all installed packages with versions, install targets, and dependency relationships.

#### `synsap search <query>`

Search the registry by name, description, and tags.

| Flag | Description |
|---|---|
| `--type <prompt\|skill\|bundle\|rule\|mcp\|command\|agent>` | Filter by package type. |
| `--platform <id>` | Filter to packages compatible with this platform. |
| `--limit n` | Number of results (default 10, max 50). |
| `--json` | Output as JSON. |

#### `synsap info <package>`

Show full details of a package: description, all versions, dependencies, permissions, and security scan result.

---

### Publishing

#### `synsap publish`

Publish the package in the current directory. Reads `manifest.yaml`, validates, runs security scan, packages as tarball, and uploads.

| Flag | Description |
|---|---|
| `--tag <tag>` | Publish under a dist-tag (default: `latest`). |
| `--dry-run` | Run all validation and scanning without uploading. |
| `--access public\|restricted` | Visibility. |

#### `synsap deprecate <package@version> <message>`

Mark a version as deprecated. Does not remove it — existing installs keep working. New installs show a warning.

#### `synsap unpublish <package@version>`

Remove a version. Only permitted within 72 hours of publish and if zero installs recorded.

---

### Scaffolding

#### `synsap init [--type prompt|skill|bundle|rule|mcp|command|agent]`

Scaffold a new package in the current directory. Interactive questionnaire generates `manifest.yaml`, `README.md`, and the appropriate content file.

| Flag | Description |
|---|---|
| `--from-skill <path>` | Generate manifest from existing SKILL.md. |
| `--from-rule <path>` | Generate manifest from existing RULE.md. |
| `--from-mcp <config>` | Generate manifest from an existing MCP server config entry (JSON). |
| `--from-github <url>` | Scaffold from a GitHub-hosted skill directory. |
| `--yes, -y` | Use all defaults without prompting. |

---

### Security & auditing

#### `synsap audit`

Run a security audit on all installed packages. Checks against the registry's vulnerability database.

| Flag | Description |
|---|---|
| `--fix` | Automatically update packages with available fixes. |
| `--json` | Output as JSON for CI integration. |
| `--level <l>` | Minimum severity: `info \| low \| medium \| high \| critical` |

#### `synsap audit permissions`

Show a consolidated view of all permissions granted by installed packages.

---

### Account

#### `synsap login`

Authenticate via GitHub OAuth. Opens browser for OAuth flow. Stores token in OS keychain.

#### `synsap logout` / `synsap whoami`

Remove credentials / show authenticated user.

---

## Dependency resolution algorithm

1. **Parse the request.** Fetch manifest for the latest version matching the requested range.
2. **Build the dependency graph.** Recursively fetch manifests for all declared dependencies. Build a directed acyclic graph. Cache manifests locally. For `bundle` packages, expand all inline components (skills, prompts, agents, rules) as direct install targets.
3. **Version resolution.** For each package, find the highest version satisfying all ranges declared by dependents.
4. **Conflict detection.** If two dependents require non-overlapping ranges, report a conflict. Never silently install two versions.
5. **Permission aggregation.** Collect and deduplicate all permissions, hook scripts, runtime hooks, and MCP server declarations across the full install set. Present unified set for review.
6. **Integrity verification.** Fetch each tarball. Verify SHA-256 against registry checksum. Abort if any checksum fails.
7. **Install to targets.** Write each component type to its platform directory (see `AGENTS.md`). For MCP servers: merge each declared server into the platform's MCP config file using reference counting — if the server name already exists from a previously installed package, add the new package to `declared_by` without duplicating the config entry.
8. **Merge runtime hooks.** For each bundle that declares `runtime_hooks`, merge the platform-namespaced hook definitions into the platform's hook settings file.
9. **Run hooks.** For each installed package that declares `hooks.post-install`, execute the script. Roll back the install if the hook exits non-zero.
10. **Lock.** Write resolved graph with pinned versions and checksums to `synsap.lock`.

### Version conflict output

```
✗ Version conflict

  @acme/git-workflow
  ├── @acme/fullstack-engineer requires  ^1.5
  └── @company/devops-agent   requires  ^2.0

  These ranges do not overlap. Choose a resolution:

  [1] Use @acme/git-workflow@1.5.3  (satisfies fullstack-engineer)
  [2] Use @acme/git-workflow@2.0.1  (satisfies devops-agent)
  [3] Check for updates to @acme/fullstack-engineer
  [4] Abort

Choice [1-4]:
```

---

## Lockfile — `synsap.lock`

The lockfile records the exact resolved state of every installed package.

> **Always commit `synsap.lock` to version control.** Team members and CI run `synsap install` with the lockfile and get an identical install.

```yaml
# synsap.lock — generated by synsap. Do not edit manually.
synsap_lock_version: 1

packages:
  "@acme/fullstack-engineer@3.2.0":
    resolved: "https://registry.synsap.ai/v1/tarballs/..."
    integrity: "sha256-abc123def456..."
    type: agent
    dependencies:
      prompts:
        "@acme/code-reviewer": "1.3.2"
      skills:
        "@acme/react-expert":      "4.1.0"
        "@community/git-workflow": "1.5.3"
      mcp_servers:
        filesystem: "declared"
        github: "declared"

  "@acme/code-reviewer@1.3.2":
    resolved: "https://registry.synsap.ai/v1/tarballs/..."
    integrity: "sha256-xyz789..."
    type: prompt
    installed_by: ["@acme/fullstack-engineer@3.2.0"]

  "@obra/superpowers@5.1.0":
    resolved: "https://registry.synsap.ai/v1/tarballs/..."
    integrity: "sha256-abc456..."
    type: bundle
    inline_skills:
      - "@obra/superpowers/brainstorming"
      - "@obra/superpowers/test-driven-development"
      - "@obra/superpowers/systematic-debugging"

mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@anthropic/mcp-server-filesystem@1.2.0"]
    declared_by:
      - "@acme/fullstack-engineer@3.2.0"
      - "@obra/superpowers@5.1.0"   # both packages declared this server; removed only when both are uninstalled

install_targets:
  - agent: claude-code
    skill_dir: ".claude/skills/"
  - agent: cursor
    skill_dir: ".cursor/skills/"

generated_at: "2026-05-20T10:00:00Z"
synsap_version: "1.0.0"
```

---

## Agent auto-detection

```
Detection order (highest priority first):
  1. --platform flag                 (explicit override, skips prompt)
  2. .synsap/config.yaml platforms:  (project-level preference, skips prompt)
  3. Auto-detect known directories:
     .claude/    → claude-code
     .codex/     → codex-cli
     .cursor/    → cursor
     .gemini/    → gemini-cli
     .github/    → copilot
     .kiro/      → kiro
     .junie/     → junie
     .cline/     → cline
     .agents/    → generic
```

### Platform selection prompt

When multiple platforms are detected and `--platform` is not specified, the CLI prompts the user to confirm which platforms to install to before proceeding. This prompt is skipped when:

- `--platform <id>` is provided (uses only the specified platform)
- `platforms:` is set in `.synsap/config.yaml` (uses only the configured list)
- `--yes` / `-y` flag is set (installs to all detected platforms)
- `CI=true` environment variable is set (installs to all detected platforms)
- Only one platform is detected (no choice to make)

```
  Detected platforms
  [1] claude-code  .claude/
  [2] cursor       .cursor/
  [3] generic      .agents/

Install to all? [Y] or enter numbers to deselect (e.g. 1,2):
```

- Press `Y` or `Enter` → installs to all detected platforms
- Enter a comma-separated subset (e.g. `1,2`) → installs to those platforms only
- The selection is not persisted — use `.synsap/config.yaml` to make it permanent

### `generic` platform

`generic` is the platform ID for `.agents/` — the agent-agnostic Synsap directory. It is auto-detected when `.agents/` exists in the project root, and can be explicitly configured via `platforms:` in `.synsap/config.yaml`. It is treated as a co-equal target alongside named platforms; one fetch, all selected targets.

The full `.agents/` directory structure mirrors the named platforms:

```
.agents/
├── skills/
├── prompts/
├── agents/
├── rules/
├── commands/
└── mcp.json
```

Any tool not on the registered platform list can consume Synsap packages by reading from `.agents/`.

Multi-platform install — one fetch, multiple targets:

```
Installing @acme/react-expert@4.1.0 → claude-code  cursor...
  ✓ downloaded  (1 fetch, 2 targets)
  ✓ → .claude/skills/react-expert/
  ✓ → .cursor/skills/react-expert/
```

---

## Install prompts

`synsap install` has two sequential prompts when running interactively.

### Prompt 1 — Platform selection

Shown when multiple platforms are detected. See [Platform selection prompt](#platform-selection-prompt) above.

### Prompt 2 — Permission confirmation

Shown after platform selection. Lists all packages, permissions, and missing environment variables.

The permission prompt appears on:
- First install of a package
- When an update adds new permissions not previously granted

It is skipped on:
- Reinstall from lockfile
- `synsap install --yes` (skips both prompts)
- CI environments (`CI=true` env var, skips both prompts)

Packages with `shell: enabled: true` or `hooks` declared default the prompt to `N` (deny). The user must explicitly type `y`.

---

## Publish pipeline

```
1. Local validation             ~0s    (manifest schema, file existence)
2. Upload to registry           ~1–3s  (tarball + manifest)
3. Pre-scan checks              ~1s    (integrity, size, name collision)
4. L1 deterministic scan        ~2s
5. L2 heuristic analysis        ~5–8s
6. L3 LLM semantic analysis     ~15–45s
7. Score calculation            ~0.1s
8. Result dispatch
   → PASS/WARN: package becomes public
   → FAIL: publisher notified with findings
```

---

## Configuration

### `.synsap/config.yaml`

```yaml
platforms:
  - claude-code
  - cursor

registry: "https://registry.synsap.ai"

frozen_lockfile: false
yes: false
```

### Scope routing for private registries

```yaml
registries:
  "@mycompany": "https://registry.mycompany.internal/v1"
  default:       "https://registry.synsap.ai/v1"

registry_tokens:
  "registry.mycompany.internal": "${SYNSAP_PRIVATE_TOKEN}"
```

---

## Authentication

```bash
# Interactive login (opens browser)
synsap login

# CI — use environment variable
export SYNSAP_TOKEN=synsap_live_xxxxxxxxxxxx
synsap publish   # picks up token automatically
```

Tokens are stored in the OS keychain (macOS Keychain, GNOME Keyring, Windows Credential Manager). Never stored in plaintext files.

---

## Plugin system

### JS/TS SDK

```typescript
import { Synsap } from "@synsap/sdk";

const synsap = new Synsap({
  cwd: process.cwd(),
  registry: "https://registry.synsap.ai",
  token: process.env.SYNSAP_TOKEN,
});

const result = await synsap.install("@acme/fullstack-engineer", {
  platform: "claude-code",
  skipPermissionPrompt: true,
});
```

### GitHub Action

```yaml
name: Sync agent packages
on:
  push:
    paths: [synsap.json, synsap.lock]

jobs:
  install:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: synsap/action@v1
        with:
          frozen-lockfile: true
```

---

## Tech stack

| Layer | Choice | Rationale |
|---|---|---|
| Language | TypeScript | Type safety for the resolver; native npm publish |
| Runtime | Node.js >=20 | LTS, broad install base, native fetch API |
| CLI framework | @oclif/core | Plugin system included |
| YAML parsing | js-yaml | 1.4B weekly downloads on npm |
| Checksum | Node crypto (built-in) | No external dependency |
| Keychain | keytar | Cross-platform OS keychain |
| Tests | Vitest | Fast, native TS support |
| Distribution | npm (global + npx) | Zero-friction for any Node developer |

---

## Unresolved questions

1. **`synsap.json` is referenced but not defined.** The install command, `--save` flag, and GitHub Action all reference a `synsap.json` project manifest (analogous to `package.json`) but its format is unspecified. Is it a separate file from `manifest.yaml`? Who creates it — `synsap init`, `synsap install --save`, or the user? This needs a dedicated section before implementation.

2. **Should `synsap` ship a built-in offline cache?** npm maintains a `~/.npm` cache. Should `synsap` do the same?

3. **Should the CLI be Node-only or offer a native binary?** A Rust binary would be faster and require no Node.js install. Higher implementation complexity.

4. **How should MCP tool version pinning work?** MCP tools installed via `npx ... @latest` are outside the integrity model. How do we pin them?

5. **How do we handle agents that exceed usage limits mid-task?** Pause and notify, or silently fail?

6. **What is the behaviour when project and global installs conflict?** Project install wins — emit info message.

---

*RFC-0002 · CLI Specification — `synsap` · Draft · May 2026*
