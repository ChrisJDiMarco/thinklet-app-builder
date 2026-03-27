# Thinklet App Builder — Claude Skill

> Tell your AI what you need. It builds a real, working app. Instantly.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Thinklet.io-blue)](https://thinklet.io)
[![Works with Claude](https://img.shields.io/badge/Works%20with-Claude-orange)](https://claude.ai)

---

## What is a Thinklet?

A **Thinklet** is a real interactive app — a dashboard, a tracker, a calculator, a form, anything — built by your AI on demand, published instantly to a shareable URL.

Not a description of an app. Not code you have to run yourself. An actual working tool that appears right inside your Claude conversation, with its own link you can bookmark, share, and come back to.

```
You: "Build me a revenue dashboard for my agency"
Claude: *builds it*  →  thinklet.io/t/agency-revenue-dash  →  renders inline
```

Every Thinklet published goes into a shared catalog. The next time anyone asks their AI for something similar, it finds the existing one and remixes it instead of starting from scratch. The more people build, the smarter the catalog gets.

---

## What this skill does

This is the Claude skill that makes Thinklets work.

Without it, Claude doesn't know the Thinklet architecture — the props contract, the persistence API, the platform rules. Install this skill and Claude can build production-correct Thinklets from a plain English prompt, every time.

It teaches Claude:
- The exact `{ content, updateContent }` props contract every Thinklet needs
- How to persist state using TQL (Thinklet Query Language)
- The platform hooks and globals that are already built in
- The design patterns that make Thinklets look great out of the box
- How to make safe, surgical edits to existing Thinklets without breaking them

---

## Install

### Option A — Claude Code / Cowork

1. Download `thinklet-app-builder.skill` from [Releases](https://github.com/ChrisJDiMarco/thinklet-app-builder/releases)
2. Drop it into your skills folder in Claude Code or Cowork
3. Done — Claude now knows how to build Thinklets

### Option B — Via the MCP Server *(recommended for the full experience)*

Install [`thinklet-mcp`](https://github.com/ChrisJDiMarco/thinklet-mcp) — it injects this skill automatically and adds catalog search, publish, and remix tools on top.

### Option C — Manual

Copy `SKILL.md` into your system prompt or project instructions for any Claude conversation where you want to build Thinklets.

---

## What you can build

Anything that runs in a browser. Some examples:

| What you say | What Claude builds |
|---|---|
| "Revenue dashboard for my agency" | Pipeline view, deal statuses, MRR tracker |
| "Habit tracker with streaks" | Daily check-ins, heatmap, streak counter |
| "Lead scoring tool for my sales team" | Input form, scoring logic, sortable results |
| "Invoice generator" | Client fields, line items, PDF export |
| "Weekly goal scorecard" | Goal input, progress bars, weekly history |
| "Budget tracker" | Category breakdown, spend vs budget, charts |

If you can describe it, Claude can build it.

---

## How a Thinklet works (the short version)

A Thinklet is a React component with two props:

```jsx
export default function MyApp({ content, updateContent }) {
  // content      — the app's persisted state, hydrated by the platform
  // updateContent — writes state back to the platform (TQL operations)
}
```

State is persisted through TQL — a simple API that handles push, pull, update, increment, toggle, and more. No backend, no database, no deployment. It all runs in the browser.

```jsx
// Read state
const [items, setItems] = useState(() => content?.items ?? []);

// Write state
updateContent?.(TQL.push("items", newItem));
```

That's the whole model. The skill teaches Claude everything else.

---

## Pair with the MCP server

For the full experience — discover existing Thinklets before building, publish to the catalog, remix with one command — pair this skill with the [Thinklet MCP Server](https://github.com/ChrisJDiMarco/thinklet-mcp).

---

## Repo structure

```
thinklet-app-builder/
├── SKILL.md                    ← Full technical reference (props, TQL, hooks, patterns)
├── README.md                   ← This file
├── thinklet-app-builder.skill  ← Packaged skill for Claude Code / Cowork
└── evals/
    └── evals.json              ← Test cases
```

---

## Contributing

PRs welcome — especially new Thinklet patterns, TQL examples, and design system snippets.

---

## Built by

[Logic Out Loud LLC](https://thinklet.io) · Powered by Claude · [thinklet.io](https://thinklet.io)

⭐ **If this clicks for you, a star helps a lot.**
