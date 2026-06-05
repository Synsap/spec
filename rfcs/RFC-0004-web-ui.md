# RFC-0004 — Web Registry UI

| Field | Value |
|---|---|
| RFC | 0004 |
| Title | Web Registry UI Specification |
| Status | **Draft** |
| Depends on | RFC-0001, RFC-0002, RFC-0003 |
| Created | May 2026 |
| Discussion | [github.com/synsap/spec/discussions/4](https://github.com/synsap/spec/discussions/4) |

---

## Abstract

This RFC specifies the web registry at `synsap.ai` — what pages exist, what each must do, and the UX requirements for each audience: developers browsing for packages, creators publishing and managing their work, and non-technical users who want to publish a prompt or browse agents without touching a terminal.

---

## What npmjs.com gets wrong — the brief

This spec is written against the known failures of the most-used registry UI:

| Problem | Our approach |
|---|---|
| Can't tell if a package is trustworthy | Security score, download trend, last-updated always visible — no digging |
| No dark mode | White default, dark mode toggle, system preference respected |
| Dependency display is limited | Interactive dependency graph on every package page |
| Publish process is complex | No-code publish flow — no terminal required |
| Package pages dump a wall of README | Structured sections: install → permissions → compatibility → deps → README |
| Search returns noise | Semantic search, rich filters, security status on every card |
| No creator analytics | Dashboard with download trends, install geography, dependent packages |

---

## Design principles

1. **Answer the question on arrival.** Every page answers its primary question above the fold. No hero sections on inner pages.
2. **Copy-paste is the primary action.** Every install command has a one-click copy button. No keystrokes between "I found it" and `Ctrl+V`.
3. **Trust signals everywhere.** Security score, download count, last published, and license visible on every card.
4. **Non-technical creators are first class.** The publish flow works without a terminal. The agent builder works without writing YAML.
5. **Fast by default.** Target < 1.2s LCP worldwide. Static generation for package pages. Edge-cached.
6. **Accessible, not an afterthought.** WCAG 2.1 AA minimum. Keyboard navigable throughout.
7. **No dark patterns.** No nag modals. No forced account creation to browse. No paid placement in organic search results.

---

## Site map

```
synsap.ai/
├── /                          Homepage
├── /packages                  Browse all packages
├── /@:scope/:name             Package page
│   └── /@:scope/:name/:ver    Specific version
├── /search?q=...              Search results
├── /publish                   No-code publish flow
├── /builder                   Visual agent builder
├── /~:username                User profile
├── /orgs/:org                 Organisation profile
├── /dashboard                 Creator dashboard (auth required)
│   ├── /dashboard/packages
│   ├── /dashboard/analytics
│   ├── /dashboard/tokens
│   └── /dashboard/settings
├── /docs                      Documentation hub
│   ├── /docs/getting-started
│   ├── /docs/cli
│   ├── /docs/publishing
│   └── /docs/spec             RFC viewer
├── /security                  Security advisories
└── /status                    Registry status page
```

---

## Homepage

Above the fold: headline, one-liner, three stat counters (packages, creators, installs), and the search bar.

Below fold:
- **Trending this week** — 4 package cards (type-labelled, with security score and download count)
- **Browse by category** — Engineering, Data, Content, Security, DevOps, Research, Comms, Finance, PM
- **Getting started** — developer path (CLI install command) and creator path (link to no-code publish)

---

## Search & discovery

### Ranking signals (public and documented)

| Signal | Weight | Notes |
|---|---|---|
| Text match (name, description, tags) | 40% | Exact name match boosted 3× |
| Download count (30-day, normalised) | 20% | Log scale |
| Security scan score | 15% | `warn` down-ranked; `fail` unlisted |
| Recency (last published) | 10% | Decays over 90 days of inactivity |
| Platform compatibility breadth | 10% | More platforms = more useful |
| README completeness | 5% | Heuristic check |

> **No paid search placement. Ever.** Sponsored packages may appear in a clearly labelled separate row, never mixed into organic results.

### Search UX requirements

- Results appear in < 200ms from keypress (debounced at 150ms)
- Instant dropdown preview of top 5 results while typing
- URL is always shareable: `/search?q=code+review&type=skill&platform=claude-code`
- Filter changes update URL immediately; browser back/forward works
- Empty state shows category suggestions and trending — never a blank page
- Semantic search: "something that reviews my code" finds code-reviewer packages

---

## Package page

The package page must answer in 10 seconds: is this worth installing?

**Above the fold:**
- Package type badge, scoped name, version selector
- One-click install command with copy button
- Security badge (score + status)
- Download count, last published, license, size
- Agent compatibility badges

**Tabs:**
- **Overview** — README rendered as markdown with syntax highlighting
- **Dependencies** — interactive dependency graph (D3 force-directed, colour-coded by type)
- **Versions** — full history with dates, publishers, download counts, deprecation status, manifest diff between versions
- **Security** — full scan report with findings, file, line, severity, and docs link
- **Activity** — download trend chart (30-day → 12-month), geographic distribution, dependent packages

> **The interactive dependency graph is not optional.** It is the single biggest trust feature missing from every existing registry. Build it at launch.

### Install command component

- Always visible, above the fold
- One-click copy; shows checkmark for 2 seconds after copy
- Updates live when version selector changes
- Toggle to show `--global` flag variant

### Security badge

| State | Display |
|---|---|
| `pass` | Emerald `★ 94 PASS` |
| `warn` | Amber `⚠ 71 WARN` — click to see findings |
| `pending` | Shown briefly post-publish while scan runs |

---

## No-code publish flow

The no-code publish flow is for prompt engineers, AI hobbyists, and anyone who wants to share without learning YAML or using a terminal. Target: under 3 minutes for a simple prompt package.

### Step 1 — Choose type

Seven cards: Prompt, Skill, Bundle, Rule, MCP Server, Command, Agent. Each with a description and "Select →" button. The Bundle card explains: "Ship a collection of skills as one install — no persona required. Equivalent to a Claude Code plugin." The Rule card explains: "Persistent coding standards or style guidance — injected into every relevant session automatically." The MCP Server card explains: "Publish an MCP server — local or remote — so anyone can install it with one command." The Command card explains: "An agent-executable command file — define a named workflow your agent can run on demand."

### Step 2 — Fill details

- Package name (scoped to user: `@username/name`)
- Version (defaults to `1.0.0`)
- Description (character counter)
- License (dropdown of SPDX identifiers)
- Model/agent compatibility (checkboxes)
- Tags (multi-select with add)
- Pricing (free / paid one-time / paid monthly)

### Step 3 — Write content

- For prompts: a multi-line text editor. Variables auto-detected as `{{variable_name}}` and shown with default fields below.
- Live test button: opens a split panel sending the prompt to a real model (Claude Haiku) so the creator sees output before publishing.
- For skills: SKILL.md file upload or editor.
- For agents: visual builder (see below) or manifest YAML editor.

### Step 4 — Review and publish

- Checklist of all validations
- Preview card showing how it will look on the registry
- Note about security scan (~15s after publish)
- "Publish package" button

---

## Visual agent builder

A drag-and-drop canvas where non-technical users compose an agent by selecting prompts, skills, and MCP tools — then publish as a versioned package.

**Three-panel layout:**
- Left: searchable component library (prompts, skills, MCP tools from the registry)
- Centre: composition canvas — drag components onto the agent, reorder, remove
- Right: agent config form (name, description, character, model, tags, pricing)

**Features:**
- Manifest preview drawer — generated `manifest.yaml` shown in real-time as components are added
- Code mode — editable YAML editor that stays in sync with the canvas
- Permission summary — accumulates all permissions as components are added
- Conflict detection — if two added skills have incompatible dependency versions, a warning appears inline
- Autosave to localStorage every 30 seconds

---

## Creator dashboard

Answers the questions every creator actually asks: Is anyone installing this? Where are they? What's trending?

**Overview page:**
- Three stat cards: total packages, total installs this month, month-over-month change
- 30-day download sparkline across all packages
- Top 3 packages by installs
- Recent activity feed (publishes, scan results, install milestones)

**Analytics drill-down:**
- Line chart: daily installs, 30-day default expanding to 12-month
- By agent: install breakdown by agent runner (claude-code, cursor, codex-cli…)
- By version: which versions are actually being used
- Geographic distribution
- Top dependent packages (other registry packages depending on yours)
- Export any view as CSV or JSON

**Milestone notifications:** dashboard notification + optional email at 100, 500, 1k, 5k, 10k, 50k, 100k installs. Public Hall of Fame at > 10k installs.

---

## Tech stack

| Layer | Choice | Rationale |
|---|---|---|
| Framework | Next.js 15 (App Router) | RSC for fast package pages, client for interactive UI |
| Styling | Tailwind CSS 4 | Consistent tokens, dark mode via CSS variables |
| UI components | shadcn/ui (own copy) | Accessible, composable, not a runtime dependency |
| Charts | Recharts | React-native, accessible |
| Graph viz | D3.js (deps tab only) | Full control; lazy-loaded |
| Search index | Typesense (self-hosted) | Open-source, fast, no Algolia dependency |
| Markdown | next-mdx-remote + rehype | Server-side, safe HTML, syntax highlighting |
| Auth | NextAuth.js v5 | GitHub OAuth, server-side sessions |
| Deployment | Vercel or Cloudflare Pages | Edge network, CDN, preview deployments |

### Performance targets

| Metric | Target |
|---|---|
| LCP (package page) | < 1.2s |
| Search results | < 200ms |
| JS bundle (homepage) | < 80KB |
| Lighthouse score | > 95 |
| WCAG compliance | AA (2.1) |

### Security hardening

- README rendered server-side with strict HTML allowlist — no scripts, no iframes
- Content Security Policy headers on all pages
- Package names in URLs validated before any DB query
- Rate limiting on the publish flow frontend (not just API)
- No user-uploaded binary assets rendered in browser

---

## Unresolved questions

1. **Should the visual agent builder support importing from an existing GitHub repo?**
2. **How do we handle extremely long README files without degrading page performance?** (leaning: lazy-load below fold)
3. **Should the live test panel call the real Anthropic API?** (real API, rate-limited — open for cost modelling)
4. **What is the content moderation strategy for paid packages?** (open — critical before launch)
5. **Should the dependency graph support "why is this installed" queries?** (yes, ship in v1)

---

*RFC-0004 · Web Registry UI · Draft · May 2026*
