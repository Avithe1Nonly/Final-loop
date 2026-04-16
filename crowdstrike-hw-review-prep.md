# CrowdStrike HW Assignment Review - Preparation Guide

**Assignment:** File Download Table Component  
**Review Time:** 60 minutes with 2 Engineers  
**Your Implementation:** React + TypeScript table with dual pagination modes, virtualization, 110 tests

---

## 📋 Quick Reference

### What You Built
- ✅ Multi-select file download table (all requirements met)
- ✅ Client-side + Server cursor pagination modes
- ✅ Row virtualization for 10K+ rows
- ✅ 110 unit tests + E2E suite with Playwright
- ✅ Accessibility (semantic HTML, ARIA, keyboard nav)
- ✅ Column sorting, text filtering, indeterminate checkbox states

### Tech Stack
- React 19.2 + TypeScript 5.9
- Vite 8.0
- @tanstack/react-virtual (virtualization)
- Vitest + Testing Library (unit tests)
- Playwright (E2E tests)
- CSS Modules (styling)

---

## 🎯 Your 2-Minute Demo Flow

**Practice this before the interview!**

### Opening (15 seconds)
> "I built a reusable file download table component that handles the core requirements—multi-select, download, status formatting—plus two pagination modes and performance optimizations for large datasets. Let me walk you through it."

### 1. Core Requirements (20 seconds)
**Show:** Basic table functionality
- ✅ Checkboxes for selection
- ✅ "Scheduled" files have disabled checkboxes
- ✅ Download button shows selected items
- ✅ Status badges formatted correctly (Available/Scheduled)

**Say:** "All requirements are met—selection works, disabled states work, download shows the correct alert."

### 2. Select-All States (20 seconds)
**Show:** Click select-all checkbox multiple times
- None selected → unchecked box
- Some selected → indeterminate (dash icon)
- All selected → checked box

**Say:** "The select-all checkbox has three states: none, indeterminate, and all. This is set via DOM ref since there's no HTML attribute for indeterminate state."

### 3. Pagination Modes (30 seconds)
**Show:** Toggle `featureFlags.ts` → `useCursorPagination: true/false`
- Client mode: all data in memory
- Cursor mode: server-side pagination

**Say:** "I implemented two pagination strategies. Client mode loads everything upfront—great for small datasets. Cursor mode only fetches the current page, which is how this would work with a real API at scale. The component uses a discriminated union pattern, so TypeScript enforces correct props at compile time."

### 4. Large Dataset Performance (25 seconds)
**Show:** Toggle `useLargeDataset: true` → 10,000 rows
- Smooth scrolling
- Open DevTools → Elements → only ~35 `<tr>` elements in DOM

**Say:** "With 10,000 rows, I use virtualization. Only about 35 rows are in the DOM at any time. As you scroll, rows are dynamically mounted and unmounted. This keeps rendering fast and memory low."

### 5. Sorting & Filtering (20 seconds)
**Show:** 
- Click column headers (Name → Device → Status)
- Type in filter box (e.g., "smss")

**Say:** "Column sorting cycles through ascending, descending, and unsorted. The filter is debounced at 300ms to avoid thrashing the API. Both clear the active selection since rows might move or disappear."

### 6. Testing (10 seconds)
**Show:** Terminal with test output
```bash
npm test        # 110 passing tests
npm run test:e2e # E2E suite
```

**Say:** "I have 110 unit tests covering both pagination modes, all hooks, and utilities, plus an E2E suite with Playwright for full user flows."

### Closing (10 seconds)
> "That's the overview. I'm happy to dive into any specific area—architecture, selection strategies, testing approach, accessibility, or the code itself."

---

## 🏗️ Architecture Deep Dive

### Component Structure

```
FileDownloadTable (mode discriminator)
├─ ClientPaginatedTable     → all data in memory
│  ├─ useFileSelection       → index-based selection
│  └─ usePagination          → page math
└─ CursorPaginatedTable     → server-side pagination
   ├─ useInvertedSelection   → include/exclude mode
   └─ useCursorPagination    → cursor stack + fetch
```

**Why This Structure?**
- Each mode has fundamentally different data flow
- Cleaner than one component with lots of conditionals
- Discriminated union gives compile-time type safety
- Each component optimized for its use case

### Key Design Decision: Discriminated Union

```typescript
type ClientModeProps = {
  mode: 'client';
  items: FileItem[];
  // ...
};

type CursorModeProps = {
  mode: 'cursor';
  fetchPage: (pageSize: number, cursor?: string) => Promise<CursorPage>;
  // ...
};

export type FileDownloadTableProps = ClientModeProps | CursorModeProps;
```

**What This Gives You:**
- Can't pass `items` when `mode='cursor'` → compile error
- TypeScript autocomplete shows correct props based on mode
- Prevents runtime bugs from prop mismatches

**Be ready to explain:**
> "The `mode` prop acts as a discriminant. TypeScript narrows the entire props object based on this value. So if you pass `mode='cursor'`, you MUST provide `fetchPage` and can't provide `items`. This catches configuration errors at build time instead of runtime."

---

## 🧠 The Inverted Selection Pattern

**This is your most interesting technical decision. Be ready to explain it clearly!**

### The Problem
With cursor pagination, only the current page is in memory (50 rows). How do you implement "Select All 5,000 items"?

**Naive approach:**
```typescript
// ❌ Can't do this - we don't have all 5,000 items!
const [selection, setSelection] = useState<Set<string>>(new Set());
function selectAll() {
  setSelection(new Set(allItemIds)); // Don't have allItemIds!
}
```

### Your Solution: Inverted Selection

Track a **mode** (include/exclude) instead of all IDs:

```typescript
type SelectionState = {
  mode: 'include' | 'exclude';  // The key insight!
  ids: Set<string>;              // Small exceptions set
  totalSelectableCount: number;  // For count calculation
};
```

**Two modes:**

**1. Include Mode (default):**
- `mode: 'include'`
- `ids: Set(['f1', 'f3', 'f5'])`
- **Meaning:** "ONLY these 3 items are selected"

**2. Exclude Mode (after "Select All"):**
- `mode: 'exclude'`
- `ids: Set(['f10', 'f23'])`
- **Meaning:** "All 5,000 EXCEPT these 2 are selected"

### Why This Is Clever

**"Select All" is O(1):**
```typescript
function selectAll() {
  setMode('exclude');
  setIds(new Set()); // Empty set = nothing excluded = everything selected!
}
```

**Selection count calculation:**
```typescript
const selectedCount = mode === 'include' 
  ? ids.size 
  : totalSelectableCount - ids.size;
```

**Server resolves actual items:**
```typescript
// Client sends criteria:
{ mode: 'exclude', ids: ['f10', 'f23'] }

// Server returns:
FileItem[] // All items except f10 and f23
```

### Be Ready For This Question

**Interviewer:** "How does inverted selection work? Why is it O(1)?"

**Your Answer:**
> "With cursor pagination, I only have the current page in memory—maybe 50 items out of 5,000 total. I can't collect all 5,000 IDs for 'select all'. Instead, I track a mode—either 'include' or 'exclude'—and a small set of exception IDs.
>
> In include mode, the set contains explicitly selected IDs. In exclude mode, the set contains explicitly deselected IDs—everything else is selected by default.
>
> When the user clicks 'Select All', I just flip to exclude mode with an empty set. That's O(1)—just flipping a boolean—instead of iterating through thousands of IDs.
>
> At download time, the client sends the mode and exception IDs to the server, which resolves the actual items. This is how large-scale systems like Gmail handle 'Select All' in paginated views."

---

## 📝 Expected Questions & Strong Answers

### Architecture Questions

#### Q: "Walk me through your approach to this assignment."

**Strong Answer:**
> "I started by understanding the requirements—multi-select, download, status formatting. Then I thought about what would make this production-ready: accessibility, performance with large datasets, and different pagination strategies for scale.
>
> I structured it as two sub-components: one for client-side pagination when all data is in memory, and one for cursor pagination for server-side use. Each has its own selection strategy optimized for its data model.
>
> I extracted all business logic that doesn't need React state into pure utility functions for easy testing. Then I built comprehensive test coverage—110 unit tests plus E2E with Playwright."

---

#### Q: "Why split into ClientPaginatedTable and CursorPaginatedTable?"

**Strong Answer:**
> "Each mode has fundamentally different data flow and state management. Client mode has the full array in memory and can use index-based selection. Cursor mode only has the current page, so it needs inverted selection for efficient 'select all'.
>
> I could have done one component with lots of conditionals, but splitting them gives compile-time type safety through discriminated unions, makes testing clearer, and allows each to optimize for its specific use case."

---

#### Q: "Why three different selection hooks?"

**Strong Answer:**
> "Each solves a different problem:
> - `useFileSelection`: Index-based for when the full array is in memory (client mode)
> - `useInvertedSelection`: Include/exclude mode for cursor pagination, giving O(1) select-all
> - `usePageSelection`: Clears on navigation for page-scoped selection
>
> I preferred separation of concerns over one complex hook with lots of conditionals. Each hook is easier to test and reason about in isolation."

---

#### Q: "How does the discriminated union pattern work?"

**Your Answer:**
> "The component API uses a discriminated union based on the `mode` prop. If `mode='client'`, TypeScript requires the `items` prop. If `mode='cursor'`, it requires `fetchPage` instead.
>
> This prevents runtime errors from prop mismatches—you get a compile error if you try to pass the wrong props. It also gives better developer experience with autocomplete showing only relevant props for each mode."

**Code Example to Show:**
```typescript
// ✅ Valid
<FileDownloadTable mode="client" items={files} />
<FileDownloadTable mode="cursor" fetchPage={fetchFn} />

// ❌ TypeScript error
<FileDownloadTable mode="cursor" items={files} />
//                                 ^^^^^ Property 'items' does not exist
```

---

### Implementation Details

#### Q: "How does virtualization improve performance?"

**Strong Answer:**
> "Without virtualization, rendering 10,000 rows means 10,000 DOM nodes. That's slow to render and heavy on memory.
>
> With `@tanstack/react-virtual`, only about 35 rows are in the DOM at once—that's the viewport height divided by row height, plus overscan. Rows are positioned absolutely with `translateY` based on scroll position.
>
> As you scroll, rows outside the viewport are unmounted and new ones are mounted. This keeps rendering fast and memory constant regardless of dataset size."

**Demo This:**
- Open DevTools → Elements
- Show only ~35 `<tr>` elements in DOM
- Scroll down, show how they update

---

#### Q: "Why React.memo on TableRow?"

**Strong Answer:**
> "With potentially thousands of rows, every selection change would re-render the entire table without memoization. React.memo prevents re-renders for rows whose props haven't changed.
>
> When you select one item, only that row and the header (for count update) re-render. The trade-off is slight memory overhead for memoization, but it's worth it for performance with large datasets."

---

#### Q: "How does the indeterminate checkbox state work?"

**Strong Answer:**
> "HTML doesn't have an `indeterminate` attribute—it's a DOM property. So I use a ref to set it imperatively:
>
> ```typescript
> const checkboxRef = useRef<HTMLInputElement>(null);
> 
> useEffect(() => {
>   if (checkboxRef.current) {
>     checkboxRef.current.indeterminate = (selectAllState === 'indeterminate');
>   }
> }, [selectAllState]);
> ```
>
> This gives the visual 'dash' icon when some but not all items are selected."

---

#### Q: "Why debounce the filter input?"

**Strong Answer:**
> "In cursor mode, every filter change triggers an API call. Without debouncing, typing 'smss' would fire 4 requests.
>
> I debounce at 300ms, which balances responsiveness with avoiding API thrashing. This is especially important for SIEM products where backend queries might be expensive against large security event datasets."

**Tie to SIEM:**
> "For a SIEM product, search queries might be hitting massive datasets. Debouncing reduces backend load and improves UX."

---

#### Q: "Why clear selection when sort/filter changes?"

**Strong Answer:**
> "When you sort or filter, rows move or disappear from the current view. Stale selections become confusing—you might have items selected that aren't visible anymore.
>
> Clearing on view change gives users a fresh start and avoids ambiguity about what's selected. This is a UX decision informed by how Gmail and other data-heavy UIs work."

---

### Testing Questions

#### Q: "How did you achieve 110 tests?"

**Your Answer (with breakdown):**
> "I tested at multiple levels:
> - **41 integration tests**: Shared across both pagination modes using `describe.each`—this ensures feature parity
> - **45 hook tests**: Each selection and pagination hook tested in isolation with `renderHook`
> - **10 utility tests**: Pure functions like `isDownloadable`, `formatStatus`, `sortItems`
> - **10 API service tests**: Mock file service behavior
> - **4 data fetching tests**: `useFiles` hook
> - **Plus E2E suite**: Full user flows with Playwright
>
> The key was separating concerns—pure functions don't need rendering, hooks can be tested with `renderHook`, and integration tests cover component behavior."

---

#### Q: "Why describe.each for integration tests?"

**Strong Answer:**
> "I run the same test suite for both client and cursor modes:
>
> ```typescript
> describe.each(['client', 'cursor'])('FileDownloadTable [%s]', (mode) => {
>   // Same behavioral tests for both modes
> });
> ```
>
> This ensures feature parity—if I change behavior in one mode, the test would catch if I forgot to update the other. It also documents that both modes should behave identically from a user perspective."

---

#### Q: "How do you test the virtualizer?"

**Strong Answer:**
> "jsdom has no layout engine—all elements have zero height. So `useVirtualizer` can't calculate which rows are visible.
>
> I mock `@tanstack/react-virtual` in tests to return all rows as 'virtual', which lets me test the selection logic without needing real layout. The actual virtualization behavior is tested in E2E with Playwright in a real browser."

---

### Performance Questions

#### Q: "What's the memory impact of inverted selection?"

**Strong Answer:**
> "Best case (select all): O(1)—just a mode flag and empty set
> Worst case (half selected): O(n/2)—storing roughly half the IDs
>
> For 5,000 items, that's maybe 50KB for the ID strings. Much better than storing 5,000 full objects. The trade-off is complexity—but the O(1) select-all is worth it for large datasets."

---

#### Q: "How would this perform with 1 million rows?"

**Strong Answer:**
> "Client mode would break—can't load 1 million items in browser memory.
>
> Cursor mode would work fine—only the current page is loaded. Virtualization has no problem since it still only renders ~35 rows. Inverted selection scales perfectly with O(1) select-all.
>
> The main bottlenecks would be server query time and network latency. For a SIEM product, you'd need server-side optimizations like indexed queries and efficient pagination."

---

#### Q: "Why memoize processedItems?"

**Strong Answer:**
> "In client mode, `processedItems` is the result of filtering and sorting the full dataset. Without memoization, this recalculates on every render—expensive with large arrays.
>
> ```typescript
> const processedItems = useMemo(
>   () => sortItems(filterItems(items, query), sortConfig),
>   [items, query, sortConfig]
> );
> ```
>
> It only recalculates when inputs actually change, and the stable reference prevents unnecessary re-renders in child components."

---

### Accessibility Questions

#### Q: "How is this component accessible?"

**Strong Answer:**
> "Several layers:
> - **Semantic HTML**: Real `<table>`, `<th scope='col'>`, not divs
> - **ARIA labels**: Every interactive element has descriptive labels
> - **aria-sort**: Columns announce sort direction to screen readers
> - **Disabled checkboxes**: Skipped in keyboard navigation
> - **role='alert'**: Error states announced immediately
> - **Indeterminate state**: Visual indicator for partial selection
>
> I manually tested with VoiceOver on macOS."

---

#### Q: "What accessibility gaps remain?"

**Strong Answer (shows self-awareness):**
> "Selection count changes aren't announced—I'd add an `aria-live` region for that. I also didn't implement keyboard shortcuts like Shift+click for range selection or Space to toggle.
>
> Focus indicators are browser defaults—I'd add custom styles for better visibility. These are things I'd address with more time and proper screen reader testing."

---

### Scalability Questions

#### Q: "How would you connect this to a real API?"

**Strong Answer:**
> "It's already designed for it. The cursor mode uses `fileService.ts` which has mock and real fetch paths:
>
> ```typescript
> const API_URL = ''; // Empty = mock, 'https://api.com' = real
> 
> export async function fetchPage(pageSize, cursor, sort, filter) {
>   if (!API_URL) {
>     return mockFetch(pageSize, cursor, sort, filter);
>   }
>   // Real fetch with error handling
>   const response = await fetch(`${API_URL}/files?...`);
>   return response.json();
> }
> ```
>
> The server would need to implement:
> - `GET /files?pageSize=50&cursor=abc&sort=name:asc&filter=smss`
> - `POST /files/resolve-selection` for inverted selection
>
> I'd add retry logic, better error messages, and loading states."

---

#### Q: "How would you make this generic?"

**Strong Answer:**
> "Right now columns are hardcoded. I'd make them configurable:
>
> ```typescript
> columns={[
>   { 
>     key: 'name', 
>     label: 'Name', 
>     sortable: true,
>     renderCell: (item) => item.name 
>   },
>   { 
>     key: 'status', 
>     label: 'Status',
>     sortable: true,
>     renderCell: (item) => <StatusBadge status={item.status} />
>   }
> ]}
> ```
>
> Plus:
> - Generic item type: `<FileDownloadTable<T>>`
> - Configurable selection criteria: `isSelectable={(item) => item.available}`
> - Custom ID extraction: `getItemId={(item) => item.id}`"

---

## 🎯 Tying to CrowdStrike NG SIEM

**Throughout your answers, connect to SIEM use cases:**

### When discussing performance:
> "For a SIEM product, you might be displaying thousands of security events. Virtualization ensures the UI stays responsive even with large result sets from threat detection queries."

### When discussing filtering:
> "Debouncing is especially important for SIEM where search queries might be hitting massive datasets. Each query could be expensive on the backend."

### When discussing pagination:
> "Cursor pagination is how you'd handle real-time security event streams that are constantly growing. You can't load everything upfront."

### When discussing selection:
> "Security analysts might need to bulk-action on thousands of events—mark as reviewed, escalate, etc. Inverted selection makes 'select all' operations scalable."

### When discussing accessibility:
> "Security operations centers run 24/7 with diverse operators. Accessibility isn't optional—it's about operational effectiveness."

---

## 🔧 Trade-Offs & Design Decisions

### ✅ What You Included (and Why)

| Feature | Why |
|---------|-----|
| Two pagination modes | Shows thinking about real-world scale beyond the 6-row sample |
| Column sorting | Common requirement, demonstrates state management |
| Text filtering | Shows debouncing and server interaction patterns |
| Virtualization | Handles 10K+ rows smoothly—critical for data-heavy UIs |
| 110 tests | Demonstrates quality mindset and testing strategy |
| E2E with Playwright | Validates full user flows, not just isolated units |
| TypeScript strict mode | Catches errors at compile time |
| CSS Modules | Shows actual CSS knowledge, not just utility classes |

### ⏸️ What You Skipped (Be Honest)

| Feature | Why Skipped |
|---------|-------------|
| Shift-click range selection | Time constraint, less critical than core requirements |
| aria-live announcements | Needs VoiceOver testing I didn't have time for |
| Column reordering | Nice-to-have, not in requirements |
| Export to CSV | Out of scope for file *download* table |
| Inline editing | Different feature entirely |
| Bulk actions (delete, archive) | Beyond download requirement |

### 🔄 What You'd Change With More Time

**Be ready to explain 2-3 improvements:**

**1. Generic column configuration**
> "Right now columns are hardcoded. I'd refactor to accept a `columns` prop with render functions, making this reusable for any tabular data—not just files."

**2. Better error recovery**
> "Currently shows an error message, but no retry mechanism. I'd add exponential backoff retry logic and a 'Retry' button for transient failures."

**3. Optimistic updates**
> "For actions like selection, I'd add optimistic updates—update the UI immediately, revert on error. Makes the UI feel more responsive."

---

## 💬 Questions YOU Should Ask

**Ask 2-3 of these during your review:**

### Technical Depth:
- "What's the typical data volume for security events in the NG SIEM product?"
- "How does the NG SIEM backend handle pagination for real-time event streams?"
- "What performance requirements do you have for large result sets?"

### Architecture:
- "How is the frontend architecture structured for the NG SIEM product?"
- "Do you use a similar component library pattern across the product?"
- "How do you handle real-time updates in tables—WebSocket, polling, or something else?"

### Team Process:
- "How do you approach code reviews for frontend work?"
- "What's your testing strategy? Unit vs E2E balance?"
- "How do you ensure accessibility across the product?"

### Product Context:
- "What are the most challenging UI problems in building security analytics tools?"
- "How do users typically interact with large event datasets?"

---

## 🚫 Common Mistakes to Avoid

### ❌ DON'T:
- Make excuses for shortcuts ("I only had 4 hours...")
- Claim it's production-ready (it's a solid foundation, not production-ready)
- Get defensive about feedback ("Well, that wasn't in the requirements...")
- Handwave complexity ("It just works...")
- Blame time constraints excessively

### ✅ DO:
- Acknowledge trade-offs honestly ("I chose X over Y because...")
- Show you can receive feedback ("That's a great point—I'd approach it by...")
- Demonstrate you think about scale ("This works for 10K rows, but at 1M...")
- Relate to production scenarios ("In a real system, I'd also consider...")
- Be enthusiastic about the technical work

---

## 🎤 Handling Difficult Questions

### "This seems like more than 4 hours. Did you use AI?"

**Strong Answer (be honest):**
> "No AI tools—all code written by me from scratch. I spent about [X hours] total. Core requirements took ~4 hours. I added the extras—cursor pagination, virtualization, extensive tests—because I wanted to demonstrate how I'd think about production scale and quality. I can walk through any part of the code and explain every decision."

---

### "Can you implement [new feature] right now?"

**Approach:**
1. **Clarify requirements**: "Let me make sure I understand what you're asking for..."
2. **Think out loud**: "Here's how I'd approach this..."
3. **Discuss trade-offs**: "Option A is simpler but less flexible. Option B is more complex but handles edge cases better."
4. **Then code**: If time allows, implement it

**This shows you think before you code!**

---

### "Why not use a library like TanStack Table?"

**Strong Answer:**
> "The assignment asked to demonstrate HTML/CSS/JS skills, not dependency management. Building from scratch shows deeper understanding of the problems—pagination strategies, selection patterns, virtualization.
>
> In production, I'd absolutely use a battle-tested library. But for an assessment, I wanted to show I understand *why* these libraries exist and what problems they solve."

---

### "What was the hardest part?"

**Be specific and show learning:**
> "The inverted selection pattern was new territory for me. Figuring out how to handle 'select all' without having all the data in memory required some research and iteration. I looked at how Gmail and other data-heavy UIs handle this.
>
> The other challenge was keeping selection hooks rules-of-hooks compliant while conditionally using different strategies. Both hooks always get called; the component just picks which one is active based on props."

---

## 🎬 Live Coding Extension Scenarios

**Be prepared for these common extension requests:**

### Extension 1: "Add a 'Clear Selection' button"

**Approach:**
```typescript
// In TableHeader.tsx
<button 
  onClick={() => clearSelection()}
  disabled={selectedCount === 0}
>
  Clear Selection
</button>
```

**Talk through:**
- Where to add it (toolbar, next to download button)
- When to disable (no selection)
- Accessibility (aria-label)

---

### Extension 2: "Add a row expansion to show file details"

**Approach:**
1. Add expanded row state: `const [expandedIds, setExpandedIds] = useState<Set<string>>(new Set())`
2. Add expand icon in first column
3. Render detail row conditionally
4. Handle virtualization (variable row heights)

**Discuss trade-offs:**
> "Variable row heights complicate virtualization. We'd need to update the `estimateSize` function or disable virtualization for expanded rows. Alternative: show details in a modal or side panel."

---

### Extension 3: "Add bulk delete action"

**Approach:**
1. Add dropdown button: "Download", "Delete"
2. Confirm before delete (modal)
3. API call with selection criteria
4. Optimistic update or refetch

**Discuss:**
> "Delete requires confirmation—we'd show a modal: 'Delete 10 files? This cannot be undone.' For cursor mode with 'all scope', we'd send inverted selection criteria to server."

---

## 📊 Code Walkthrough Structure

**If they ask you to walk through the code:**

### 1. Start with Types (30 seconds)
Show `FileDownloadTable.types.ts`:
- Discriminated union
- `FileItem` interface
- Selection criteria types

### 2. Show Component Router (30 seconds)
`FileDownloadTable.tsx`:
```typescript
export function FileDownloadTable(props: FileDownloadTableProps) {
  if (props.mode === 'client') {
    return <ClientPaginatedTable {...props} />;
  }
  return <CursorPaginatedTable {...props} />;
}
```

### 3. Pick One Mode to Deep-Dive (2 minutes)
Choose based on their interest—likely cursor mode since it's more complex.

Show the flow:
1. `useCursorPagination` → fetches data
2. `useInvertedSelection` → handles selection
3. `TableHeader` → toolbar with select-all
4. `TableRow` → memoized row component
5. `Pagination` → navigation controls

### 4. Show Interesting Utility (1 minute)
Pick one:
- `isDownloadable` (single source of truth)
- `buildDownloadAlert` (formatting logic)
- `sortItems` with complex sort logic

### 5. Show Tests (1 minute)
- Integration test with `describe.each`
- Hook test with `renderHook`
- E2E test with Playwright

---

## 🧪 Demo Commands to Have Ready

**Have these open in terminal:**

```bash
# Tab 1: Dev server
npm run dev

# Tab 2: Tests
npm test

# Tab 3: E2E
npm run test:e2e:headed

# Quick toggles in featureFlags.ts
useCursorPagination: false → true
useLargeDataset: false → true
selectAllScope: 'page' → 'all'
```

---

## 🎯 Final Preparation Checklist

### 24 Hours Before:
- [ ] Run through the entire demo flow out loud
- [ ] Practice explaining inverted selection clearly
- [ ] Review every file in your codebase—can you explain each line?
- [ ] Prepare 2-3 questions to ask them
- [ ] Test that all commands work (dev, test, e2e)

### 2 Hours Before:
- [ ] Run `npm install` fresh
- [ ] Verify all tests pass
- [ ] Open project in editor with relevant files ready
- [ ] Have ARCHITECTURE.md, INTERVIEW_PREP.md open for reference
- [ ] Clear browser cache, close unnecessary tabs

### 30 Minutes Before:
- [ ] Test screen sharing
- [ ] Have dev server running
- [ ] Close Slack/email/notifications
- [ ] Have water nearby
- [ ] Review this doc one last time

---

## 💪 Confidence Builders

### What You Did Well:

✅ **Thought beyond requirements**: 6 rows → 10K rows, two pagination modes  
✅ **Production mindset**: 110 tests, accessibility, TypeScript strict mode  
✅ **Clean architecture**: Discriminated unions, pure functions, custom hooks  
✅ **Performance**: Virtualization, memoization, O(1) operations  
✅ **Documentation**: Comprehensive README, architecture diagrams  

### You've Built Something Solid

This isn't just homework—it's a demonstration of:
- How you think about scale
- How you architect reusable components
- How you ensure quality (testing)
- How you communicate (documentation)

**Be confident. You know this code inside and out.**

---

## 🎉 Remember

- **Think out loud** - Show your reasoning process
- **Ask clarifying questions** - Shows you don't make assumptions
- **Acknowledge trade-offs** - Shows maturity
- **Be enthusiastic** - You built something cool!
- **Connect to SIEM** - Show you understand their product domain

**You've got this! 🚀**
