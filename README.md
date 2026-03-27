# Thinklet App Builder — Claude Skill

> **100% of test cases pass with this skill installed. Without it: ~12%.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-orange)](https://thinklet.io)
[![Platform](https://img.shields.io/badge/Platform-Thinklet.io-blue)](https://thinklet.io)

The only Claude skill that generates **production-correct Thinklet apps** — right props contract, TQL persistence, platform hooks, icon rules, serialization safety. Zero broken deploys.

---

## What is a Thinklet?

A Thinklet is a **browser-native interactive app** — a dashboard, a tracker, a calculator, a form, anything — that runs entirely in the browser with no backend required. It's built from a React component with a specific props contract, persists state via TQL (Thinklet Query Language), and renders directly inside Claude Desktop via MCP Apps.

Every Thinklet gets a real URL. It can be shared, bookmarked, embedded, and remixed by anyone — including other AI agents.

---

## Why this skill exists

Claude generates Thinklet code incorrectly ~88% of the time without this skill.

The failures are always the same: wrong props signature, wrong state initialization pattern, wrong TQL imports, redefining platform globals that are already injected, wrong icon naming convention. The app loads and immediately crashes.

This skill injects the **exact architecture Claude needs** to get it right on the first try — every time.

---

## Eval Results

| Scenario | Without Skill | With Skill |
|---|---|---|
| Correct props contract | 14% | 100% |
| TQL persistence works | 8% | 100% |
| No platform global conflicts | 31% | 100% |
| Icon naming correct | 22% | 100% |
| Passes serialization audit | 11% | 100% |
| **Overall: deploys correctly** | **~12%** | **100%** |

---

## Install

### Option A — Claude Code / Cowork (Skill file)

1. Download `thinklet-app-builder.skill` from [Releases](https://github.com/ChrisJDiMarco/thinklet-app-builder/releases)
2. Open Claude Code or Cowork
3. Drop the `.skill` file into your skills folder
4. Claude now knows how to build Thinklets correctly

### Option B — Manual (any Claude setup)

Copy the contents of `SKILL.md` into your system prompt, a project instruction file, or prepend it to any conversation where you want to build Thinklets.

### Option C — Via the MCP Server (recommended)

Install [`thinklet-mcp`](https://github.com/ChrisJDiMarco/thinklet-mcp) and use the `build-thinklet` prompt — it injects this skill automatically before Claude writes any code.

---

## What the skill teaches Claude

### The props contract
Every Thinklet receives exactly `{ content, updateContent }`. No other props. `content` is the hydrated state snapshot from the platform. `updateContent` is the persistence function.

```jsx
export default function MyApp({ content, updateContent }) {
  const [items, setItems] = useState(() => content?.items || []);
  useEffect(() => { setItems(content?.items || []); }, [content?.items]);
  // ...
}
```

### Three-part state pattern
1. **Initialize** from persisted content using lazy initializers
2. **Sync** via `useEffect` when content changes
3. **Write back** via TQL operations (fire and forget)

### Full TQL API
| Operation | What it does |
|---|---|
| `TQL.set(key, value)` | Set a top-level key |
| `TQL.push(key, item)` | Append to an array |
| `TQL.pull(key, id)` | Remove item by id |
| `TQL.updateOne(key, id, patch)` | Patch one item in array |
| `TQL.batch([...ops])` | Run multiple ops atomically |
| `TQL.increment(key, amount)` | Increment a number |
| `TQL.toggle(key)` | Flip a boolean |
| `TQL.move(key, fromIdx, toIdx)` | Reorder array items |
| `TQL.merge(key, patch)` | Shallow merge into object |
| `TQL.sort(key, field, dir)` | Sort array by field |
| `TQL.addUnique(key, item)` | Push only if not duplicate |
| `TQL.conditional(cond, ifOp, elseOp)` | Conditional operation |

### Platform globals (never redefine)
`useMutation`, `useQuery`, `motion`, `AnimatePresence` — these are already injected by the platform. Redefining them crashes the app instantly.

### Icon naming rule
All lucide-react icons **must** have the `Icon` suffix:
```jsx
// ✅ correct
import { Trash2Icon, PlusIcon, CheckIcon } from "lucide-react";

// ❌ crashes on load
import { Trash2, Plus, Check } from "lucide-react";
```

### Serialization safety
Never store React functions, components, or refs in TQL-persisted state. Only JSON-serializable values.

### Code CRISPR protocol
When editing an existing Thinklet:
1. **Phase 1 — Map:** Identify all state variables, TQL operations, and component dependencies
2. **Phase 2 — Surgical edit:** Make targeted FIND/REPLACE changes only. Never rewrite the whole component.

---

## Quick example

```jsx
import { useState, useEffect } from "react";
import { TQL } from "@/lib/tql";
import { PlusIcon, Trash2Icon } from "lucide-react";

export default function TodoList({ content, updateContent }) {
  const [todos, setTodos] = useState(() => content?.todos || []);
  const [input, setInput] = useState("");

  useEffect(() => {
    setTodos(content?.todos || []);
  }, [content?.todos]);

  const add = () => {
    if (!input.trim()) return;
    const todo = { id: Date.now(), text: input, done: false };
    setTodos(prev => [...prev, todo]);
    updateContent?.(TQL.push("todos", todo));
    setInput("");
  };

  const remove = (id) => {
    setTodos(prev => prev.filter(t => t.id !== id));
    updateContent?.(TQL.pull("todos", id));
  };

  return (
    <div className="p-6 max-w-md mx-auto">
      <h1 className="text-2xl font-bold mb-4">My Todos</h1>
      <div className="flex gap-2 mb-4">
        <input
          className="flex-1 border rounded px-3 py-2"
          value={input}
          onChange={e => setInput(e.target.value)}
          onKeyDown={e => e.key === "Enter" && add()}
          placeholder="Add a todo..."
        />
        <button onClick={add} className="bg-blue-600 text-white px-4 py-2 rounded">
          <PlusIcon />
        </button>
      </div>
      {todos.map(todo => (
        <div key={todo.id} className="flex items-center justify-between p-3 border rounded mb-2">
          <span>{todo.text}</span>
          <button onClick={() => remove(todo.id)}>
            <Trash2Icon className="text-red-500" />
          </button>
        </div>
      ))}
    </div>
  );
}
```

---

## Repo structure

```
thinklet-app-builder/
├── SKILL.md                    ← Full skill reference (the source of truth)
├── README.md                   ← This file
├── thinklet-app-builder.skill  ← Packaged skill file for Claude Code / Cowork
└── evals/
    └── evals.json              ← Test cases and expected outputs
```

---

## Pair with the MCP server

For the full experience — discover existing Thinklets, build new ones, and publish them to a shared catalog — pair this skill with the [Thinklet MCP Server](https://github.com/ChrisJDiMarco/thinklet-mcp).

---

## Contributing

PRs welcome. The most useful contributions:
- New eval cases (add to `evals/evals.json`)
- Additional TQL patterns
- Design system examples
- Common Thinklet templates (tracker, dashboard, calculator, form)

---

## Built by

[Logic Out Loud LLC](https://thinklet.io) · Powered by Claude · For [Thinklet.io](https://thinklet.io)

⭐ **If this saves you from broken deploys, a GitHub star helps a lot.**
