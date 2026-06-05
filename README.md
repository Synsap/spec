# Synsap Spec

> **The open specification for the Synsap registry** — where anyone can publish, discover, and share AI agent prompts, skills, agents, and more.

[![Status](https://img.shields.io/badge/status-draft-amber)](#)
[![License](https://img.shields.io/badge/license-CC0%201.0-blue)](#license)
[![RFCs](https://img.shields.io/badge/RFCs-7-brightgreen)](#rfcs)
[![Discord](https://img.shields.io/badge/discussion-GitHub%20Discussions-purple)](#community)

---

## What is Synsap?

**Syn** (Synapse / Synthesis) + **Sap** (Sapience / Homo Sapiens) = *Synthesized Intelligence*

Synsap is the open registry where anyone can publish, discover, and share reusable AI building blocks — prompts, skills, agents, and everything in between.

**The registry is the product.** You browse `synsap.ai` to find what you need, read it, test it live, and download it. The `synsap` CLI is a helper tool that wires downloaded packages into your local agent platform automatically — but it is not required. Everything published to the registry is available to view, copy, and use directly from the web.

### What you can do on synsap.ai

- **Browse and search** across seven package types with security scores, download trends, and compatibility badges
- **Read** the full package content — manifests, skill definitions, agent personalities, rule files
- **Test prompts live** — send any prompt package to a real model and see the output before you use it
- **Download** any package directly — no CLI required
- **Publish** your own packages — with or without a terminal (no-code publish flow available)
- **Install** to your local agent platform in one command if you want automated wiring

```bash
# Optional: wire a package into your local agent platform automatically
synsap install @acme/fullstack-engineer
```

Seven package types. One registry.

| Type | What it is | Example |
|---|---|---|
| **Prompt** | A versioned, parameterised text template — share and reuse across projects and teams | `@acme/code-reviewer` |
| **Skill** | A SKILL.md-compatible capability, optionally multi-file | `@acme/docker-deployer` |
| **Bundle** | A versioned collection of components that installs as a unit | `@obra/superpowers` |
| **Rule** | Persistent context-injection guidance (coding standards, style rules) | `@acme/typescript-rules` |
| **MCP Server** | A local (stdio) or remote (http) MCP server — one install wires the config | `@acme/mcp-filesystem` |
| **Command** | An agent-executable command file — a named workflow the agent runs on demand | `@acme/deploy-command` |
| **Agent** | A full agent with its own character, prompts, skills, and MCP servers | `@acme/fullstack-engineer` |

---

## The problem we're solving

The AI agent skills ecosystem is growing fast — and breaking.

- **36%** of published skills contain security flaws *(Snyk ToxicSkills, Feb 2026)*
- **13.4%** contain critical issues including active malware *(Snyk ToxicSkills, Feb 2026)*
- **0** existing registries cover all three layers: prompts, skills, and agents
- **500+** new skills published daily, outpacing security infrastructure

Every existing platform covers skills only. Nobody has built the full stack. Nobody has built it with security scanning, dependency resolution, and a creator economy. That is what this specification defines.

---

## RFCs

All specifications are written as Requests for Comments. They are **drafts** — open for community input before being accepted. See [RFC-PROCESS.md](RFC-PROCESS.md) for how to contribute.

| RFC | Title | Status |
|---|---|---|
| [RFC-0001](rfcs/RFC-0001-manifest-spec.md) | Manifest Specification | Draft |
| [RFC-0002](rfcs/RFC-0002-cli-spec.md) | CLI Specification — `synsap` | Draft |
| [RFC-0003](rfcs/RFC-0003-registry-api.md) | Registry API | Draft |
| [RFC-0004](rfcs/RFC-0004-web-ui.md) | Web Registry UI | Draft |
| [RFC-0005](rfcs/RFC-0005-security-scanner.md) | Security Scanner | Draft |
| [RFC-0006](rfcs/RFC-0006-private-registry.md) | Private Registry Protocol | Draft |
| [RFC-0007](rfcs/RFC-0007-monetisation.md) | Monetisation & Payouts | Draft |

---

## Quick start — reading the spec

If you're new, read in this order:

1. **[RFC-0001](rfcs/RFC-0001-manifest-spec.md)** — understand what a package looks like (the manifest format for all seven types)
2. **[RFC-0003](rfcs/RFC-0003-registry-api.md)** — understand the registry API (how packages are stored, fetched, searched, and published)
3. **[RFC-0004](rfcs/RFC-0004-web-ui.md)** — understand the web registry (browsing, testing, no-code publishing)
4. **[RFC-0002](rfcs/RFC-0002-cli-spec.md)** — understand the CLI (optional install wiring for local agent platforms)
5. The rest in any order depending on your interest

---

## Repository structure

```
synsap/spec
├── README.md               ← you are here
├── RFC-PROCESS.md          ← how to propose changes
├── AGENTS.md               ← agent compatibility list
├── rfcs/
│   ├── RFC-0001-manifest-spec.md
│   ├── RFC-0002-cli-spec.md
│   ├── RFC-0003-registry-api.md
│   ├── RFC-0004-web-ui.md
│   ├── RFC-0005-security-scanner.md
│   ├── RFC-0006-private-registry.md
│   └── RFC-0007-monetisation.md
└── examples/
    ├── prompt-example/
    │   └── manifest.yaml
    ├── skill-example/
    │   ├── manifest.yaml
    │   └── SKILL.md
    └── agent-example/
        ├── manifest.yaml
        └── AGENT.md
```

---

## About the registry

**Synsap Registry** (`synsap.ai`) — open spec, open protocol, commercial service. The specification is CC0 and open for community input via RFCs. The public registry is free to browse and publish on. Private and enterprise tiers, self-hosted registries, and a creator marketplace are available for teams and organisations. The `synsap` CLI is one way to consume it; the web UI and API are equally valid paths.

---

## Community

- **Discussions:** [github.com/synsap/spec/discussions](https://github.com/synsap/spec/discussions)
- **RFC comments:** Open a discussion tagged with the RFC number (e.g. `rfc-0001`)
- **Bug reports:** Open an issue
- **Security issues:** See [SECURITY.md](SECURITY.md)

---

## License

The Synsap specification is published under [Creative Commons CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — effectively public domain. You are free to implement it, build on it, or fork it without restriction.

The reference implementation (CLI, registry server) is MIT licensed at [github.com/synsap/cli](https://github.com/synsap/cli) and [github.com/synsap/registry](https://github.com/synsap/registry).

---

*Synsap — Synthesized Intelligence. Connected Wisdom.*
