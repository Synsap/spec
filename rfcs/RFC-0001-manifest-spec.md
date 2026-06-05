# RFC-0001 — Synsap Manifest Specification

| Field | Value |
|---|---|
| RFC | 0001 |
| Title | Synsap Manifest Specification v1.0 |
| Status | **Draft** |
| Created | May 2026 |
| License | CC0 1.0 (public domain) |
| Discussion | [github.com/synsap/spec/discussions/1](https://github.com/synsap/spec/discussions/1) |
| Replaces | Nothing — this is the founding spec |

---

## Abstract

This RFC defines the Synsap Manifest Specification — the open, versioned format for publishing prompts, skills, bundles, rules, agents, and MCP servers to the Synsap registry. It is the foundational contract of the entire ecosystem: the file you author, the schema the registry validates against, and the metadata all consumers read — whether that is the web UI, the API, or the CLI.

The spec intentionally builds on `SKILL.md` (introduced by Anthropic for Claude Code, December 2025), the most widely adopted skill file format in the current ecosystem. Because all platforms in the Synsap compatibility list are LLM-based readers, a well-structured markdown skill file is interpretable across platforms without format translation — the consumer is a language model, not a parser. This RFC adds the registry layer on top: packaging, versioning, dependency declaration, platform targeting, and the prompt and agent package types that SKILL.md does not cover.

---

## Motivation

The `SKILL.md` standard solves discoverability and portability for skills at the platform level. It does not solve:

- Registry publishing and versioning (no `version` field in the base spec)
- Dependency declaration (a skill cannot declare that it needs another skill)
- The prompt package type (prompts are shared as raw text with no standard format)
- The agent package type (a full agent with its capabilities has no standardised installable format)
- The bundle package type (no way to group and ship multiple skills as a single versioned, named install unit)
- The rule package type (persistent context-injection files like `.cursor/rules/*.mdc` or `.claude/rules/*.md` have no standard installable format)
- The MCP server package type (MCP servers are distributed via GitHub repos with manual setup instructions — no registry, no versioning, no automated config wiring)
- Permission declaration (platforms cannot declare what access they need before install)
- Cross-registry federation (no namespace or scope standard)
- Platform targeting (no way to declare which platforms a package is built for)

This spec adds a thin registry layer on top of SKILL.md. Skill packages default to SKILL.md for broad compatibility with the Claude Code ecosystem. Publishers declare which platforms a package is built for using `platform_target` — the CLI uses this to route installs correctly and skip platforms the package was not designed for. The registry stores the full package tarball without inspecting which file each platform reads; routing is entirely the CLI's responsibility.

### Design goals

- **Minimal surface area.** The core spec is small enough to read in 20 minutes.
- **Human-writable.** YAML, not JSON. Multi-line strings for prompt content. Comments supported.
- **Platform-agnostic.** No vendor-specific fields in the core spec.
- **Platform-honest.** `SKILL.md` is Claude Code's convention, not a universal protocol. Publishers declare which platforms a package targets. The registry and CLI respect that declaration for install routing and search filtering — no silent installs to platforms a package was not built for.
- **Additive, not breaking.** All new fields are optional. Removing required fields is a breaking change.
- **Security-aware from day one.** Permissions are declared, not discovered post-install.

---

## Overview

### Seven package types

| Type | Manifest field | Description |
|---|---|---|
| `prompt` | `type: prompt` | A versioned, parameterised text template |
| `skill` | `type: skill` | A SKILL.md-compatible capability, optionally shipping multiple supporting files |
| `bundle` | `type: bundle` | A versioned, named collection of skills and/or prompts that installs as a unit — no persona |
| `rule` | `type: rule` | A persistent context-injection file installed into the platform's rules directory |
| `mcp` | `type: mcp` | An MCP server — local (stdio) or remote (http) — installed into the platform's MCP config |
| `command` | `type: command` | An agent-executable command file installed into the platform's commands directory |
| `agent` | `type: agent` | A fully-declared agent with its own character, prompts, skills, and MCP servers |

### Directory structure

Every published package is a directory. The manifest file is always `manifest.yaml` at the root.

```
# Prompt package
my-code-reviewer/
├── manifest.yaml          ← required
├── README.md              ← recommended
└── LICENSE

# Skill package (single-file)
docker-deployer/
├── manifest.yaml          ← required
├── SKILL.md               ← required for type:skill
├── README.md
└── LICENSE

# Skill package (multi-file) — supporting files installed alongside SKILL.md
brainstorming/
├── manifest.yaml          ← required
├── SKILL.md               ← primary skill file
├── visual-companion.md    ← supporting file; referenced from SKILL.md
├── prompts/
│   └── review-prompt.md   ← supporting file in subdirectory
├── README.md
└���─ LICENSE

# Bundle package
superpowers/
├── manifest.yaml          ← required
├── skills/
│   ├── brainstorming/
│   │   ├── SKILL.md
│   │   └── visual-companion.md
│   ├── tdd/
│   │   └── SKILL.md
│   └── debugging/
│       └── SKILL.md
├── README.md
└── LICENSE

# Rule package
typescript-rules/
├── manifest.yaml          ← required
├── RULE.md                ← required for type:rule
├── README.md
└── LICENSE

# MCP server package (npm-distributed — no source needed)
mcp-filesystem/
├── manifest.yaml          ← required
├── README.md
└── LICENSE

# MCP server package (source-distributed — built locally)
mcp-custom-tools/
├── manifest.yaml          ← required
├── src/
│   └── index.ts
├── README.md
└── LICENSE

# Command package
code-review-command/
├── manifest.yaml          ← required
├── COMMAND.md             ← required for type:command
├── README.md
└── LICENSE

# Agent package
fullstack-engineer/
├── manifest.yaml          ← required
├── AGENT.md               ← required for type:agent
├── README.md
└── LICENSE
```

> **Note:** The directory name must match the `name` field in `manifest.yaml`, excluding the scope prefix. The package `@acme/docker-deployer` lives in a directory called `docker-deployer/`.

### Naming and scopes

Package names follow the same scoped format as npm:

```
@scope/package-name        ← scoped (org or user namespace)
package-name               ← unscoped (discouraged for new packages)
```

Rules:
- Lowercase letters, numbers, and hyphens only
- No spaces, no uppercase, no underscores
- Scope is a GitHub username or organisation name
- Maximum 214 characters total (including scope)
- Cannot start or end with a hyphen

---

## Prompt manifest

A prompt package is a versioned, parameterised text template. It may be a system prompt, a user-turn template, a chain-of-thought scaffold, or any reusable AI instruction.

```yaml
# ─── Required fields ──────────────────────────────────────────────
name: "@acme/code-reviewer"
version: "1.3.0"
type: prompt
description: >
  Senior engineer code review prompt with security, performance,
  and readability focus. Supports any programming language.

author:
  name: "Acme Engineering"
  type: organisation
  url: "https://github.com/acme-org"
license: MIT
repository: "https://github.com/acme-org/prompts"

# ─── Model compatibility ──────────────────────────────────────────
model_compat:
  - "claude-sonnet-4-6"
  - "gpt-4o"
  - "gemini-1.5-pro"

# ─── Platform targeting ───────────────────────────────────────────
# all = install to every detected platform (default)
# list = install only to the named platforms
platform_target: all

# ─── Variables ────────────────────────────────────────────────────
variables:
  language:
    type: string
    description: "Programming language. Use 'auto' to let the model detect."
    default: "auto"
  focus:
    type: enum
    values: [security, performance, readability, all]
    default: all
  style_guide:
    type: string
    description: "URL or name of a style guide to follow"
    required: false

# ─── Content ──────────────────────────────────────────────────────
role: system   # system | user | assistant

content: |
  You are a senior {{language}} software engineer performing a thorough
  code review with {{focus}} focus.

  For each issue found: state the line, explain the problem,
  and suggest a concrete fix.

tags:
  - code-review
  - engineering
  - security
```

### Prompt field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | **required** | Scoped package name. e.g. `@acme/code-reviewer` |
| `version` | semver | **required** | Semantic version string. Must follow semver (x.y.z). |
| `type` | enum | **required** | Must be exactly `"prompt"`. |
| `description` | string | **required** | One or two sentences. Shown in search results. |
| `author` | object | **required** | `author.name` required. `author.type: individual \| organisation` optional (used for attribution and display). `author.url` and `author.email` optional. |
| `license` | string | **required** | SPDX license identifier (MIT, Apache-2.0, …) or `"proprietary"`. |
| `model_compat` | string[] | optional | List of model IDs this prompt is tested with. |
| `platform_target` | `all` or string[] | optional | Which platforms to install to. `all` installs to every detected platform (default). A list restricts install and search to the named platforms. Platform IDs should use registered IDs from `AGENTS.md`; unrecognised IDs are accepted by the registry but generate a CLI warning. |
| `variables` | map | optional | Declares all `{{variable}}` slots in the content. |
| `role` | enum | optional | `system \| user \| assistant`. Defaults to `"system"`. |
| `content` | string | conditional | Inline prompt text. Required if `content_file` is not set. Suitable for prompts up to ~20 lines; `synsap publish` warns if exceeded. |
| `content_file` | path | conditional | Path to a file containing the prompt text. Resolved relative to the `manifest.yaml` file's directory. |
| `repository` | url | optional | URL to the source repository. |
| `tags` | string[] | optional | Search tags. Lowercase, hyphens. Max 10 tags. |

> **Tip:** Inline `content` is suitable for prompts up to ~20 lines. For anything longer, use `content_file: ./PROMPT.md` — it keeps the manifest readable, allows independent editing, and produces clean git diffs. `synsap publish` will warn if inline content exceeds 20 lines.

---

## Skill manifest

A skill package extends the `SKILL.md` open standard with registry metadata. The `SKILL.md` file is the platform-facing instruction set; the `manifest.yaml` is the registry-facing metadata.

> **Note:** Every skill package MUST include a valid `SKILL.md` file (or a file declared via `skill_file`). The manifest's `name` and `description` SHOULD match the SKILL.md frontmatter for consistency, but manifest fields take precedence for registry purposes.

```yaml
# ─── Required fields ──────────────────────────────────────────────
name: "@acme/docker-deployer"
version: "2.1.0"
type: skill
description: >
  Deploy containerised applications to any major cloud provider.
  Handles Dockerfile authoring, image building, registry push,
  and Kubernetes/ECS deployment. Supports AWS, GCP, and Azure.

author:
  name: "Acme DevOps"
  type: organisation
  url: "https://github.com/acme-org"
license: MIT

# ─── Platform targeting ───────────────────────────────────────────
# This skill is generic — install to all detected platforms.
platform_target: all

# ─── Platform versions ────────────────────────────────────────────
# platform_target controls WHERE to install; platform_versions documents WHICH VERSIONS are tested.
platform_versions:
  claude-code: ">=1.0"
  codex-cli:   ">=0.8"
  cursor:      ">=0.40"
  gemini-cli:  ">=1.0"
  copilot:     "*"

# ─── Permissions ──────────────────────────────────────────────────
permissions:
  filesystem:
    access: read-write
    paths:
      - "./"
      - "~/.docker/"
  shell:
    enabled: true
    commands:
      - "docker"
      - "kubectl"
      - "aws"
  network:
    outbound: true
    domains:
      - "*.amazonaws.com"
      - "*.gcr.io"
      - "registry.hub.docker.com"

# ─── Triggers ─────────────────────────────────────────────────────
triggers:
  - "deploy"
  - "docker"
  - "kubernetes"
  - "k8s"

# ─── Dependencies ─────────────────────────────────────────────────
dependencies:
  skills:
    "@community/git-workflow": "^1.5"

# ─── Skill file ───────────────────────────────────────────────────
skill_file: "./SKILL.md"

# ─── Supporting files ─────────────────────────────────────────────
# Additional files to ship alongside skill_file. Supports globs.
# If omitted, all files in the package directory are included.
# Use this field to exclude test fixtures, CI config, etc.
files:
  - "SKILL.md"
  - "*.md"
  - "scripts/"

# ─── Hooks ─────────────────────────────────────────���──────────────
# Shell scripts run by the CLI at install/remove time.
# Requires shell.enabled: true in permissions.
hooks:
  post-install: "./hooks/setup.sh"   # optional — runs after install completes
  pre-remove:   "./hooks/cleanup.sh" # optional — runs before package is removed

tags:
  - devops
  - docker
  - kubernetes
  - deployment
```

### Skill field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | **required** | Scoped package name. |
| `version` | semver | **required** | Semantic version. |
| `type` | enum | **required** | Must be exactly `"skill"`. |
| `description` | string | **required** | Human-readable description for search results. |
| `author` | object | **required** | `author.name` required. `author.type: individual \| organisation` optional (used for attribution and display). `author.url` and `author.email` optional. |
| `license` | string | **required** | SPDX identifier or `"proprietary"`. |
| `platform_target` | `all` or string[] | optional | Which platforms to install to. `all` installs to every detected platform (default). A list restricts install and search to the named platforms. Platform IDs should use registered IDs from `AGENTS.md`; unrecognised IDs are accepted by the registry but generate a CLI warning. |
| `platform_versions` | map | optional | Map of platform ID to semver range. Documents tested minimum versions — separate from targeting. |
| `permissions` | object | optional | Declared permissions. See [RFC-0005](RFC-0005-security-scanner.md) for full schema. |
| `triggers` | string[] | optional | Keywords that cause a platform to load this skill. |
| `dependencies` | object | optional | `skills`, `prompts` keyed by package name with semver range values. |
| `skill_file` | path | optional | Path to the primary skill file. Defaults to `"./SKILL.md"`. Resolved relative to `manifest.yaml`. |
| `files` | string[] | optional | Files and glob patterns to include in the published tarball. If omitted, all files in the package directory are included (except `.git`, `node_modules`). Use to exclude test fixtures, CI config, etc. |
| `hooks` | object | optional | Shell scripts run by the CLI at lifecycle events. See [Hooks schema](#hooks-schema). Requires `permissions.shell.enabled: true`. |
| `repository` | url | optional | Source repository URL. |
| `tags` | string[] | optional | Search tags. Max 10. |

> **Warning:** Skills with `shell: enabled: true` or `hooks` declared undergo enhanced security review. The registry runs automated static analysis on all referenced shell commands and hook scripts.

> **Multi-file skills:** All files listed in `files` (or all package files if `files` is omitted) are installed to the platform's skill directory alongside `skill_file`. SKILL.md may reference supporting files using relative paths — e.g. `./visual-companion.md`. These paths resolve correctly after install because all files land in the same directory.

---

## Agent manifest

An agent package is a fully-declared agent. It specifies its character (via AGENT.md), all its prompt and skill dependencies, the MCP tools it needs, and the environment it expects. Installing an agent package resolves and installs its entire dependency tree.

```yaml
# ─── Required fields ──────────────────────────────────────────────
name: "@acme/fullstack-engineer"
version: "3.2.0"
type: agent
description: >
  A senior full-stack engineer agent specialising in React, Node.js,
  PostgreSQL, and AWS. Writes clean, tested, production-ready code.

author:
  name: "Acme Engineering"
  type: organisation
  url: "https://github.com/acme-org"
license: MIT

# ─── Agent character file ─────────────────────────────────────────
# Installed to each targeted platform's agents directory
# (e.g. .claude/agents/, .cursor/agents/).
# Use platform_agent_files for per-platform overrides.
agent_file: "./AGENT.md"

# ─── Per-platform agent file overrides (optional) ─────────────────
# Use when the agent character file needs to differ per platform.
# Falls back to agent_file for any platform not listed here.
platform_agent_files:
  claude-code: "./agents/claude.md"
  codex-cli:   "./agents/codex.md"

# ─── Recommended model ────────────────────────────────────────────
# Translated to the `model` frontmatter key when writing to the
# platform's agents directory. Omitted if not set (platform default).
recommended_model: "claude-sonnet-4-6"
min_context_window: 100000

# ─── Background execution (optional) ─────────────────────────────
# true  — agent runs concurrently; does not block the parent session
# false — default; agent runs synchronously
background: false

# ─── Platform targeting ───────────────────────────────────────────
# This agent is built specifically for these platforms.
# It will not be installed to other detected platforms.
platform_target:
  - claude-code
  - cursor

# ─── Platform versions ────────────────────────────────────────────
platform_versions:
  claude-code: ">=1.0"
  cursor:      ">=0.40"

# ─── Dependencies ─────────────────────────────────────────────────
dependencies:

  prompts:
    "@acme/code-reviewer":    "^1.3"
    "@acme/commit-writer":    "^2.0"
    "@community/pr-summary":  "^1.0"

  skills:
    "@acme/react-expert":        "^4.1"
    "@acme/postgres-expert":     "^2.2"
    "@acme/docker-deployer":     "^2.1"
    "@community/git-workflow":   "^1.5"

  mcp_servers:
    filesystem:
      command: "npx"
      args: ["-y", "@anthropic/mcp-server-filesystem@latest"]
    github:
      command: "npx"
      args: ["-y", "@github/mcp-server@latest"]
      env_required: [GITHUB_TOKEN]
    postgres:
      command: "npx"
      args: ["-y", "@supabase/mcp-server-postgres@latest"]
      env_optional: [DATABASE_URL]

# ─── Environment ──────────────────────────────────────────────────
env:
  required:
    GITHUB_TOKEN:
      description: "GitHub personal access token with repo scope"
      docs: "https://docs.github.com/en/authentication/creating-a-pat"
  optional:
    DATABASE_URL:
      description: "PostgreSQL connection string"
      default: "not connected — postgres tools disabled"

tags:
  - engineering
  - fullstack
  - react
  - nodejs
  - postgres
```

### Agent field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | **required** | Scoped package name. |
| `version` | semver | **required** | Semantic version. |
| `type` | enum | **required** | Must be exactly `"agent"`. |
| `description` | string | **required** | Human-readable description. |
| `author` | object | **required** | `author.name` required. `author.type: individual \| organisation` optional (used for attribution and display). `author.url` and `author.email` optional. |
| `license` | string | **required** | SPDX identifier or `"proprietary"`. |
| `agent_file` | path | **required** | Path to the agent character file. Typically `"./AGENT.md"`. Installed to each targeted platform's agents directory (e.g. `.claude/agents/`, `.cursor/agents/`). The CLI injects appropriate platform frontmatter (`name`, `description`, `model`) when writing the file. |
| `platform_agent_files` | map | optional | Map of platform ID → relative file path. Overrides `agent_file` for the named platform. Use when the agent character file needs to be written differently per platform. Falls back to `agent_file` for unlisted platforms. |
| `platform_target` | `all` or string[] | optional | Which platforms to install to. `all` installs to every detected platform (default). A list restricts install and search to the named platforms. Platform IDs should use registered IDs from `AGENTS.md`; unrecognised IDs are accepted by the registry but generate a CLI warning. |
| `platform_versions` | map | optional | Map of platform ID to semver range. Documents tested minimum versions — separate from targeting. |
| `dependencies` | object | optional | `prompts`, `skills`, `mcp_servers` sub-objects. `mcp_servers` keys are server names; values use the standard MCP server declaration format (same as bundle's `mcp_servers:` field). |
| `recommended_model` | string | optional | Preferred model ID. Translated to the `model` frontmatter key when writing to the platform's agents directory. Omitted if not set — the platform uses its default. |
| `min_context_window` | integer | optional | Minimum context window in tokens. |
| `background` | boolean | optional | If `true`, the agent runs concurrently and does not block the parent session. Default: `false`. Translated to the `background` frontmatter key on platforms that support it. |
| `env` | object | optional | `required` and `optional` env var declarations. |
| `repository` | url | optional | Source repository URL. |
| `tags` | string[] | optional | Search tags. Max 10. |

---

## Bundle manifest

A bundle package is a versioned, named collection of components — skills, agents, rules, MCP servers, runtime hooks, and commands — that installs as a single unit. It is the registry equivalent of a platform plugin: one `synsap install` deploys the entire kit to all detected platforms simultaneously.

**When to use `bundle` vs `agent`:**
- Use `bundle` when shipping a curated toolkit with no defined agent persona. A bundle has no `AGENT.md`, no required environment, and no MCP tool configuration of its own — it composes components without declaring who is using them.
- Use `agent` when you need to define who the agent is (`AGENT.md`), what tools it requires (MCP), and what environment it expects.

```yaml
# ─── Required fields ──────────────────────────────────────────────
name: "@obra/superpowers"
version: "5.1.0"
type: bundle
description: >
  Core skills library for AI-assisted development: TDD, systematic
  debugging, brainstorming, plan execution, and collaboration patterns.

author:
  name: "Jesse Vincent"
  type: individual
  email: "jesse@fsck.com"
license: MIT
repository: "https://github.com/obra/superpowers"

# ─── Platform targeting ───────────────────────────────────────────
platform_target: all

# ─── Inline skills ────────────────────────────────────────────────
# Each entry is a path to a directory containing SKILL.md.
skills:
  - "./skills/brainstorming"
  - "./skills/test-driven-development"
  - "./skills/systematic-debugging"
  - "./skills/writing-plans"
  - "./skills/executing-plans"
  - "./skills/finishing-a-development-branch"

# ─── Inline prompts ───────────────────────────────────────────────
# Each entry is a path to a directory containing a prompt content file
# and manifest.yaml (or a standalone .md file for simple prompts).
# Installed to each platform's prompt directory.
prompts:
  - "./prompts/code-review-system"
  - "./prompts/commit-message"

# ─── Inline agents ────────────────────────────────────────────────
# Each entry is a path to a directory containing AGENT.md.
# Installed to each platform's agents directory.
agents:
  - "./agents/planner"

# ─── Inline rules ─────────────────────────────────────────────────
# Each entry is a path to a directory containing RULE.md.
# Only installed to platforms that have a rules directory (see AGENTS.md).
rules:
  - "./rules/commit-conventions"
  - "./rules/code-review-standards"

# ─── MCP server declarations ─────────────────────────────────────
# Uses the standard mcpServers declaration format (de facto standard
# from the MCP ecosystem). Merged into the platform's MCP config file
# on install (see AGENTS.md for paths). Removed on synsap remove.
# Reference-counted: if two installed packages declare the same server
# name, the entry is only removed when the last one is uninstalled.
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@anthropic/mcp-server-filesystem@latest"]
    env_required: []      # Synsap: shown in permission prompt before install
  my-api:
    url: "https://api.example.com/mcp"
    headers:
      Authorization: "Bearer ${MY_API_KEY}"
    env_required: [MY_API_KEY]

# ─── Runtime hooks ────────────────────────────────────────────────
# Platform-namespaced event-driven hooks merged into the platform's
# hook settings on install. Keys are platform IDs; values use the
# platform's native hook schema. Removed on synsap remove.
runtime_hooks:
  claude-code:
    PreToolUse:
      - matcher: "Bash"
        hooks:
          - type: command
            command: "$PACKAGE_DIR/scripts/guard.sh"
  cursor:
    preToolUse:
      - command: "$PACKAGE_DIR/scripts/guard.sh"

# ─── Commands ─────────────────────────────────────────────────────
# Agent-executable command files (COMMAND.md format) installed to the
# platform's commands directory. Only installed to platforms that have a
# commands directory (see AGENTS.md).
commands:
  - "./commands/deploy.md"
  - "./commands/run-tests.md"

# ─── Registry dependencies ────────────────────────────────────────
# Resolved from the registry at install time alongside inline components.
dependencies:
  skills:
    "@community/git-workflow": "^1.5"
  rules:
    "@acme/typescript-rules": "^1.0"

# ─── Install-time hooks ───────────────────────────────────────────
hooks:
  post-install: "./hooks/setup.sh"

tags:
  - tdd
  - debugging
  - workflows
  - best-practices
```

### Bundle field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | **required** | Scoped package name. |
| `version` | semver | **required** | Semantic version. |
| `type` | enum | **required** | Must be exactly `"bundle"`. |
| `description` | string | **required** | Human-readable description. |
| `author` | object | **required** | `author.name` required. `author.type: individual \| organisation` optional. `author.url` and `author.email` optional. |
| `license` | string | **required** | SPDX identifier or `"proprietary"`. |
| `skills` | path[] | conditional | Paths to inline skill directories. Each must contain a `SKILL.md`. The bundle must declare at least one of: `skills`, `prompts`, `agents`, `rules`, `mcp_servers`, `commands`, or `dependencies`. |
| `prompts` | path[] | optional | Paths to inline prompt directories (or standalone `.md` files for simple prompts). Installed to each targeted platform's prompt directory. |
| `agents` | path[] | optional | Paths to inline agent directories. Each must contain an `AGENT.md`. Installed to each targeted platform's agents directory. |
| `rules` | path[] | optional | Paths to inline rule directories. Each must contain a `RULE.md`. Only installed to platforms that have a rules directory (see `AGENTS.md`). |
| `mcp_servers` | object | optional | MCP server declarations using the standard `mcpServers` format: stdio servers use `command`/`args`/`env`; HTTP servers use `url`/`headers`. Add `env_required`/`env_optional` (Synsap extensions) to declare env vars shown in the permission prompt. Merged into each platform's MCP config file on install (see `AGENTS.md`); reference-counted — removed only when the last declaring package is uninstalled. |
| `runtime_hooks` | object | optional | Platform-namespaced runtime hook configurations. Keys are platform IDs; values use the platform's native hook schema. Merged into the platform's hook settings on install; removed on `synsap remove`. Runtime hook content is audited by the security scanner at L1+L2. |
| `commands` | path[] | optional | Paths to agent-executable command files (`COMMAND.md` format). Installed to the platform's commands directory on install. Only installed to platforms that support a commands directory (see `AGENTS.md`). |
| `dependencies` | object | optional | `skills`, `prompts`, `agents`, `rules` keyed by package name with semver range values. Resolved from the registry at install time alongside inline components. |
| `platform_target` | `all` or string[] | optional | Which platforms to install to. Defaults to `all`. |
| `platform_versions` | map | optional | Map of platform ID to semver range. Documents tested minimum versions. |
| `files` | string[] | optional | Files and glob patterns to include in the tarball. If omitted, all files in the package directory are included. |
| `hooks` | object | optional | Install-time shell scripts (not runtime hooks). See [Hooks schema](#hooks-schema). Requires `permissions.shell.enabled: true`. |
| `repository` | url | optional | Source repository URL. |
| `tags` | string[] | optional | Search tags. Max 10. |

> **Install behaviour:** Each component type is installed to the correct platform directory: inline skills → skills directory, inline agents → agents directory, inline rules → rules directory, commands → commands directory. `mcp_servers` are merged into the project's `.mcp.json`. `runtime_hooks` are merged into the platform's hook settings file. Registry-resolved `dependencies` are fetched and installed alongside inline components. On `synsap remove`, all of the above are cleaned up — merged entries are removed from settings files, and installed files are deleted.

---

## Rule manifest

A rule package is a persistent context-injection file installed into the platform's rules directory. Rules are always-available instructions that the agent loads at session start or on demand — not a skill the user triggers, but standing guidance that shapes every response.

**Supported platforms:** Claude Code (`.claude/rules/*.md`) and Cursor (`.cursor/rules/*.mdc`). Other platforms that adopt a rules convention can be added to `AGENTS.md` as they emerge.

**When to use `rule` vs `skill`:**
- Use `rule` when the content should be injected passively into every relevant session (coding standards, style guides, project conventions).
- Use `skill` when the content is a capability the user actively invokes.

```yaml
# ─── Required fields ──────────────────────────────────────────────
name: "@acme/typescript-rules"
version: "1.0.0"
type: rule
description: >
  TypeScript coding standards and best practices for Acme codebases:
  strict typing, naming conventions, and import ordering.

author:
  name: "Acme Engineering"
  type: organisation
  url: "https://github.com/acme-org"
license: MIT
repository: "https://github.com/acme-org/rules"

# ─── Platform targeting ───────────────────────────────────────────
platform_target:
  - claude-code
  - cursor

# ─── When to apply ────────────────────────────────────────────────
# mode: always        — injected at every session start
# mode: on_glob       — injected when files matching globs are open/edited
# mode: on_description — model requests this rule when it judges it relevant
apply:
  mode: on_glob
  globs:
    - "**/*.ts"
    - "**/*.tsx"
  description: "TypeScript coding standards and naming conventions"

# ─── Rule file ────────────────────────────────────────────────────
rule_file: "./RULE.md"   # defaults to ./RULE.md

tags:
  - typescript
  - style
  - engineering
```

### Rule field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | **required** | Scoped package name. |
| `version` | semver | **required** | Semantic version. |
| `type` | enum | **required** | Must be exactly `"rule"`. |
| `description` | string | **required** | Human-readable description for search results. |
| `author` | object | **required** | `author.name` required. `author.type: individual \| organisation` optional (used for attribution and display). `author.url` and `author.email` optional. |
| `license` | string | **required** | SPDX identifier or `"proprietary"`. |
| `apply` | object | **required** | Declares when the rule is injected into context. `apply.mode` is `always`, `on_glob`, or `on_description`. `apply.globs` (string array) required when mode is `on_glob`. `apply.description` (string) recommended for all modes — used by platforms that support semantic rule matching. |
| `rule_file` | path | optional | Path to rule content file. Defaults to `"./RULE.md"`. Resolved relative to `manifest.yaml`. |
| `platform_target` | `all` or string[] | optional | Which platforms to install to. Defaults to `all`. |
| `platform_versions` | map | optional | Map of platform ID to semver range. Documents tested minimum versions. |
| `repository` | url | optional | Source repository URL. |
| `tags` | string[] | optional | Search tags. Max 10. |

### Install behaviour

The CLI installs rule packages by writing the rule content file to the platform's rules directory, injecting the appropriate platform-specific frontmatter derived from the `apply` declaration:

| Platform | Install path | Frontmatter injected |
|---|---|---|
| `claude-code` | `.claude/rules/<scope>-<name>.md` | `description`, `alwaysApply` |
| `cursor` | `.cursor/rules/<scope>-<name>.mdc` | `description`, `globs`, `alwaysApply` |

`alwaysApply` is set to `true` when `apply.mode` is `always`, and `false` otherwise. The `globs` frontmatter key is only injected for platforms that support it (currently Cursor). `synsap remove` deletes the installed rule file from the platform's rules directory.

> **No permissions required.** Rule packages are read-only context injection — they write to the platform's rules directory at install time, not at runtime. No `permissions.shell` or `permissions.network` declarations are needed or allowed on rule packages.

---

## MCP server manifest

An MCP server package publishes a server to the Synsap registry. Installing it wires the server declaration into the platform's MCP config file automatically — no manual JSON editing required. The MCP protocol itself is standardised (JSON-RPC 2.0 over stdio or HTTP); this manifest describes how to connect to or launch the server.

Two forms:
- **Local (stdio)** — the server runs as a subprocess on the user's machine. Distributed either as an npm/pip/binary package (launched via `command`/`args`) or built from source (via the `source` field).
- **Remote (http/sse)** — the server runs at a hosted URL. Installing it registers the endpoint and auth config in the platform's MCP config.

### Local stdio server (npm-distributed)

```yaml
# ─── Required fields ──────────────────────────────────────────────
name: "@acme/mcp-filesystem"
version: "1.2.0"
type: mcp
description: >
  MCP server providing filesystem tools: read, write, list, and search.
  Runs locally as a subprocess. Exposes 6 tools.

author:
  name: "Acme Engineering"
  type: organisation
  url: "https://github.com/acme-org"
license: MIT
repository: "https://github.com/acme-org/mcp-filesystem"

# ─── Transport ────────────────────────────────────────────────────
transport: stdio

# ─── Server declaration ───────────────────────────────────────────
# Written verbatim to the platform's MCP config file (e.g. .mcp.json).
# env_required / env_optional are Synsap extensions shown in the
# permission prompt before install — not part of the MCP wire protocol.
server:
  command: "npx"
  args: ["-y", "@acme/mcp-filesystem@1.2.0"]
  env_optional: [ROOT_PATH]

# ─── Runtime requirements ─────────────────────────────────────────
runtime:
  node: ">=20"

# ─── Environment ──────────────────────────────────────────────────
env:
  optional:
    ROOT_PATH:
      description: "Root directory the server may access. Defaults to project root."
      default: "./"

tags:
  - filesystem
  - local
  - stdio
```

### Local stdio server (source-distributed)

For servers not distributed via a package manager. The CLI clones the source, runs the build, and wires the resulting binary into the MCP config.

```yaml
name: "@acme/mcp-custom-tools"
version: "0.9.0"
type: mcp
description: >
  Custom internal MCP server with proprietary tooling. Built from source.

author:
  name: "Acme Engineering"
  type: organisation
license: proprietary

transport: stdio

# ─── Server declaration (post-build) ─────────────────────────────
# command/args here are the built output, used AFTER install_steps run.
server:
  command: "node"
  args: ["${SYNSAP_MCP_SOURCE_DIR}/dist/index.js"]
  env_required: [ACME_API_KEY]

# ─── Source ───────────────────────────────────────────────────────
# The CLI clones url@ref into a managed directory, runs install_steps,
# then uses server.command/args (with ${SYNSAP_MCP_SOURCE_DIR} resolved
# to the clone path) when writing to the platform's MCP config.
source:
  type: git
  url: "https://github.com/acme-org/mcp-custom-tools"
  ref: "v0.9.0"
  install_steps:
    - "npm install"
    - "npm run build"

runtime:
  node: ">=20"

env:
  required:
    ACME_API_KEY:
      description: "Acme internal API key."
      docs: "https://internal.acme.com/api-keys"

tags:
  - internal
  - custom
```

### Remote HTTP server

```yaml
name: "@acme/mcp-github"
version: "3.0.0"
type: mcp
description: >
  Remote MCP server for GitHub. Provides tools for managing repos,
  issues, pull requests, and code search via the GitHub API.

author:
  name: "Acme Engineering"
  type: organisation
license: MIT
repository: "https://github.com/acme-org/mcp-github"

# ─── Transport ────────────────────────────────────────────────────
transport: http

# ─── Server declaration ───────────────────────────────────────────
server:
  url: "https://mcp.acme.com/github"
  headers:
    Authorization: "Bearer ${GITHUB_TOKEN}"
  env_required: [GITHUB_TOKEN]

env:
  required:
    GITHUB_TOKEN:
      description: "GitHub personal access token with repo and read:user scope."
      docs: "https://docs.github.com/en/authentication/creating-a-pat"

tags:
  - github
  - remote
  - http
```

### MCP server field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | **required** | Scoped package name. |
| `version` | semver | **required** | Semantic version. |
| `type` | enum | **required** | Must be exactly `"mcp"`. |
| `description` | string | **required** | Human-readable description. Should mention the tools the server exposes. |
| `author` | object | **required** | `author.name` required. `author.type: individual \| organisation` optional. `author.url` and `author.email` optional. |
| `license` | string | **required** | SPDX identifier or `"proprietary"`. |
| `transport` | enum | **required** | `stdio` — server runs as a local subprocess; `http` — Streamable HTTP remote server; `sse` — SSE remote server (deprecated in MCP spec, avoid for new servers). |
| `server` | object | **required** | The MCP server declaration written to the platform's MCP config file on install. Stdio: `command` (string), `args` (string[]), `env` (object). HTTP/SSE: `url` (string), `headers` (object). Add `env_required`/`env_optional` (string[]) as Synsap extensions — shown in the install permission prompt, not written to the MCP config. |
| `source` | object | optional | Source build config for servers not distributed via a package manager. `source.type: git \| archive`, `source.url` (clone/download URL), `source.ref` (git tag, branch, or SHA), `source.install_steps` (string[], commands run after clone). After build, `${SYNSAP_MCP_SOURCE_DIR}` in `server.command`/`server.args` is replaced with the absolute clone path. |
| `runtime` | object | optional | Minimum runtime version requirements. Supported keys: `node`, `python`, `go`, `ruby`. Values are semver range strings. The CLI warns if the required runtime is not detected. |
| `env` | object | optional | `required` and `optional` env var declarations. Each entry: `description` (string), `default` (string, optional only), `docs` (URL). Shown in the permission prompt before install. |
| `repository` | url | optional | Source repository URL. |
| `tags` | string[] | optional | Search tags. Max 10. |

### Install behaviour

| Transport | What the CLI does |
|---|---|
| `stdio` (no `source`) | Merges `server` declaration into each platform's MCP config file. No files extracted from the tarball. |
| `stdio` (with `source`) | Clones/downloads `source.url` at `source.ref` into `~/.synsap/mcp-sources/@scope/name/version/`. Runs `source.install_steps`. Resolves `${SYNSAP_MCP_SOURCE_DIR}` in `server.command/args`. Merges the resolved declaration into each platform's MCP config. |
| `http` / `sse` | Merges `server` declaration into each platform's MCP config file. No local setup. |

All installs are reference-counted in `synsap.lock` (`declared_by` list). The config entry is removed only when the last declaring package is uninstalled.

> **Security:** `source.install_steps` execute arbitrary shell commands during install. The security scanner applies L1 + L2 rules to all `install_steps` strings. The permission prompt explicitly calls out any `source` build before the user confirms.

---

## Command manifest

A command package publishes an agent-executable command file to the Synsap registry. Installing it drops the command into the platform's commands directory, making it immediately invocable by the agent. The command defines a named workflow that the agent executes — it may include instructions, tool usage, and `{{variable}}` placeholders that are filled at invocation time.

### Manifest example

```yaml
# ─── Required fields ──────────────────────────────────────────────
name: "@acme/deploy-command"
version: "1.0.0"
type: command
description: "Deploy the current project to the configured target environment"

author:
  name: "Acme Engineering"
  type: organisation
  url: "https://github.com/acme-org"
license: MIT
repository: "https://github.com/acme-org/deploy-command"

# ─── Platform targeting ───────────────────────────────────────────
# Commands are installed to any platform that has a commands directory.
# Omit to target all; restrict to a list to limit to specific platforms.
platform_target: all
platform_versions:
  claude-code: ">=1.0"
  cursor: ">=0.40"
  gemini-cli: ">=1.0"
```

### COMMAND.md format

The `COMMAND.md` file defines the command content using YAML frontmatter and a markdown body.

```markdown
---
name: deploy
description: Deploy the current project to {{environment}}
allowed-tools:
  - Bash
  - Read
---

Deploy the current project to the **{{environment}}** environment by following these steps:

1. Run the project's build script and confirm it exits cleanly.
2. Run the test suite. Abort if any tests fail.
3. Execute the deploy script for {{environment}}.
4. Verify the deployment by checking the health endpoint.

Report the outcome clearly: what was deployed, to where, and whether health checks passed.
```

**Frontmatter fields:**

| Field | Required | Description |
|---|---|---|
| `name` | required | The command name. Determines the installed filename and invocation handle. Lowercase, hyphens only. |
| `description` | required | One-line description shown in command listings. May use `{{variable}}` placeholders. |
| `allowed-tools` | optional | List of agent tools this command is permitted to use (platform-specific enforcement). |

**Body:** Markdown prose defining the workflow the agent executes. `{{variable_name}}` placeholders are filled at invocation time by the agent from user input. No limit on complexity — a command may reference files, describe multi-step procedures, or compose with other installed skills.

### Install behaviour

| Platform | Installed path | Format |
|---|---|---|
| `claude-code` | `.claude/commands/<name>.md` | Markdown with YAML frontmatter (written as-is) |
| `cursor` | `.cursor/commands/<name>.md` | Markdown with YAML frontmatter (written as-is) |
| `gemini-cli` | `.gemini/commands/<name>.toml` | TOML — `prompt` key contains the body; `description` from frontmatter mapped to a comment |
| `opencode` | `.opencode/command/<name>.md` | Markdown with YAML frontmatter (written as-is) |
| `generic` | `.agents/commands/<name>.md` | Markdown with YAML frontmatter (written as-is) |

`<name>` is the `name` field from COMMAND.md frontmatter. `synsap remove` deletes the installed command file.

> **No permissions required.** Command packages are installed as static files. They do not execute at install time. Any tools or shell access the command uses at runtime is mediated by the agent platform's own permission system — not declared in the Synsap manifest.

---

## Hooks schema

Hooks are shell scripts run by the `synsap` CLI at package lifecycle events. They apply to `skill`, `bundle`, and `agent` packages.

```yaml
hooks:
  post-install: "./hooks/setup.sh"   # runs after all files are written to disk
  pre-remove:   "./hooks/cleanup.sh" # runs before package files are removed
```

### Event reference

| Event | When it runs | Common uses |
|---|---|---|
| `post-install` | After all package files are written to disk | Write config files, set permissions, print setup instructions |
| `pre-remove` | Before package files are deleted | Clean up generated files, revoke tokens, undo config changes |

### Rules

- Hook paths are relative to `manifest.yaml`.
- Hook scripts receive the install target path as `$SYNSAP_INSTALL_DIR` and the platform ID as `$SYNSAP_PLATFORM`.
- A package declaring `hooks` must also declare `permissions.shell.enabled: true`. Publishing without it is a validation error.
- Hook scripts are subject to full L1 + L2 + L3 security scanning. A hook that fails the scanner blocks publish just as any other finding does.
- Hooks run with the same permissions as declared in `permissions`. They cannot escalate beyond that.
- If a hook exits non-zero, the CLI reports the error and rolls back the install. The user is shown the hook's stdout/stderr.

> **Warning:** Hooks are powerful and therefore high-scrutiny. The security scanner applies additional heuristics to hook scripts beyond standard content rules. See [RFC-0005](RFC-0005-security-scanner.md).

---

## Platform targeting and compatibility

Every package in the registry carries two independent declarations that together define its platform relationship:

| Field | Question answered | Scope |
|---|---|---|
| `platform_target` | Which platforms is this package *built for*? | Install routing, search filtering |
| `platform_versions` | Which *versions* of those platforms are tested? | Compatibility check, warnings |

These fields are independent. Setting one does not imply the others.

### `platform_target` values

| Value | Meaning |
|---|---|
| `all` | Generic — install to every detected platform. Default if field is omitted. |
| `["claude-code", "codex-cli"]` | Specific — install only to these platforms; skip all others |

### CLI install behaviour

```
Detected platforms: claude-code  cursor  codex-cli

Installing @acme/claude-tool-user@1.0.0...
  platform_target: [claude-code]

  ✓ → .claude/skills/claude-tool-user/
  ⊘   cursor    — not in platform_target (skipped)
  ⊘   codex-cli — not in platform_target (skipped)
```

Skipped platforms are shown explicitly. No error is raised — the user is informed, not blocked.

### Agent file resolution order (per platform, at install time)

For agent packages, the CLI resolves which agent file to deliver to each platform:

```
1. platform_agent_files[platform_id]   — if declared in manifest
2. agent_file                           — fallback
```

### Search behaviour

`synsap search --platform cursor` returns packages where:
- `platform_target: all`, OR
- `platform_target` includes `cursor`

Packages targeting only `claude-code` are excluded from a `--platform cursor` search.

### Authoring guidance — generic vs specific

**Write `platform_target: all` when:**
- The skill or prompt content is plain instructional markdown with no platform-specific syntax
- You have not tested on specific platforms but have no reason to exclude them
- You want maximum reach

**Write a specific `platform_target` list when:**
- The prompt uses platform-specific syntax (e.g. Claude's XML tool use format)
- The skill depends on a feature only certain platforms support
- You have only tested on certain platforms and cannot vouch for others

### On SKILL.md and cross-platform compatibility

`SKILL.md` originates from Anthropic's Claude Code. It is not a universal protocol — it is a markdown file read by a language model. Because all supported platforms are LLM-based, a well-structured `SKILL.md` is readable by any platform regardless of whether that platform formally declares SKILL.md support. Publishers who have only tested on Claude Code may confidently set `platform_target: all` if the skill content is generic instructional markdown. Publishers should restrict `platform_target` only when their content uses syntax or patterns that are genuinely platform-specific.

---

## Versioning

All packages use **Semantic Versioning 2.0.0** (semver.org).

```
MAJOR.MINOR.PATCH[-prerelease][+build]

1.0.0          ← stable release
2.0.0          ← breaking change
2.0.0-beta.1   ← prerelease (not installed by default)
```

### What constitutes a breaking change

- Removing a variable from a prompt
- Changing a variable's type in a prompt
- Removing a skill from an agent's or bundle's dependency list
- Removing an inline skill from a bundle's `skills` list
- Adding a new **required** environment variable to an agent
- Narrowing `platform_target` (removing platforms that were previously targeted)
- Adding a `hooks` entry that was not present in a prior version (installs a new script)
- Changing `apply.mode` from `on_glob` or `on_description` to `always` (broadens injection scope)
- Adding a `runtime_hooks` entry to a bundle that was not present in a prior version

### Dependency ranges

```yaml
"@acme/code-reviewer": "^1.3"    # >=1.3.0 <2.0.0  (recommended)
"@acme/skill": "~2.1.0"          # >=2.1.0 <2.2.0
"@acme/skill": ">=1.0 <3.0"      # explicit range
"@acme/skill": "3.0.0"           # exact pin (discouraged)
```

> **Warning:** Exact pins are discouraged. They prevent users from receiving security patches. Use caret ranges (`^`) unless you have a specific reason to pin.

---

## Permissions schema

```yaml
permissions:

  filesystem:
    access: read-only | read-write | none
    paths:
      - "./"           # relative to project root
      - "~/.config/"

  shell:
    enabled: true | false
    commands:          # whitelist of allowed commands
      - "git"
      - "npm"

  network:
    outbound: true | false
    domains:
      - "api.github.com"
      - "*.amazonaws.com"

  env_read:
    - "HOME"
    - "GITHUB_TOKEN"
```

> **Note:** Omitting the `permissions` field does not mean the skill needs no permissions — it means permissions are **undeclared**. The CLI will warn the user.

---

## Registry-injected fields

These fields are injected by the registry at publish time. Authors must not set them manually — they will be overwritten.

| Field | Type | Description |
|---|---|---|
| `registry_id` | string | Globally unique ID assigned at first publish. |
| `published_at` | datetime | ISO 8601 timestamp of this version's publish. |
| `publisher` | string | Registry username of the account that published this version. |
| `checksum` | string | SHA-256 hash of the published package tarball. |
| `tarball_url` | url | URL to the package tarball. Stable URL per version. |
| `deprecated` | boolean | Set to true to deprecate a version. CLI warns on install. |
| `security_scan` | object | Result of the automated security scan: `status`, `score`, `findings[]`. |
| `download_count` | integer | Cumulative installs across all versions of this package. |
| `latest` | boolean | True if this is the latest non-prerelease version. |

---

## Unresolved questions

1. ~~**Should content be inline in the manifest or always in a separate file?**~~ **Resolved:** Option (c) — inline content is allowed up to 20 lines. `synsap publish` emits a warning if exceeded. `content_file` is recommended for anything non-trivial.

2. **Should the permission model use a whitelist or a capability system?** The current spec uses a whitelist. An alternative is declaring capability levels (read-only, network-access, shell-access) without enumerating specifics.

3. **How do we handle platform-specific extensions without polluting the core spec?** Options: (a) `x-{platform}:` extension namespace, (b) separate extension files, (c) no extensions in v1.

4. **What is the governance model for the AGENTS.md compatibility list?** Who decides which platform IDs are listed?

5. ~~**Should AGENT.md be standardised or left freeform?**~~ **Resolved:** Leave freeform for v1. AGENT.md is read by a language model, not a parser — the same reasoning that makes freeform SKILL.md work applies here. Standardise once real-world examples exist to learn from.

6. ~~**Should `platform_target` entries be validated against `AGENTS.md` at publish time?**~~ **Resolved:** Option (c) — the registry performs no validation of platform IDs at publish time. New platforms emerge faster than `AGENTS.md` gets updated; hard blocking or server-side warnings would penalise publishers targeting them early. The CLI warns locally if a `platform_target` entry is not found in `AGENTS.md`, but the publish succeeds regardless.

7. **Should the CLI warn when `platform_target` lists a platform not detected in the current project?** Example: user installs a package targeting `codex-cli` but no `.codex/` directory exists. Options: (a) silent skip, (b) info message, (c) warn and offer `--platform` flag guidance. Leaning toward (b).

8. **Should `platform_target: all` be stored explicitly in the registry, or normalised to the full platform list at publish time?** Storing `all` is simpler and forward-compatible as new platforms are added. Normalising to a list makes querying cheaper. Leaning toward storing `all` as-is.

9. ~~**Should a bundle be allowed to contain inline prompts as well as skills?**~~ **Resolved:** Yes — `prompts:` added to bundle alongside all other component types for consistency.

10. **Should inline bundle skills be individually addressable in the registry?** If `@obra/superpowers` bundles 14 skills, can a user install `@obra/superpowers/brainstorming` individually, or only the whole bundle? Options: (a) bundle-only install, (b) individual skills auto-published as separate packages, (c) individual install supported via bundle path syntax. Leaning toward (a) for v1 — simpler, avoids namespace conflicts.

11. **What is the hook execution sandbox?** Hook scripts have declared permissions but run in the user's shell environment. Should the CLI enforce a sandbox (e.g. restrict to declared paths and domains), or trust the declaration and run unrestricted? A hard sandbox is safer but complex to implement cross-platform.

12. **Should hook stdout/stderr be shown to the user by default, or only on failure?** Hooks that print setup instructions need their output shown. Hooks that run silently should not pollute install output. Leaning toward: show on failure; show always if hook exits 0 and outputs to stdout.

13. **How should conflicting rules from different packages be handled?** If two installed rule packages both use `apply.mode: always` and give contradictory instructions, the model receives both. Options: (a) last-installed wins and the other is silently shadowed, (b) the CLI warns at install time when two rules have overlapping scope and similar `apply.description`, (c) leave conflict resolution to the model. Leaning toward (b) — warn but don't block.

14. **Should `apply.globs` support negation patterns?** For example, `"!**/node_modules/**"` to exclude paths. Some platforms support negation in their glob frontmatter; others do not. Options: (a) support negation in the Synsap spec and have the CLI strip unsupported patterns, (b) positive patterns only in v1.

---

## Migration

### From a bare SKILL.md file

```bash
synsap init --from-skill ./SKILL.md
```

This reads the SKILL.md frontmatter and generates a `manifest.yaml` with the fields it can infer. `platform_target` defaults to `all`.

### From a GitHub-based skill repo

```bash
synsap init --from-github github.com/owner/repo/path/to/skill
```

---

*RFC-0001 · Synsap Manifest Specification · Draft · May 2026*
