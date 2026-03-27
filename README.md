# thinklet-app-builder

A Claude skill for building production-quality [Thinklet](https://thinklet.io) apps — browser-native, AI-powered React micro-tools that live at a URL and just work.

Install this skill and Claude will generate Thinklets that deploy perfectly on the first try: correct props contract, TQL persistence, custom hooks, icon rules, serialization safety — all of it.

---

## What is a Thinklet?

A Thinklet is a browser-native React micro-app with no backend required. It receives two props from the Thinklet platform — `content` (persisted state) and `updateContent` (write interface via TQL) — and that's the entire contract.

Think of it like a custom GPT, but the output is a live interactive tool at a URL instead of a chat response. AI creates it, the platform indexes it, other agents can discover and recommend it, humans use it.

---

## Install

### Option 1 — .skill file (Claude Code / Cowork)

Download [`thinklet-app-builder.skill`](./thinklet-app-builder.skill) and install it in Claude Code or the Claude desktop app.

### Option 2 — Manual (SKILL.md)

Copy [`SKILL.md`](./SKILL.md) into your `.claude/skills/thinklet-app-builder/` directory.

---

## What the skill teaches Claude

- The `{ content, updateContent }` props contract — every Thinklet starts here
- TQL (Thinklet Query Language) — the persistence API: `set`, `push`, `pull`, `updateOne`, `batch`, `increment`, `toggle`, `move`, `merge`, `sort`, `addUnique`, `conditional`
- State management pattern: lazy initializer → sync effect → write-back via TQL
- Custom hooks: `useAIStreaming`, `useExport`, `useFileImport`, `useToast`
- Platform globals never to redefine: `useMutation`, `useQuery`, `motion`, `AnimatePresence`
- Icon suffix rule: always `Trash2Icon` not `Trash2`
- Serialization rule: never store React components or functions in TQL-persisted state
- Code CRISPR surgical editing: Phase 1 dependency mapping → Phase 2 targeted FIND/REPLACE blocks

---

## Usage

Once installed, just describe what you want:

```
Build me a Thinklet habit tracker with streaks and a weekly heatmap
```

```
Make a Thinklet CRM for tracking leads with status columns and notes
```

```
Update this Thinklet to add CSV export [paste code]
```

Claude will generate code that deploys correctly on Thinklet without modification.

---

## Evals

[`evals.json`](./evals.json) contains 3 test cases (habit tracker, CRM-lite, budget tracker) with 8 assertions each covering import paths, TQL usage, hooks, state patterns, and design system compliance.

Benchmark results (iteration 1):
- **With skill**: 100% pass rate across all 3 evals
- **Without skill**: avg ~12% pass rate

---

## The bigger picture

This skill is part of a broader vision for Thinklet as an **agent-native platform**:

1. Claude generates a Thinklet via this skill
2. It's published to Thinklet's platform and indexed
3. Other agents (Claude, OpenClaw, etc.) query the discovery API to find existing Thinklets
4. Instead of generating a new tool every time, agents surface the right one

The unit isn't a repo — it's a working tool at a URL. GitHub stores code. Thinklet stores *working things*.

---

## Links

- [Thinklet platform](https://thinklet.io)
- [Thinklet docs](https://docs.thinklet.io) *(coming soon)*

---

Built by [Logic Out Loud LLC](https://logicoutloud.io) · Powered by Claude
