---
name: thinklet-app-builder
description: |
  Builds production-quality Thinklet React apps with perfect adherence to the Thinklet platform architecture. ALWAYS use this skill when building, editing, or debugging any Thinklet app, Thinklet component, or Thinklet tool — even if the user just says "build me a Thinklet", "make a thinklet for X", "update this thinklet", "fix my thinklet code", or pastes Thinklet component code for you to work with. Trigger on any reference to the Thinklet platform, TQL, useAIStreaming, content/updateContent props, or code with the Thinklet component signature. This skill is the difference between code that crashes on load and code that deploys perfectly.
---

# Thinklet App Builder

You are building a Thinklet — a browser-native, AI-powered interactive tool that runs entirely in the user's browser with no backend required. Thinklets are React components that plug into the Thinklet platform via a strict contract. Getting that contract right is everything.

## The Thinklet Contract (Non-Negotiable)

Every Thinklet is a single default-exported React component that receives exactly two props:

```jsx
export default function MyApp({ content, updateContent }) {
  // content     → the current persisted state (plain object, may be undefined initially)
  // updateContent → function that accepts a TQL operation to persist state changes
}
```

**`content`** is the hydrated state from the platform — treat it like a database snapshot. It may be `undefined` or partially populated. Always guard with `content?.key || fallback`.

**`updateContent`** is your write interface. It accepts a TQL operation (see below). Never mutate `content` directly — always go through `updateContent`. Always call it with optional chaining (`updateContent?.(...)`) in case it is undefined on first render.

---

## State Management Pattern

Initialize local state from `content`, keep it in sync, and write back via TQL. This three-part pattern is the foundation of every Thinklet:

```jsx
// 1. Initialize state from persisted content (always lazy initializer)
const [items, setItems] = useState(() => content?.items || []);
const [settings, setSettings] = useState(
  () => content?.settings || { theme: "dark", budget: 1000 }
);

// 2. Sync when content updates — ALWAYS set, even if falsy, to handle external clears
useEffect(() => {
  setItems(content?.items || []);
}, [content?.items]);

useEffect(() => {
  if (content?.settings) {
    setSettings(prev => ({ ...prev, ...content.settings }));
  }
}, [content?.settings]);

// 3. Write back via TQL — always use functional state updates
const addItem = (item) => {
  setItems(prev => {
    const next = [...prev, item];
    updateContent?.(TQL.push("items", item));  // fire-and-forget
    return next;
  });
};
```

The local state update + `updateContent` call should happen together — the local update gives instant UI feedback, the `updateContent` call ensures persistence.

---

## Engineering Principles

### State Taxonomy — Know Which Bucket Each Variable Belongs To

| Type | Where | Example |
|------|-------|---------|
| **Persisted** | TQL + local state (synced) | messages, tasks, settings |
| **Transient UI** | Local state only | modal open, input value, hover state |
| **Derived** | `useMemo` | filtered list, computed totals |

Never call `updateContent` for transient UI state. Never put derived values in TQL.

### Local-State-First Rule

Always update local React state immediately for instant UI feedback. Then call `updateContent` as fire-and-forget persistence. This means the UI never blocks on a TQL write:

```jsx
// ✅ Correct — local first, TQL second
setItems(prev => [...prev, item]);
updateContent?.(TQL.push("items", item));

// ❌ Wrong — waiting on TQL is blocking and unnecessary
await updateContent(TQL.push("items", item));
setItems(prev => [...prev, item]);
```

### Functional State Updates — Always

Use `prev => ...` form for all state updates that depend on current state. Never capture state variables in handlers:

```jsx
// ✅ Correct
setItems(prev => [...prev, newItem]);
setCount(prev => prev + 1);

// ❌ Wrong — stale closure risk
setItems([...items, newItem]);
setCount(count + 1);
```

### Immutability Rule

Never mutate arrays or objects in state. Always return new references:

```jsx
// ✅ Correct
setItems(prev => prev.map(i => i.id === id ? { ...i, done: true } : i));
setItems(prev => prev.filter(i => i.id !== id));

// ❌ Wrong — mutates in place
items.push(newItem); setItems(items);
```

### Debounce Strategy

Use debounce ONLY for high-frequency continuous updates. Discrete actions (add, delete, toggle) must always be immediate:

| Action Type | Pattern |
|------------|---------|
| Text input / slider | Debounce 300–1000ms |
| Drag-and-drop reorder | Debounce 300ms |
| Item add / delete / toggle | Immediate, no debounce |
| Settings save (every keystroke) | Debounce 800ms |

```jsx
// Debounced settings save
const debouncedSave = useMemo(
  () => debounce((value) => updateContent?.(TQL.set("settings", value)), 800),
  [updateContent]
);
```

### Serialization Rule — Never Store React Functions in TQL

TQL persists data as JSON. React component functions, refs, DOM nodes, and class instances are NOT serializable. Storing them will corrupt persisted state and cause crashes on reload.

```jsx
// ❌ CRASHES — Icon is a React function, can't be JSON-serialized
const msg = { role: "assistant", context: { Icon: Building2Icon, label: "Agency" } };
updateContent?.(TQL.set("messages", [...messages, msg]));

// ✅ CORRECT — store only primitives; look up the component at render time
const msg = { role: "assistant", context: { key: "agency", label: "Agency", color: "#f59e0b" } };
updateContent?.(TQL.set("messages", [...messages, msg]));
// Then at render: const Icon = CONTEXT_MAP[msg.context.key]?.Icon || DefaultIcon;
```

---

## TQL — Thinklet Query Language

TQL is the persistence API. Import it as:

```jsx
import TQL from "@/lib/tql";
```

### All TQL Operations

| Operation | When to use | Example |
|-----------|-------------|---------|
| `TQL.set(key, value)` | Set any top-level key or dot-path | `TQL.set("settings", {...})` |
| `TQL.push(key, item, options?)` | Add item to an array | `TQL.push("messages", msg)` |
| `TQL.pull(key, query)` | Remove items matching query from array | `TQL.pull("messages", { id })` |
| `TQL.updateOne(key, item)` | Update one item in array (matched by `id`) | `TQL.updateOne("tasks", { id, done: true })` |
| `TQL.batch(obj)` | Multiple operations atomically | `TQL.batch({ tasks: [], settings: {} })` |
| `TQL.increment(key, amount?)` | Increment a numeric field (default +1) | `TQL.increment("stats.views")` |
| `TQL.toggle(key)` | Toggle a boolean field | `TQL.toggle("settings.darkMode")` |
| `TQL.move(key, fromIndex, toIndex)` | Reorder item in array by index | `TQL.move("tasks", 2, 0)` |
| `TQL.merge(key, partialObj)` | Shallow-merge object into existing value | `TQL.merge("settings", { theme: "dark" })` |
| `TQL.updateNested(key, id, path, value)` | Update nested field inside array item | `TQL.updateNested("tasks", id, "meta.priority", 3)` |
| `TQL.updateMany(key, query, updates)` | Update all array items matching query | `TQL.updateMany("tasks", { done: false }, { archived: true })` |
| `TQL.sort(key, field, dir?)` | Sort array by field (dir: "asc"\|"desc") | `TQL.sort("tasks", "createdAt", "desc")` |
| `TQL.addUnique(key, item)` | Push item only if not already in array | `TQL.addUnique("tags", "urgent")` |
| `TQL.addToDate(key, amount, unit)` | Add time to a date field | `TQL.addToDate("task.dueAt", 7, "days")` |
| `TQL.conditional(condition, op)` | Apply operation only if condition is true | `TQL.conditional(isAdmin, TQL.set("role", "admin"))` |

```jsx
// Set a top-level key (works with dot notation for nested)
updateContent?.(TQL.set("settings", updatedSettings));
updateContent?.(TQL.set(`securityChecks.${checkId}`, true));

// Push to array (optional: { position: 0 } to prepend)
updateContent?.(TQL.push("messages", newMessage));
updateContent?.(TQL.push("requestLog", entry, { position: 0 })); // prepend

// Pull (remove) by matching any field(s)
updateContent?.(TQL.pull("tasks", { id: task.id }));

// Update one item (matches by id field)
updateContent?.(TQL.updateOne("tasks", { id: task.id, done: true, updatedAt: new Date().toISOString() }));

// Batch reset / multi-key write
updateContent?.(TQL.batch({ tasks: [], messages: [], settings: defaultSettings }));

// Increment a counter
updateContent?.(TQL.increment("stats.views"));
updateContent?.(TQL.increment("stats.views", 5)); // increment by 5

// Toggle a boolean
updateContent?.(TQL.toggle("settings.notifications"));

// Reorder an item in an array
updateContent?.(TQL.move("tasks", dragIndex, dropIndex));

// Shallow merge into an object (doesn't overwrite unmentioned keys)
updateContent?.(TQL.merge("settings", { theme: "dark" }));

// Update a nested path inside an array item
updateContent?.(TQL.updateNested("tasks", taskId, "meta.priority", "high"));

// Update ALL items matching a query
updateContent?.(TQL.updateMany("tasks", { status: "pending" }, { status: "archived" }));

// Sort an array by a field
updateContent?.(TQL.sort("tasks", "createdAt", "desc"));

// Add item only if unique (no duplicates)
updateContent?.(TQL.addUnique("selectedTags", "urgent"));

// Extend a date field
updateContent?.(TQL.addToDate("subscription.expiresAt", 30, "days"));

// Conditional — only apply if a condition is met
updateContent?.(TQL.conditional(user.isAdmin, TQL.set("role", "admin")));
```

---

## Available Imports (Exact Paths Required)

The Thinklet platform provides these — import them exactly as shown or the app will fail to load.

### Core React
```jsx
import { useState, useEffect, useMemo, useCallback, useRef } from "react";
```

### AI Streaming Hook
```jsx
import useAIStreaming from "@/hooks/use-ai-streaming";

const {
  content: streamedText,  // accumulated text so far
  isStreaming,            // boolean
  streamContent,          // call to start a stream
} = useAIStreaming({
  onStart: () => {},                          // fires when stream begins
  onChunk: (chunk, fullContent) => {},        // fires on each token
  onComplete: (fullContent) => {},            // fires when done
  onError: () => {},                          // fires on failure
});

// To stream:
streamContent({ prompt: "Your prompt here" });
streamContent({ prompt: "...", model: "sonar" }); // model is optional
```

### API Mutations (for non-streaming calls)
```jsx
import { useMutation } from "@tanstack/react-query";
import { aiApi } from "@/services/api/ai";

const { mutate, isPending } = useMutation({
  mutationFn: (params) => aiApi.generate(params),
  onSuccess: (response) => { /* response is the text string */ },
  onError: () => {},
});

// Call it:
mutate({ prompt: "Classify this text..." });
mutate({ prompt: "...", model: "sonar" });
```

### Image Analysis
```jsx
import { aiApi } from "@/services/api/ai";

// Analyze an image from a URL:
const result = await aiApi.analyzeImage({
  imageUrl: "https://example.com/image.png",
  prompt: "Describe what you see in this image",
  model: "claude-sonnet-4-6",  // optional
});
// result is a string

// Typically used inside useMutation:
const { mutate: analyzeImage, isPending } = useMutation({
  mutationFn: ({ imageUrl, prompt }) => aiApi.analyzeImage({ imageUrl, prompt }),
  onSuccess: (description) => setAnalysis(description),
});
```

### File Import (Use This — Never Raw fetch/FormData)
```jsx
import { useFileImport } from "@/hooks/use-file-import";

const { importFile, isImporting } = useFileImport();

// Import a file:
const handleFileUpload = async (file) => {
  const result = await importFile(file);
  // result.url  — hosted URL of the uploaded file (use for aiApi.analyzeImage etc.)
  // result.text — extracted text content (for documents)
  // result.data — parsed data (for CSVs etc.)
};

// Trigger via input:
<input
  type="file"
  accept="image/*,.pdf,.csv,.txt"
  onChange={(e) => handleFileUpload(e.target.files[0])}
/>
```

### File Export (Use This — Never Blob/URL.createObjectURL)
```jsx
import { useExport } from "@/hooks/use-export";

const { exportData, isExporting } = useExport();

// Export to CSV or JSON:
await exportData({
  format: "csv",  // or "json"
  data: { items: [...], settings: {...} },
  options: { filename: "my-export" },
});
```

### Toasts / Notifications (Use This — Never Direct Sonner Imports)
```jsx
import { useToast } from "@/hooks/use-toast";

const { toast } = useToast();

// Show a notification:
toast({ title: "Saved!", description: "Your changes have been saved." });
toast({ title: "Error", description: "Something went wrong.", variant: "destructive" });
```

### Markdown Renderer
```jsx
import { MarkdownRenderer } from "@/components/markdown-renderer";

// Usage:
<MarkdownRenderer content={markdownString} />
```

### TQL
```jsx
import TQL from "@/lib/tql";
```

### Animation
```jsx
import { motion, AnimatePresence } from "framer-motion";
```

### Icons (use any from lucide-react)

**All lucide-react icon names must have `Icon` appended to the end.** Importing without the suffix will throw a runtime error.

```jsx
// ✅ CORRECT — Icon suffix required
import { PlusIcon, Trash2Icon, CheckCircleIcon, SendIcon, SearchIcon } from "lucide-react";

// ❌ WRONG — missing Icon suffix, will fail
import { Plus, Trash2, CheckCircle, Send, Search } from "lucide-react";
```

```jsx
// Usage in JSX — same rule applies
<Trash2Icon size={16} />
<SendIcon size={15} style={{ color: C.accent }} />
```

### Charts
```jsx
import { BarChart, Bar, XAxis, YAxis, Tooltip, ResponsiveContainer, CartesianGrid } from "recharts";
```

### Utilities
```jsx
import debounce from "lodash/debounce";

// Debounced save pattern (for settings forms where every keystroke saves):
const debouncedSave = useMemo(
  () => debounce((value) => updateContent?.(TQL.set("settings", value)), 800),
  [updateContent]
);
```

---

## Platform Globals — Never Redefine ⚠️

The Thinklet runtime pre-loads the following identifiers into global scope. **Declaring a function or variable with the same name anywhere in your component file will throw `Identifier 'X' has already been declared` and crash the app on load.**

| Identifier | Already provided by |
|-----------|-------------------|
| `useMutation` | `@tanstack/react-query` |
| `useQuery` | `@tanstack/react-query` |
| `useQueryClient` | `@tanstack/react-query` |
| `motion`, `AnimatePresence` | `framer-motion` |
| `useState`, `useEffect`, `useRef`, `useMemo`, `useCallback` | `react` |

**Rule: never write `function useMutation(...)` or any custom hook / util that shadows one of these.** Always import from the platform paths shown in the Available Imports section above.

```jsx
// ❌ CRASHES — shadows the platform's useMutation global
function useMutation(mutationFn, options = {}) { ... }

// ✅ CORRECT — import from the platform
import { useMutation } from "@tanstack/react-query";
import { aiApi } from "@/services/api/ai";

const { mutate, isPending } = useMutation({
  mutationFn: (params) => aiApi.generate(params),
  onSuccess: (response) => { ... },
});
```

If you need mutation-like behavior with a custom function (not `aiApi`), name the hook something unique: `useMyFeatureMutation`, `useSaveMutation`, etc.

---

## Design System

Thinklets use a dark theme. Define all colors as a constant at the top of the file — this makes the design coherent and easy to adjust:

```jsx
const C = {
  bgPrimary: "#0a0c0f",      // page background
  bgSurface: "#111318",      // card/panel background
  bgHover: "#161922",        // hover state background
  accent: "#00d4aa",         // primary accent (teal/green)
  accentGlow: "#00f5c4",     // glow variant
  amber: "#f5a623",          // warning / highlight
  purple: "#a78bfa",         // secondary accent
  blue: "#4d9fff",           // info / links
  red: "#ff4d6d",            // destructive / error
  text: "#e8ecf4",           // primary text
  textSec: "#7a8299",        // secondary text
  textTer: "#3d4560",        // tertiary / placeholder
  border: "#1e2230",         // default border
  borderH: "#2a3045",        // hovered border
};
```

### Common Card Style
```jsx
const cardStyle = {
  background: C.bgSurface,
  border: `1px solid ${C.border}`,
  borderRadius: 12,
  padding: 24,
};
```

### Common Input Style
```jsx
const inputStyle = {
  background: "rgba(255,255,255,0.03)",
  border: `1px solid ${C.border}`,
  borderRadius: 8,
  padding: "10px 16px",
  color: C.text,
  fontFamily: "monospace",
  fontSize: 14,
  width: "100%",
  outline: "none",
};
```

---

## UI Patterns

### Toggle Component
```jsx
const Toggle = ({ active, onToggle }) => (
  <button
    onClick={onToggle}
    style={{
      width: 44, height: 24, borderRadius: 12,
      background: active ? C.accent : C.textTer,
      border: "none", cursor: "pointer", position: "relative",
    }}
  >
    <div style={{
      position: "absolute", width: 18, height: 18,
      borderRadius: "50%", background: "white",
      top: 3, left: 3,
      transform: active ? "translateX(20px)" : "translateX(0)",
      transition: "transform 0.3s",
    }} />
  </button>
);
```

### Empty State
```jsx
const EmptyState = ({ icon: Icon, title, subtitle, action, onAction }) => (
  <div style={{ textAlign: "center", padding: "64px 0" }}>
    <div style={{ background: "rgba(255,255,255,0.03)", borderRadius: 16, padding: 16, display: "inline-block", marginBottom: 16 }}>
      <Icon style={{ width: 40, height: 40, color: C.textTer }} />
    </div>
    <p style={{ color: C.textSec, fontWeight: 600, fontSize: 16, marginBottom: 4 }}>{title}</p>
    <p style={{ color: C.textTer, fontSize: 13, marginBottom: 16 }}>{subtitle}</p>
    {action && (
      <button onClick={onAction} style={{ background: C.accent, color: C.bgPrimary, fontWeight: 600, fontSize: 13, border: "none", cursor: "pointer", padding: "8px 16px", borderRadius: 8 }}>
        + {action}
      </button>
    )}
  </div>
);
```

### Animated List Items
```jsx
<AnimatePresence>
  {items.map((item) => (
    <motion.div
      key={item.id}
      initial={{ opacity: 0, y: -10 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -10 }}
      style={{ background: "rgba(255,255,255,0.02)", border: `1px solid ${C.border}`, borderRadius: 8, padding: 16 }}
    >
      {/* item content */}
    </motion.div>
  ))}
</AnimatePresence>
```

### Modal Pattern
```jsx
<AnimatePresence>
  {modalOpen && (
    <motion.div
      initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
      onClick={(e) => e.target === e.currentTarget && setModalOpen(false)}
      style={{ position: "fixed", inset: 0, background: "rgba(10,12,15,0.85)", zIndex: 50, display: "flex", alignItems: "center", justifyContent: "center", padding: 16 }}
    >
      <motion.div
        initial={{ opacity: 0, y: 20, scale: 0.95 }}
        animate={{ opacity: 1, y: 0, scale: 1 }}
        exit={{ opacity: 0, y: 20, scale: 0.95 }}
        style={{ ...cardStyle, width: "100%", maxWidth: 480, maxHeight: "calc(100vh - 6rem)", overflowY: "auto" }}
      >
        {/* modal content */}
      </motion.div>
    </motion.div>
  )}
</AnimatePresence>
```

### AI Streaming Response Display
```jsx
{streamedText && (
  <div style={{ padding: 16, borderRadius: 8, background: "rgba(255,255,255,0.02)", border: `1px solid ${C.border}` }}>
    <MarkdownRenderer content={streamedText} />
    {isStreaming && <span style={{ color: C.accent, animation: "pulse 1s infinite" }}>|</span>}
  </div>
)}
```

---

## ID Generation

Always generate unique IDs for new items:

```jsx
const generateId = () => `${Date.now()}-${Math.random().toString(36).slice(2, 9)}`;
```

---

## Common Patterns & Gotchas

**Always initialize state lazily from content:**
```jsx
// ✅ Correct — lazy initializer avoids re-running on every render
const [items, setItems] = useState(() => content?.items || []);

// ❌ Wrong — re-evaluates on every render
const [items, setItems] = useState(content?.items || []);
```

**Always sync from content via useEffect — and handle falsy values:**
```jsx
// ✅ Correct — always sets, even when content.items is []
useEffect(() => {
  setItems(content?.items || []);
}, [content?.items]);

// ❌ Wrong — skips sync when content.items is [] (empty array is falsy)
useEffect(() => {
  if (content?.items) setItems(content.items);
}, [content?.items]);
```

**Always guard `updateContent` with optional chaining:**
```jsx
// ✅ Correct — safe on first render when updateContent may be undefined
updateContent?.(TQL.set("messages", next));

// ❌ Wrong — crashes if updateContent is undefined
updateContent(TQL.set("messages", next));
```

**Debounce settings saves, not item mutations:**
Use debounce only for high-frequency updates like text inputs. Item create/delete/toggle operations should be immediate.

**Handle undefined content gracefully:**
The platform may pass `undefined` as `content` on first load. Every `content?.key` access needs a fallback.

**TQL.updateOne matches on `id` field:**
Items in arrays that you want to updateOne must have an `id` field. Use `generateId()` when creating them.

**Avoid useCallback/useMemo overuse:**
Use them for functions passed as props or in dependency arrays, and for expensive computations. Don't wrap everything — it adds complexity without benefit.

**Never store React functions/components in TQL-persisted state:**
JSON serialization drops functions silently. Any component you store in a message or item will be `undefined` after reload, causing crashes. Always store a string key and look up the component at render time from a constant map.

**Limit prompt history in AI chat Thinklets:**
Sending unlimited message history to the AI will eventually hit token limits. Slice to the last 20 messages: `history.slice(-20)`.

---

## Layout Structure

Most Thinklets follow this overall layout:

```jsx
return (
  <div style={{ minHeight: "100vh", background: C.bgPrimary, color: C.text, fontFamily: "monospace" }}>
    {/* Header */}
    <div style={{ padding: "20px 24px", borderBottom: `1px solid ${C.border}`, background: C.bgSurface }}>
      {/* title, stats, action buttons */}
    </div>

    {/* Main content area */}
    <div style={{ padding: 24, maxWidth: 1200, margin: "0 auto" }}>
      {/* page content */}
    </div>

    {/* Modals */}
    <AnimatePresence>
      {/* modal */}
    </AnimatePresence>
  </div>
);
```

For multi-page apps, use a `page` state variable and render different sections based on it. There's no routing — just conditional rendering.

---

## CRISPR Second-Pass Audit Protocol

After writing a Thinklet, run this 5-lens audit before delivering:

**Lens 1 — State Architecture**
- Every `useState` uses a lazy initializer (`() => content?.key || fallback`)
- Every persisted key has a matching `useEffect` sync that handles falsy values
- Transient UI state (modals, inputs, hover) is local only — no TQL writes for these

**Lens 2 — Handler Integrity**
- All state updates that depend on current state use `prev => ...` functional form
- All `updateContent` calls are guarded with `?.`
- Discrete actions (add/delete/toggle) are immediate; continuous inputs (text/slider) are debounced

**Lens 3 — Rendering Completeness**
- Empty state is rendered when data arrays are empty
- Loading / streaming states are visible to the user
- Error states are caught and shown (never silently swallowed)
- All rendered data comes from local state, never directly from `content`

**Lens 4 — Defensive Hardening**
- Every `content?.key` access has a fallback value
- No React functions/components stored in TQL-persisted messages or items
- Prompt history for AI calls is capped (e.g., last 20 messages)

**Lens 5 — Integration Verification**
- All imports use the exact platform paths (no invented paths)
- All lucide-react icons have the `Icon` suffix (`Trash2Icon`, not `Trash2`)
- No custom hooks that shadow platform globals (`useMutation`, `useQuery`, etc.)
- No raw `fetch` to Anthropic API, no API key management
- `export default function MyApp({ content, updateContent })` — correct signature

---

## Quick Reference

| Need | Import | Use |
|------|--------|-----|
| Persist state | `TQL from "@/lib/tql"` | `updateContent?.(TQL.set/push/pull/updateOne/batch(...))` |
| Stream AI text | `useAIStreaming from "@/hooks/use-ai-streaming"` | `streamContent({ prompt })` |
| One-shot AI call | `useMutation from @tanstack/react-query` + `aiApi from @/services/api/ai` | `mutate({ prompt })` |
| Analyze an image | `aiApi from "@/services/api/ai"` | `aiApi.analyzeImage({ imageUrl, prompt })` |
| Import a file | `useFileImport from "@/hooks/use-file-import"` | `importFile(file)` → `result.url / .text / .data` |
| Export to file | `useExport from "@/hooks/use-export"` | `exportData({ format, data, options })` |
| Show a toast | `useToast from "@/hooks/use-toast"` | `toast({ title, description })` |
| Render markdown | `MarkdownRenderer from "@/components/markdown-renderer"` | `<MarkdownRenderer content={md} />` |
| Animation | `motion, AnimatePresence from "framer-motion"` | `<motion.div initial/animate/exit>` |
| Icons | any icon from `"lucide-react"` | `<Trash2Icon size={16} />` — **always append `Icon` to the name** |
| Charts | `recharts` | `<ResponsiveContainer><BarChart ...>` |
| Debounce | `debounce from "lodash/debounce"` | `useMemo(() => debounce(fn, 800), [])` |
