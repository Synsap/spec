# RFC Process

The Synsap specification evolves through a public Request for Comments (RFC) process. This document explains how to propose changes, how RFCs are reviewed, and what it takes for an RFC to be accepted.

---

## Principles

- **Open.** Every change to the spec goes through a public RFC. No undisclosed changes.
- **Deliberate.** RFCs are not pull requests — they are proposals. Discussion comes before code.
- **Stable.** Once a field or behaviour is accepted into the spec, removing it requires a new RFC and a deprecation window.
- **Minimal.** The spec covers what is necessary for interoperability. Implementation details belong in the reference implementation, not the spec.

---

## RFC lifecycle

```
IDEA → DRAFT → PROPOSED → ACCEPTED → IMPLEMENTED
                              ↓
                           REJECTED
                              ↓
                           WITHDRAWN
```

| Status | Meaning |
|---|---|
| **Draft** | Author is working on it. Not yet ready for broad review. |
| **Proposed** | Ready for community review. Open for comment in GitHub Discussions. |
| **Accepted** | Merged into the spec. Implementations may begin. |
| **Implemented** | Reference implementation(s) ship the feature. |
| **Rejected** | Did not reach consensus. Closed with explanation. |
| **Withdrawn** | Author withdrew the proposal. |

---

## How to propose an RFC

### Step 1 — Check for prior art

Search [GitHub Discussions](https://github.com/synsap/spec/discussions) and existing RFCs for similar proposals. Duplicate proposals will be closed and pointed at the existing discussion.

### Step 2 — Open a discussion first

Before writing a full RFC, open a GitHub Discussion in the **Ideas** category with:
- What problem you're solving
- Why existing spec doesn't cover it
- A rough sketch of your proposed solution

This surfaces early feedback before you invest in a full write-up.

### Step 3 — Write the RFC

Copy the template below into a new file: `rfcs/RFC-XXXX-your-title.md` (use the next available number, or `RFC-DRAFT-your-title.md` if the number isn't assigned yet).

The RFC must include:

```markdown
# RFC-XXXX — Title

| Field | Value |
|---|---|
| RFC | XXXX |
| Title | Your RFC title |
| Status | Draft |
| Created | Month Year |
| Author | @your-github-username |
| Discussion | link to GitHub Discussion |

## Abstract
One paragraph summary of what this RFC proposes.

## Motivation
Why is this change needed? What problem does it solve?
Include real-world examples where possible.

## Design
The detailed specification. Use code blocks for examples.
Be precise — this is what implementors will build from.

## Drawbacks
Honest assessment of what this RFC makes harder or worse.

## Alternatives considered
What else was considered and why this approach was chosen.

## Unresolved questions
Questions that need community input before this RFC can be accepted.
```

### Step 4 — Open a pull request

Open a PR adding your RFC file. The PR description should link to the Discussion thread.

### Step 5 — Community review period

Proposed RFCs are open for community comment for a minimum of **14 days**. Breaking changes (changes that would invalidate existing packages) require **30 days**.

During this period:
- Anyone can comment on the GitHub Discussion
- The author is expected to respond to substantive questions
- The author may revise the RFC based on feedback

### Step 6 — Acceptance

An RFC is accepted when:
- The review period has passed
- No unresolved blocking objections remain
- At least two members of the core team have approved the PR

The PR is merged and the RFC status is updated to **Accepted**.

---

## What constitutes a breaking change

A breaking change is any spec change that would cause a previously valid package to fail validation, or a previously valid API call to fail. Breaking changes require:

- A 30-day review period (not 14)
- A deprecation notice in the CHANGELOG
- A migration path documented in the RFC

Examples of breaking changes:
- Adding a new **required** field to the manifest
- Removing or renaming an existing field
- Changing the type of an existing field
- Modifying an API endpoint's required parameters

Examples of non-breaking changes:
- Adding a new **optional** field to the manifest
- Adding a new API endpoint
- Clarifying ambiguous spec language (no behaviour change)
- Adding new values to an existing enum

---

## Core team

The core team reviews RFCs and makes acceptance decisions. The team is listed in [MAINTAINERS.md](MAINTAINERS.md). Initial membership is the founding team; new members are added by consensus of existing members.

---

## Code of conduct

All discussion must follow the [Code of Conduct](CODE-OF-CONDUCT.md). Disrespectful, dismissive, or personal comments will result in removal from the discussion.
