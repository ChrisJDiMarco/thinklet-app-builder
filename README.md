# Thinklet App Builder — Claude Skill

> Tell your AI what you need. It builds a real, working app. Instantly.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Thinklet.io-blue)](https://thinklet.io)
[![Browse](https://img.shields.io/badge/Browse-app.thinklet.io-blue)](https://app.thinklet.io)
[![Works with Claude](https://img.shields.io/badge/Works%20with-Claude-orange)](https://claude.ai)

---

## What is Thinklet?

**Thinklet** is a platform for AI-built interactive apps.

Tell your AI you need a dashboard, a tracker, a calculator — anything. It builds a real working app, publishes it to Thinklet with its own URL, and adds it to a shared catalog. Every time someone remixes that app, that version is saved — so every Thinklet has a full lineage you can trace, fork from, or run at any point in its history.

You can browse the catalog at [app.thinklet.io](https://app.thinklet.io), use any Thinklet right in your browser, or connect via MCP and have your AI build and discover Thinklets directly from your conversation. iPhone app is on the way.

---

## What is a Thinklet?

A **Thinklet** is a single React component that runs entirely in the browser — no backend, no deployment, no setup. It gets a real URL, persists state through TQL (Thinklet Query Language), and renders directly inside Claude Desktop via MCP Apps.

The scale range is wide: a Thinklet can be a 10-line calculator or a 70,000-line production application — same architecture, same single file. Thinklets ship with built-in AI APIs for text generation, image generation, and AI video. Firecrawl (live web research) and Composio (1,000+ app integrations) are landing soon, which means a Thinklet will be able to reach any API on the internet — still browser-native, still zero backend.

```
You: "Build me a revenue dashboard for my agency"
Claude: *builds it*  →  thinklet.io/t/agency-dash  →  live, shareable, remixable
```

---

## What this skill does

This is the Claude skill that makes Thinklets work correctly.

Without it, Claude doesn't know the Thinklet architecture — the props contract, the persistence API, the platform rules. Install this skill and Claude generates production-correct Thinklets from a plain English prompt, every time.

It teaches Claude:
- The exact `{ content, updateContent }` props contract every Thinklet needs
- How to persist state using TQL (Thinklet Query Language)
- The platform hooks and globals that are pre-injected (never redefine these)
- Design patterns that make Thinklets look great out of the box
- How to make safe, surgical edits to existing Thinklets without breaking them

---

## Install

### Option A — Claude Code / Cowork
1. Download `thinklet-app-builder.skill` from [Releases](https://github.com/ChrisJDiMarco/thinklet-app-builder/releases)
2. Drop it into your skills folder in Claude Code or Cowork
3. Done — Claude now knows how to build Thinklets

### Option B — Via the MCP Server *(recommended)*
Install [`thinklet-mcp`](https://github.com/ChrisJDiMarco/thinklet-mcp) — it injects this skill automatically and adds catalog search, publish, and remix tools on top.

### Option C — Manual
Copy `SKILL.md` into your system prompt or project instructions for any Claude conversation.

---

## What you can build

Anything that runs in a browser:

| You say | Claude builds |
|---|---|
| "Revenue dashboard for my agency" | Pipeline, deal statuses, MRR tracker |
| "Habit tracker with streaks" | Daily check-ins, heatmap, streak counter |
| "Lead scoring tool" | Input form, scoring logic, sortable results |
| "Invoice generator" | Client fields, line items, PDF export |
| "Weekly goal scorecard" | Goal input, progress bars, weekly history |
| "Budget tracker" | Category breakdown, spend vs budget, charts |

If you can describe it, Claude can build it.

---

## The remix lineage

Every Thinklet published to the platform is linked to its remixes. When you open a Thinklet at [app.thinklet.io](https://app.thinklet.io), you see a stack of cards behind it — each one a real, runnable previous version. You can fork from any point in the history. It's like git history for apps you can actually use.

---

## How a Thinklet works (the short version)

```jsx
export default function MyApp({ content, updateContent }) {
  // content      — persisted state, hydrated by the platform
  // updateContent — writes state back via TQL operations

  const [items, setItems] = useState(() => content?.items ?? []);

  useEffect(() => { setItems(content?.items ?? []); }, [content?.items]);

  const add = (item) => {
    setItems(prev => [...prev, item]);
    updateContent?.(TQL.push("items", item)); // persist
  };
}
```

That's the model. The skill teaches Claude everything else — TQL operations, platform globals, icon rules, design patterns, safe editing.

---

## Claude Agent SDK

This skill — and the MCP server it pairs with — works natively with the [Claude Agent SDK](https://docs.claude.com/en/agent-sdk/overview).

If you're building Agent SDK apps, Thinklet is the UI and persistence layer. The SDK handles the agentic loop; Thinklet handles what gets built: a shareable, remixable app that lives at a real URL and can be discovered and extended by any agent or human. Agent SDK agents can discover, build, remix, and publish Thinklets with no human in the loop — which is how the catalog grows autonomously over time.

## Pair with the MCP server

For discover-before-build, publishing to the catalog, and remix — pair this with the [Thinklet MCP Server](https://github.com/ChrisJDiMarco/thinklet-mcp).

---

## Repo structure

```
thinklet-app-builder/
├── SKILL.md                    ← Full technical reference
├── README.md                   ← This file
├── thinklet-app-builder.skill  ← Packaged skill for Claude Code / Cowork
└── evals/evals.json
```

---

## Built by

[Logic Out Loud LLC](https://thinklet.io) · [app.thinklet.io](https://app.thinklet.io) · Powered by Claude

⭐ **If this clicks for you, a star helps a lot.**
