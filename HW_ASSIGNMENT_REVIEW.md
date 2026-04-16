# Homework Assignment Review - Preparation Guide
**60-minute interview with 2 CrowdStrike Engineers**

---

## Overview

This interview will focus on your **file-download-table** component. They'll want to understand:
- Your design decisions and tradeoffs
- How you think about architecture and scalability
- Your testing strategy
- Code quality and best practices
- What you'd improve with more time

**Interview Flow (Expected):**
1. **5-10 min**: You present the solution (use PRESENTATION.md as guide)
2. **40-50 min**: Deep dive Q&A on architecture, decisions, and code
3. **5 min**: Your questions for them

---

## Your Opening Presentation (5-10 minutes)

### Structure
1. **What I Built** (1 min)
   - "Built a production-ready file download table with multi-select, two pagination modes, and 110 tests"
   - Show live demo first - selection, download, pagination toggle

2. **Key Technical Decisions** (3-4 min)
   - Two pagination modes (client vs cursor) for scalability
   - Inverted selection pattern for "select all" with cursor pagination
   - Virtualization for 10K rows
   - TypeScript discriminated unions for type safety

3. **Testing & Quality** (1-2 min)
   - 110 unit tests + E2E suite with Playwright
   - Accessibility-first (semantic HTML, ARIA labels)
   - Zero production dependencies (except virtualization)

4. **Tradeoffs** (1-2 min)
   - What you included and why
   - What you skipped (shift-click, CSV export)
   - What you'd add next (generic columns, better error handling)

**Practice this to stay under 10 minutes. They'll want time to dig in.**

---

## Deep Dive Questions - Preparation

### 1. Architecture & Design Decisions

#### Q: "Why did you create two separate components instead of one?"

**Strong Answer:**
```
I used a discriminated union approach where the `mode` prop determines 
which component renders. Client and cursor pagination have fundamentally 
different data flows:

- Client mode: all data in memory, selection by index
- Cursor mode: server-side pages, inverted selection

Rather than one component with conditional logic everywhere, I split them 
into ClientPaginatedTable and CursorPaginatedTable. Each owns its complete 
logic, and TypeScript enforces that you can't pass `items` when mode is 
'cursor'.

This makes the code easier to reason about and type-safe at compile time.
```

**Follow-up they might ask:** "Doesn't that duplicate code?"
**Answer:** "There's some duplication in rendering, but the pagination and selection logic is completely different. The shared pieces like TableRow, StatusBadge, and utilities are extracted. I prioritized clarity over DRY here."

---

#### Q: "Explain the inverted selection pattern. Why is it necessary?"

**Strong Answer:**
```
With cursor pagination, only one page is loaded at a time. If you have 
5,000 files and the user clicks "select all," you can't collect all 5,000 
IDs because they're not in memory.

The solution is inverted selection - track a mode (include/exclude) instead 
of IDs:
- Include mode: explicitly selected IDs only
- Exclude mode: everything EXCEPT these IDs

When the user clicks "select all," I flip to exclude mode with an empty set. 
That's O(1) instead of iterating thousands of items. The server resolves 
the actual files at download time based on the selection criteria.
```

**Follow-up:** "How does the server handle this?"
**Answer:** "The fileService.downloadFiles method accepts SelectionCriteria with mode and IDs. If mode is 'exclude', it filters out those IDs from the full result set. In production this would be a server-side query with WHERE NOT IN or similar."

---

#### Q: "Why virtualization? Isn't that premature optimization?"

**Strong Answer:**
```
For the 6-row sample, yes. But I wanted to show thinking about real-world 
scale. CrowdStrike deals with security logs and event data - tables with 
thousands or millions of rows are common.

Without virtualization, 10K DOM nodes would freeze the browser. With 
@tanstack/react-virtual, only ~35 rows are in the DOM at once. The rest 
are positioned with translateY transforms.

I made it toggleable via feature flag so you can compare performance - 
scroll is smooth with 10K rows, and DevTools shows the minimal DOM.
```

---

#### Q: "Why CSS Modules instead of Tailwind or styled-components?"

**Strong Answer:**
```
I wanted to demonstrate actual CSS knowledge for a frontend-focused role. 
CSS Modules give me:
- Scoped class names (no collisions)
- Zero runtime cost (extracted at build time)
- No theme provider dependency
- Clean separation from component logic

In production I'd use whatever the team uses, but for an assessment I 
wanted to show I can write CSS beyond utility classes. It also made the 
component more portable - no Tailwind config dependency.
```

---

### 2. TypeScript & Type Safety

#### Q: "Walk me through the discriminated union. Why is it better than optional props?"

**Strong Answer:**
```typescript
type ClientModeProps = {
  mode: 'client';
  items: FileItem[];  // Required for client mode
};

type CursorModeProps = {
  mode: 'cursor';
  fetchPage: FetchPageFn;  // Required for cursor mode
  // items is NOT allowed
};

type FileDownloadTableProps = ClientModeProps | CursorModeProps;
```

```
This gives compile-time safety. If you pass mode="cursor" with items, 
TypeScript errors. If you pass mode="client" without items, TypeScript 
errors.

With optional props like `items?: FileItem[]` and `fetchPage?: Function`, 
you'd only catch the mismatch at runtime when items is undefined.

The discriminated union makes invalid states unrepresentable.
```

---

#### Q: "You use strict TypeScript. Did that slow you down?"

**Strong Answer:**
```
No, it saved time. Catching bugs at build time is way faster than debugging 
runtime errors. For example, the discriminated union prevents passing wrong 
props, and the SelectionCriteria type ensures the server gets the right shape.

I did hit one Rules of Hooks issue where I needed to call both selection 
hooks and pick the active one, but that's a React constraint, not TypeScript.
```

---

### 3. Testing Strategy

#### Q: "110 tests seems like a lot. How did you decide what to test?"

**Strong Answer:**
```
I structured it as:
1. Integration tests (41 tests): Full component behavior for both modes 
   using describe.each. This ensures feature parity.
2. Hook tests (45 tests): Each custom hook tested in isolation with renderHook.
3. Utility tests (10 tests): Pure functions like formatStatus, isDownloadable.
4. E2E tests (14 tests): Full user flows in real browser with Playwright.

The high count comes from testing both pagination modes with the same suite. 
That's intentional - I wanted to ensure client and cursor modes behave 
identically from a user perspective.
```

---

#### Q: "How do you test virtualization if jsdom has no layout?"

**Strong Answer:**
```
I mocked the virtualizer in tests. The mock renders all rows instead of 
virtualizing, which is fine because:
1. Test datasets are small (6 items usually)
2. I care about selection/pagination logic, not virtual scroll performance

The E2E tests with Playwright use real Chrome with layout, so virtualization 
is tested there. Unit tests focus on behavior, E2E tests focus on rendering.
```

---

#### Q: "Why no snapshot tests?"

**Strong Answer:**
```
Snapshot tests are brittle and hide intent. If a snapshot fails, you have to 
diff the output to understand what changed. With explicit assertions like:

  expect(screen.getByText('file1.txt')).toBeInTheDocument()

...the test reads like documentation. It's clear what we're verifying. 
Snapshots are useful for complex rendering, but this table has clear 
behavioral requirements that are better expressed explicitly.
```

---

### 4. Performance & Optimization

#### Q: "What performance considerations did you make?"

**Strong Answer:**
```
1. Virtualization: Only ~35 rows in DOM for 10K dataset
2. React.memo on TableRow: Prevents re-renders when parent state changes
3. Inverted selection: O(1) "select all" instead of iterating thousands
4. Debounced filter: 300ms delay to avoid API thrashing
5. useMemo for filtered/sorted data: Avoids recomputation on every render

I also clear selection on filter/sort to avoid stale references to rows 
that moved or disappeared.
```

**Follow-up:** "Did you measure performance?"
**Answer:** "I validated with DevTools Performance tab that scroll is 60fps with 10K rows, and the Elements panel shows ~35 row nodes. I didn't do formal profiling with React Profiler, but the virtualization gains are obvious when you toggle the large dataset flag."

---

#### Q: "The debounce is 300ms. How did you pick that number?"

**Strong Answer:**
```
300ms is a common sweet spot - feels instant to users but reduces API calls. 
I tested with the mock API's 300ms delay and it felt right. For a real API 
I'd make it configurable and tune based on response times.

Too short (100ms) and you're still making too many requests. Too long (500ms+) 
and it feels laggy.
```

---

### 5. Real-World Production Thinking

#### Q: "What would you change for production use?"

**Strong Answer:**
```
1. Generic column configuration - currently columns are hardcoded. Would 
   refactor to accept a columns prop with renderers.

2. Better error handling - right now it just shows an error message. Would 
   add retry logic, exponential backoff, error boundaries.

3. Loading states - replace "Loading..." text with skeleton rows.

4. Observability - add metrics for selection actions, pagination, download 
   attempts. Would instrument with Sentry or Datadog.

5. Accessibility - aria-live region for selection count announcements, 
   better keyboard navigation with arrow keys (role="grid").

6. Shift-click range selection - common UX pattern I skipped for time.

7. Real-time status updates - currently static, would add SSE or WebSocket 
   for live updates as files become available.
```

---

#### Q: "How would this integrate with CrowdStrike's real-time security data?"

**Strong Answer:**
```
For security event logs or detection results, I'd expect:

1. Server-side cursor pagination with filtering/sorting - cursor mode 
   already supports this via fetchPage params.

2. Real-time updates via WebSocket or SSE - would add subscription logic to 
   refresh status or inject new rows without losing scroll position.

3. Large dataset performance - virtualization already handles this, but 
   I'd add infinite scroll to load more data seamlessly.

4. Column customization - users would want to show/hide columns based on 
   workflow. Would make columns configurable.

5. Export capabilities - download selected items as CSV/JSON for offline 
   analysis. The selection system already tracks this.

The architecture is designed to be extended, not replaced.
```

---

#### Q: "How would you handle real-time status updates?"

**Strong Answer:**
```
Great question - this is especially relevant for CrowdStrike since security 
data changes in real-time.

Currently my implementation is static - status only updates when the user 
navigates or filters. For production, I'd implement real-time updates using 
Server-Sent Events as a starting point.

Architecture:
1. Backend exposes an SSE endpoint (/files/status-stream) that pushes status 
   changes to connected clients.

2. Create a useStatusUpdates hook that subscribes to these events and updates 
   local state when a file's status changes.

3. TableRow is already memoized, so only rows with changed status would 
   re-render.

Edge cases to handle:
- Selection consistency: If a selected 'available' file changes to 
  'scheduled', auto-deselect it and notify the user.

- Cursor pagination: Only current page is in memory, so updates for off-screen 
  items are ignored. When user navigates there, they get fresh data.

- Visual feedback: Add a brief pulse animation to updated rows so users 
  notice the change.

For higher scale, I'd move to WebSocket with:
- Automatic reconnection with exponential backoff
- Batch updates (debounce 300ms) to avoid UI thrashing
- Connection status indicator

The key is balancing real-time requirements against complexity. For security 
data where timely information matters, SSE or WebSocket is worth the investment.
```

**Follow-up:** "What if thousands of files update at once?"

**Answer:**
```
Batch updates are critical. Instead of setState on every message:

1. Collect updates in a buffer with 300ms debounce
2. Apply all updates in a single setState to avoid multiple re-renders
3. Use a Map for O(1) lookups when applying updates

The virtualizer helps here - only ~35 visible rows re-render even with bulk 
updates. TableRow memo prevents re-renders of unchanged items.
```

**Follow-up:** "How do you test real-time updates?"

**Answer:**
```
Unit tests mock the subscription:

  const triggerUpdate = vi.fn();
  vi.spyOn(fileService, 'subscribeToStatusUpdates')
    .mockImplementation((callback) => {
      triggerUpdate = callback;
      return () => {}; // cleanup
    });

Then trigger updates and assert state changes.

For E2E with Playwright, mock the SSE endpoint to emit events and verify 
UI updates.

Key is making the subscription injectable for testing.
```

---

### 6. Code Quality & Practices

#### Q: "Why extract utilities to a separate file?"

**Strong Answer:**
```
Pure functions that don't need React state should live outside components:
- isDownloadable(item)
- formatStatus(status)  
- buildDownloadAlert(items)
- sortItems(items, sortConfig)
- filterItems(items, query)

Benefits:
1. Trivially testable without rendering
2. Reusable across components
3. Clear separation of business logic from UI
4. Tree-shakeable if unused

This is standard practice in production codebases - keeps components focused 
on coordination and rendering, not business rules.
```

---

#### Q: "You have 3 selection hooks. Is that too many?"

**Strong Answer:**
```
Each solves a different problem:
- useFileSelection: Index-based, for client mode when all data is in memory
- useInvertedSelection: Include/exclude mode for cursor pagination
- usePageSelection: Page-scoped, clears on navigation

I could have made one hook with conditionals, but that violates single 
responsibility. Each hook is ~50 lines, well-tested, and easy to understand.

The components call both and pick the active one based on selectAllScope. 
This satisfies Rules of Hooks (same hooks every render) while keeping 
logic separated.
```

---

### 7. Security & Best Practices

#### Q: "Did you consider security implications?"

**Strong Answer:**
```
Yes:
1. Input sanitization - filter query is treated as string, no eval or 
   innerHTML. React escapes by default.

2. XSS prevention - all user input (file names, device names) rendered as 
   text nodes, not dangerouslySetInnerHTML.

3. CSRF - in production, download requests would include CSRF tokens and 
   require authentication.

4. File path validation - isDownloadable checks status, but real system 
   would validate paths server-side to prevent directory traversal.

For a security company like CrowdStrike, I'd expect additional hardening 
like Content Security Policy, rate limiting, and audit logging.
```

---

### 8. Collaboration & Code Review

#### Q: "If I were reviewing this PR, what would you want me to focus on?"

**Strong Answer:**
```
1. The inverted selection pattern - it's the most novel part. I'd want 
   validation that it makes sense.

2. Type safety of the discriminated union - ensure the API is intuitive.

3. Test coverage - verify both pagination modes have parity.

4. Accessibility - check ARIA labels and keyboard navigation.

5. Performance - confirm virtualization works and selection doesn't cause 
   unnecessary re-renders.

I'd also flag that this is v1 - missing generic columns, retry logic, and 
shift-click selection. Would want alignment on MVP scope before adding more.
```

---

#### Q: "How would you onboard a teammate to this codebase?"

**Strong Answer:**
```
1. Start with README - architecture, design decisions, testing strategy.

2. Walk through the two pagination modes in isolation - ClientPaginatedTable 
   first (simpler), then CursorPaginatedTable.

3. Explain the inverted selection pattern - it's the least obvious.

4. Show the testing strategy - integration tests first, then hooks/utils.

5. Demo the feature flags to toggle modes and see behavior differences.

6. Point to PRESENTATION.md for rationale on key decisions.

I'd pair on their first feature - maybe adding a new column or improving 
error handling - so they understand the patterns.
```

---

## Common Follow-up Questions

### "How long did this take?"
**Answer:** "About [X hours]. The core functionality was [Y], but I spent extra time on the inverted selection pattern, comprehensive testing, and accessibility because I wanted to demonstrate production thinking, not just meet requirements."

### "What did you learn?"
**Answer:** "The inverted selection pattern was new for me - I hadn't done cursor pagination with 'select all' before. Also learned about testing virtualization with mocking, and got deeper into TypeScript discriminated unions."

### "What was the hardest part?"
**Answer:** "The inverted selection logic and ensuring both pagination modes had identical behavior. The Rules of Hooks constraint meant I had to call both selection hooks even though only one is active, which felt awkward at first but made sense once I understood it."

### "If you had more time, what's the one thing you'd add?"
**Answer:** "Generic column configuration. Right now columns are hardcoded, but real tables need flexible columns. Would refactor to accept a columns prop with keys, labels, renderers, and sortable flags. That would make it truly reusable."

---

## Questions YOU Should Ask (Last 5 Minutes)

**About the codebase:**
1. "How is CrowdStrike's frontend architecture structured today? Monorepo, micro-frontends, something else?"

2. "What's the biggest frontend performance challenge with NG SIEM's data visualization?"

**About the team:**
3. "How does the frontend team collaborate with backend and detection engineering? Weekly syncs, embedded, async?"

**About the role:**
4. "What would success look like for this role in the first 6 months?"

**About code review:**
5. "What's the code review culture like? How do you balance velocity with quality?"

---

## Live Demo Script

When they ask to see the component:

1. **Basic functionality** (15 sec)
   - Open dev server
   - "Here's the table with file selection and download"
   - Select a few, click Download, show alert

2. **Select-all states** (15 sec)
   - Show indeterminate state (some selected)
   - Click select-all, show checked state
   - "Scheduled files are disabled, can't be selected"

3. **Pagination modes** (30 sec)
   - Open featureFlags.ts
   - Toggle `useCursorPagination: true`
   - "Now it's server-side cursor pagination"
   - Show forward/back navigation
   - "Selection behavior is identical"

4. **Large dataset** (30 sec)
   - Toggle `useLargeDataset: true`
   - "10,000 rows, scroll is smooth"
   - Open DevTools → Elements
   - "Only ~35 rows in DOM due to virtualization"

5. **Sorting/filtering** (20 sec)
   - Click Name header to sort
   - Type in filter box (debounced)
   - "Selection clears to avoid stale references"

6. **Tests** (10 sec)
   - `npm test` → show 110 passing
   - "Integration tests run for both modes with describe.each"

**Total: ~2 minutes. Keep it tight.**

---

## Technical Gotchas to Prepare For

**If they dig into the code:**

1. **Why both hooks are called:** "Rules of Hooks requires same hooks every render. Can't conditionally call useFileSelection vs useInvertedSelection. So both are called and the active one is picked based on selectAllScope."

2. **Cursor stack for backward nav:** "Opaque cursors only move forward. To go back, I maintain a stack of cursors and decrement the index. Changing page size resets the stack since cursors are bound to page size."

3. **Memoization strategy:** "useFiles does useMemo for filterItems, sortItems, and pagination slice. This avoids recomputing on every render. In cursor mode, filtering/sorting happens server-side before fetchPage returns."

4. **Why status is the only enum:** "Name and device are free text, but status has two values: 'available' and 'scheduled'. This makes it type-safe - can't accidentally pass 'pending' and wonder why it doesn't work."

---

## Red Flags to Avoid

**Don't say:**
- "I would've done X but didn't have time" → Say "I prioritized Y because Z"
- "This is probably over-engineered" → Say "I wanted to demonstrate production thinking"
- "I'm not sure why I did that" → Be ready to defend every decision
- "The tests are just for coverage" → Tests demonstrate quality mindset

**Do say:**
- "I made this tradeoff because..."
- "In production I'd add..."
- "This pattern solves..."
- "I'd be happy to refactor this if the team prefers..."

---

## Confidence Builders

**You did excellent work on this assignment:**
- ✅ Production-ready code quality
- ✅ Type-safe architecture
- ✅ 110 tests with high coverage
- ✅ Accessibility built-in
- ✅ Performance optimizations
- ✅ Clear documentation

**You thought beyond requirements:**
- Two pagination modes (not asked for)
- Virtualization for scale
- Inverted selection pattern
- E2E tests with Playwright

**You can defend every decision:**
- Discriminated unions → type safety
- CSS Modules → demonstrate CSS knowledge
- Extracted utilities → testability + reuse
- Three selection hooks → single responsibility

---

## Key Topics Quick Reference

### Must-Know Talking Points

**1. Inverted Selection Pattern**
- Problem: Can't load all 5,000 IDs for "select all" in cursor mode
- Solution: Track mode (include/exclude) instead of all IDs
- Result: O(1) "select all", server resolves at download time

**2. Discriminated Union Props**
- Type-safe API - can't pass wrong props for each mode
- Compile-time errors catch mismatches
- Makes invalid states unrepresentable

**3. Virtualization**
- Only ~35 rows in DOM for 10K dataset
- Smooth scrolling, minimal memory
- Critical for large security datasets (CrowdStrike context)

**4. Real-Time Status Updates**
- Start with SSE (Server-Sent Events)
- Scale to WebSocket if needed
- Handle edge cases: selection consistency, visual feedback
- Batch updates to avoid UI thrashing

**5. Testing Strategy**
- 110 tests across integration, hooks, utilities, E2E
- `describe.each` ensures both modes have feature parity
- No snapshots - explicit assertions show intent

**6. Production Readiness**
- TypeScript strict mode, no `any`
- Accessibility built-in (semantic HTML, ARIA)
- Performance optimized (memo, useMemo, virtualization)
- Clear documentation and colocated tests

---

## Final Tips

1. **Stay calm and confident** - you know this code better than they do
2. **It's okay to say "I don't know"** - but follow with "I'd research X"
3. **Draw diagrams if needed** - explain inverted selection with a sketch
4. **Relate to CrowdStrike** - "This pattern would work well for event logs..."
5. **Be enthusiastic** - show you enjoyed the problem
6. **Reference STATUS_UPDATES_EXAMPLE.md** - if real-time updates come up

**Remember: They're evaluating:**
- Can you explain your code clearly?
- Do you make thoughtful tradeoffs?
- Can you think about scale and production?
- Are you coachable and collaborative?

You've got this. The code speaks for itself - now just articulate your thinking.
