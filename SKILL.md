# Thinklet App Builder — Full Skill Reference

> Read this entire document before writing any Thinklet code.
> Following it exactly is the difference between code that deploys on the first try and code that crashes on load.

---

## What is a Thinklet?

A Thinklet is a **browser-native interactive React app** — a dashboard, tracker, calculator, form, tool, or any UI — that:
- Runs entirely in the browser (no backend, no server)
- Receives and persists state via the `{ content, updateContent }` props contract
- Gets a real shareable URL on publish
- Renders inline inside Claude Desktop via MCP Apps

---

## The Props Contract

Every Thinklet is a default-exported React component receiving exactly these two props:

```jsx
export default function MyApp({ content, updateContent }) {
  // content      — hydrated state from the platform (may be undefined or partial)
  // updateContent — persistence function (may be undefined on first render)
}
```

**Never add other props.** Never use prop destructuring with defaults at the function signature level for content values — use lazy initializers inside `useState` instead.

---

## The Three-Part State Pattern

Every piece of persisted state follows this exact pattern — no exceptions:

```jsx
// 1. INITIALIZE from content using lazy initializer (runs once)
const [items, setItems] = useState(() => content?.items ?? []);

// 2. SYNC when content changes (platform may update content externally)
useEffect(() => {
  setItems(content?.items ?? []);
}, [content?.items]);

// 3. WRITE BACK via TQL (fire and forget — never await)
const addItem = (item) => {
  setItems(prev => [...prev, item]);              // update local state immediately
  updateContent?.(TQL.push("items", item));       // persist async — optional chain always
};
```

### Rules
- **Local state first** — update React state immediately for instant UI feedback, then persist
- **Functional updates always** — use `prev => ...` form to avoid stale closures
- **Never mutate** — return new array/object references
- **Guard updateContent** — always use `updateContent?.()` since it may be undefined on first render
- **TQL only for persisted data** — use regular `useState` for ephemeral UI state (modals, inputs, loading)

---

## TQL — Thinklet Query Language

Import: `import { TQL } from "@/lib/tql";`

| Operation | Signature | Use for |
|---|---|---|
| `TQL.set` | `TQL.set(key, value)` | Replace a top-level key entirely |
| `TQL.push` | `TQL.push(key, item)` | Append item to array |
| `TQL.pull` | `TQL.pull(key, id)` | Remove item from array by `.id` |
| `TQL.updateOne` | `TQL.updateOne(key, id, patch)` | Patch one item in array by `.id` |
| `TQL.batch` | `TQL.batch([op1, op2, ...])` | Run multiple ops atomically |
| `TQL.increment` | `TQL.increment(key, amount?)` | Increment a number (default +1) |
| `TQL.toggle` | `TQL.toggle(key)` | Flip a boolean |
| `TQL.move` | `TQL.move(key, fromIndex, toIndex)` | Reorder array items |
| `TQL.merge` | `TQL.merge(key, patch)` | Shallow merge into object |
| `TQL.sort` | `TQL.sort(key, field, "asc"\|"desc")` | Sort array by field |
| `TQL.addUnique` | `TQL.addUnique(key, item)` | Push only if not already present |
| `TQL.conditional` | `TQL.conditional(cond, ifOp, elseOp)` | Conditional operation |

### Batch pattern (atomic multi-field update)
```jsx
updateContent?.(TQL.batch([
  TQL.push("tasks", newTask),
  TQL.increment("taskCount"),
  TQL.set("lastUpdated", new Date().toISOString()),
]));
```

---

## Custom Hooks

### `useAIStreaming` — stream AI responses into the UI
```jsx
import { useAIStreaming } from "@/hooks/useAIStreaming";

const { streamText, isStreaming, streamedContent } = useAIStreaming();

// Usage
await streamText({
  prompt: "Summarize this data: " + JSON.stringify(data),
  onChunk: (chunk) => setOutput(prev => prev + chunk),
});
```

### `useExport` — export Thinklet data
```jsx
import { useExport } from "@/hooks/useExport";

const { exportCSV, exportJSON } = useExport();
exportCSV(rows, "my-data.csv");
exportJSON(data, "my-data.json");
```

### `useFileImport` — import files into the Thinklet
```jsx
import { useFileImport } from "@/hooks/useFileImport";

const { importCSV, importJSON } = useFileImport();
const rows = await importCSV(); // opens file picker, returns parsed rows
```

### `useToast` — show notifications
```jsx
import { useToast } from "@/hooks/useToast";

const { toast } = useToast();
toast({ title: "Saved!", description: "Your changes are persisted.", variant: "success" });
```

---

## Platform Globals — NEVER Redefine

These are pre-injected by the platform. Redefining them crashes the app instantly.

| Global | What it is |
|---|---|
| `useMutation` | TanStack Query mutation hook |
| `useQuery` | TanStack Query query hook |
| `motion` | Framer Motion motion factory |
| `AnimatePresence` | Framer Motion AnimatePresence component |
| `useState` | React — already globally available |
| `useEffect` | React — already globally available |
| `useRef` | React — already globally available |
| `useCallback` | React — already globally available |
| `useMemo` | React — already globally available |

---

## Icon Naming Rule — CRITICAL

All lucide-react icons **must** have the `Icon` suffix. Without it the app crashes on load.

```jsx
// ✅ CORRECT
import { Trash2Icon, PlusIcon, CheckIcon, ArrowRightIcon, XIcon } from "lucide-react";

// ❌ WRONG — crashes immediately
import { Trash2, Plus, Check, ArrowRight, X } from "lucide-react";
```

---

## Serialization Safety

**Never store these in TQL-persisted state** (they cannot be JSON-encoded):
- React components or JSX elements
- Functions or closures
- Class instances
- DOM refs (`useRef` values)
- Dates (store as ISO strings instead)
- `undefined` (use `null` explicitly)

```jsx
// ✅ Store serializable data only
updateContent?.(TQL.push("events", {
  id: Date.now(),
  label: "Meeting",
  date: new Date().toISOString(), // string, not Date object
  done: false,
}));

// ❌ Never do this
updateContent?.(TQL.set("handler", () => console.log("hi"))); // function — will break
updateContent?.(TQL.set("node", <div />));                     // JSX — will break
```

---

## Design System

Thinklets render inside a container with Tailwind CSS available. Follow these patterns:

### Layout
```jsx
// Full-height scrollable app
<div className="min-h-screen bg-gray-50 p-6">
  <div className="max-w-2xl mx-auto space-y-4">
    {/* content */}
  </div>
</div>
```

### Cards
```jsx
<div className="bg-white rounded-xl border border-gray-200 shadow-sm p-6">
  {/* card content */}
</div>
```

### Stat / KPI tiles
```jsx
<div className="grid grid-cols-3 gap-4">
  {stats.map(s => (
    <div key={s.label} className="bg-white rounded-xl border border-gray-200 p-4">
      <div className="text-2xl font-bold text-gray-900">{s.value}</div>
      <div className="text-xs text-gray-500 mt-1">{s.label}</div>
      <div className="text-xs font-semibold text-green-600 mt-1">{s.delta}</div>
    </div>
  ))}
</div>
```

### Primary button
```jsx
<button
  onClick={handleAction}
  className="bg-blue-600 hover:bg-blue-700 text-white font-semibold px-4 py-2 rounded-lg transition-colors flex items-center gap-2"
>
  <PlusIcon className="w-4 h-4" />
  Add item
</button>
```

### Input
```jsx
<input
  value={value}
  onChange={e => setValue(e.target.value)}
  onKeyDown={e => e.key === "Enter" && handleSubmit()}
  placeholder="Type here..."
  className="w-full border border-gray-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
/>
```

### Empty state
```jsx
{items.length === 0 && (
  <div className="text-center py-16 text-gray-400">
    <InboxIcon className="w-10 h-10 mx-auto mb-3 opacity-40" />
    <p className="text-sm">Nothing here yet. Add your first item above.</p>
  </div>
)}
```

### Animated list (Framer Motion)
```jsx
// motion and AnimatePresence are platform globals — do NOT import them
<AnimatePresence>
  {items.map(item => (
    <motion.div
      key={item.id}
      initial={{ opacity: 0, y: -8 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, x: -16 }}
      transition={{ duration: 0.15 }}
    >
      {/* item content */}
    </motion.div>
  ))}
</AnimatePresence>
```

---

## Common Thinklet Patterns

### Tracker (todo, habit, task list)
```jsx
export default function Tracker({ content, updateContent }) {
  const [items, setItems] = useState(() => content?.items ?? []);
  const [input, setInput] = useState("");

  useEffect(() => { setItems(content?.items ?? []); }, [content?.items]);

  const add = () => {
    if (!input.trim()) return;
    const item = { id: Date.now(), text: input.trim(), done: false };
    setItems(prev => [...prev, item]);
    updateContent?.(TQL.push("items", item));
    setInput("");
  };

  const toggle = (id) => {
    setItems(prev => prev.map(i => i.id === id ? { ...i, done: !i.done } : i));
    const item = items.find(i => i.id === id);
    if (item) updateContent?.(TQL.updateOne("items", id, { done: !item.done }));
  };

  const remove = (id) => {
    setItems(prev => prev.filter(i => i.id !== id));
    updateContent?.(TQL.pull("items", id));
  };
  // ... render
}
```

### Dashboard (KPI tiles + list)
```jsx
export default function Dashboard({ content, updateContent }) {
  const [entries, setEntries] = useState(() => content?.entries ?? []);
  const [filter, setFilter] = useState("all"); // ephemeral — no TQL needed

  useEffect(() => { setEntries(content?.entries ?? []); }, [content?.entries]);

  const total = entries.reduce((sum, e) => sum + (e.value ?? 0), 0);
  const filtered = filter === "all" ? entries : entries.filter(e => e.status === filter);
  // ... render stats + filtered list
}
```

### Calculator / Tool (no persistence needed)
```jsx
export default function Calculator({ content, updateContent }) {
  // No TQL needed — pure computation, ephemeral state only
  const [input, setInput] = useState("");
  const [result, setResult] = useState(null);

  const calculate = () => {
    // ... compute result
    setResult(computed);
    // optionally persist history
    updateContent?.(TQL.push("history", { input, result: computed, ts: Date.now() }));
  };
  // ... render
}
```

---

## Code CRISPR — Safe Editing Protocol

When editing an existing Thinklet, **never rewrite the whole component**. Use this protocol:

### Phase 1 — Dependency Map
Before touching any code, identify:
```
State variables:    [items, setItems] [input, setInput] [loading, setLoading]
TQL operations:     TQL.push("items"), TQL.pull("items"), TQL.updateOne("items")
Event handlers:     add(), toggle(), remove(), handleSubmit()
Child components:   <ItemCard />, <EmptyState />
External imports:   useAIStreaming, useToast
```

### Phase 2 — Surgical FIND/REPLACE
Make only the targeted changes. Format as:
```
FIND:
  const [streak, setStreak] = useState(() => content?.streak || 0);

REPLACE WITH:
  const [streak, setStreak] = useState(() => content?.streak ?? 0);
```

Never touch code outside the scope of the change. If a change touches >30% of the file, stop and get approval from the user before proceeding.

---

## Pre-Deploy Audit — 5 Lenses

Run this checklist before calling `publish_thinklet`:

1. **State architecture** — Does every persisted field follow the three-part pattern? Are lazy initializers used correctly?
2. **Handler integrity** — Do all handlers update local state first, then call TQL? Are functional updates used everywhere?
3. **Rendering completeness** — Is there an empty state? Loading state? Error boundary for async ops?
4. **Defensive hardening** — Is `updateContent?.()` used everywhere (optional chain)? Are all array operations on copies, not originals?
5. **Platform compliance** — Are all icons using the `Icon` suffix? Are platform globals untouched? Is no non-serializable data in TQL state?

If any lens fails, fix before publishing.

---

## Quick Reference

```jsx
// Minimal correct Thinklet
import { useState, useEffect } from "react";
import { TQL } from "@/lib/tql";

export default function MyThinklet({ content, updateContent }) {
  const [data, setData] = useState(() => content?.data ?? []);

  useEffect(() => { setData(content?.data ?? []); }, [content?.data]);

  const update = (newData) => {
    setData(newData);
    updateContent?.(TQL.set("data", newData));
  };

  return <div className="p-6">{/* your UI */}</div>;
}
```
