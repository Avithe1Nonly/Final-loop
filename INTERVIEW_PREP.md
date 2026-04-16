# Assessment Interview Prep

Comprehensive list of potential questions and extension problems for your assessment review.

---

## Technical Implementation Questions

### Architecture & Design

**Q: Why did you split the component into ClientPaginatedTable and CursorPaginatedTable?**
- Each mode has fundamentally different data flow and state management
- Discriminated union gives compile-time type safety
- Easier to test and maintain than one component with lots of conditionals
- Each component can optimize for its specific use case

**Q: Why three different selection hooks?**
- Each solves a different problem domain:
  - `useFileSelection`: Index-based, knows full array (client mode)
  - `useInvertedSelection`: ID-based with mode flipping for O(1) select-all
  - `usePageSelection`: Page-scoped, clears on navigation
- Could have made one hook with conditionals, but preferred separation of concerns
- Easier to test and reason about in isolation

**Q: Explain how inverted selection works. Why is it O(1)?**
- With cursor pagination, only current page is in memory
- Can't collect all 5,000 IDs upfront
- Instead, track a mode (`include` or `exclude`) + small set of exceptions
- "Select all" just flips to `exclude` mode with empty set
- Server resolves actual items via `resolveSelection()`
- O(1) because we're just flipping a boolean, not iterating

**Q: How does the discriminated union pattern work in your component API?**
```tsx
type Props = 
  | { mode: 'client'; items: FileItem[] }
  | { mode: 'cursor'; fetchPage: Function }
```
- TypeScript narrows props based on `mode` discriminant
- Can't pass `items` when `mode='cursor'` → compile error
- Prevents runtime bugs, better DX with autocomplete

**Q: Why did you extract utility functions to a separate file?**
- Pure functions don't need React state or lifecycle
- Trivially testable (no rendering needed)
- Reusable across multiple components
- Clear separation: side effects vs pure logic
- Single source of truth (e.g., `isDownloadable`)

### Component-Specific Code

**Q: Why is StatusBadge using aria-hidden on the dot?**
```tsx
<span className={styles.statusDot} aria-hidden="true" />
```
- The dot is purely decorative (visual indicator)
- Screen readers already announce "Available" text
- Announcing the dot would be redundant/confusing
- Follows ARIA best practice: hide decorative elements

**Q: Why React.memo on TableRow?**
- Table has potentially thousands of rows
- Without memo, every selection change re-renders all rows
- With memo, only affected rows re-render
- Performance optimization for large datasets
- Trade-off: slight memory overhead for memoization

**Q: How does the indeterminate checkbox state work?**
- HTML has no `indeterminate` attribute
- Must set via DOM ref: `ref.current.indeterminate = true`
- Managed in TableHeader component
- Visual indicator for "some but not all" selected

**Q: Why debounce the filter input?**
- Prevents API thrashing (in cursor mode)
- Better UX: doesn't fire on every keystroke
- 300ms delay balances responsiveness vs performance
- Could make configurable for different use cases

### State Management

**Q: Why hooks instead of Context API?**
- Selection state is local to table component
- No need to share across distant components
- Simpler mental model: props down, callbacks up
- Easier to test (no provider setup)
- Could refactor to Context if needed for deeply nested children

**Q: How do you handle selection persistence across page changes?**
- Depends on `selectAllScope` prop:
  - `'page'`: `usePageSelection` clears on navigation via `useEffect`
  - `'all'`: State persists, IDs tracked across pages
- Inverted selection makes "all" mode scalable

**Q: Why clear selection when sort/filter changes?**
- Rows might move or disappear from current view
- Stale selections are confusing UX
- User expects fresh start after view change
- Easy to miss what's still selected if rows shift

---

## Testing Questions

**Q: How did you achieve 110 tests?**
Breakdown:
- 41 integration tests (shared across both modes via `describe.each`)
- 45 hook tests (each selection/pagination hook isolated)
- 10 utility tests (pure functions)
- 10 API service tests
- 4 data fetching tests

**Q: Why use describe.each for integration tests?**
```tsx
describe.each(['client', 'cursor'])('FileDownloadTable [%s]', (mode) => {
  // Same tests for both modes
})
```
- Ensures feature parity between pagination modes
- DRY: write once, test both
- Catches regressions if one mode diverges
- Documents that both modes should behave identically

**Q: How do you test the virtualizer?**
- Mock `@tanstack/react-virtual` in tests
- jsdom has no layout engine (all elements have 0 height)
- Mock returns all rows as "virtual" so we can test selection logic
- Real virtualization tested in E2E with Playwright

**Q: Why no snapshot tests?**
- Snapshots are brittle (break on any HTML change)
- Don't catch logic bugs, only structural changes
- Explicit assertions document expected behavior
- Harder to review snapshot diffs in PRs
- Prefer behavioral tests over structural

**Q: How do you test accessibility?**
- Unit: Check `aria-label`, `aria-sort`, `role` attributes exist
- Integration: Verify disabled checkboxes, semantic HTML
- E2E: Playwright can test keyboard navigation, focus order
- Manual: Tested with VoiceOver (mentioned gaps in README)

---

## Performance Questions

**Q: How does virtualization improve performance?**
- Without: 10K rows = 10K DOM nodes = ~500ms render + high memory
- With: Only ~35 rows rendered (600px viewport / 41px row height + overscan)
- Rows positioned absolutely with `translateY`
- Smooth 60fps scrolling even at 10K rows
- Memory usage stays constant regardless of dataset size

**Q: What's the memory impact of inverted selection?**
- Best case (select all): O(1) - just a mode flag
- Worst case (select half): O(n/2) - half the IDs in the set
- For 5,000 available items: ~50KB for ID strings
- Much better than storing 5,000 full objects

**Q: How would this perform with 1 million rows?**
- Client mode: Would break (can't load 1M items in memory)
- Cursor mode: Fine (only current page loaded)
- Virtualization: No issue (still renders ~35 rows)
- Inverted selection: O(1) select-all scales perfectly
- Main bottleneck: Server query time, network latency

**Q: Why memoize the processedItems calculation?**
```tsx
const processedItems = useMemo(
  () => sortItems(filterItems(items, query), sortConfig),
  [items, query, sortConfig]
)
```
- Avoid re-filtering/sorting on every render
- Expensive operations with large arrays
- Only recalculate when inputs actually change
- Stable reference prevents child re-renders

---

## Accessibility Questions

**Q: How is this component accessible?**
- Semantic HTML (`<table>`, `<th scope="col">`)
- ARIA labels on all interactive elements
- `aria-sort` on sortable columns
- Disabled checkboxes (skip in keyboard nav)
- `role="alert"` for error states
- Pagination in `<nav>` with descriptive labels

**Q: What accessibility gaps remain?**
- Selection count changes aren't announced (need `aria-live`)
- No visual focus indicators beyond browser defaults
- Could add skip links for large tables
- Keyboard shortcuts for power users (e.g., Space to select)

**Q: How do you test with screen readers?**
- Manual testing with VoiceOver (macOS)
- Playwright can test some ARIA attributes programmatically
- Automated tools like axe-core for basic checks
- Real screen reader testing is manual

**Q: Why disable checkboxes instead of hiding them?**
- Shows the file exists but isn't available
- Maintains table layout consistency
- Visual indicator (grayed out) communicates state
- Skipped in keyboard nav (good UX)
- More explicit than removing the element

---

## Scalability & Architecture Questions

**Q: How would you connect this to a real API?**
- Cursor mode is already designed for it
- Swap `API_URL` in `fileService.ts` from empty to real endpoint
- Fetch functions already have real fetch paths with error handling
- Server needs to implement:
  - `GET /files?pageSize=50&cursor=abc`
  - `POST /files/resolve-selection` with include/exclude criteria
- Add loading states, retry logic, better error messages

**Q: How would you make this a generic datatable?**
- Replace hardcoded columns with config:
```tsx
columns={[
  { 
    key: 'name', 
    label: 'Name', 
    sortable: true,
    renderCell: (item) => item.name 
  },
  { 
    key: 'status', 
    label: 'Status', 
    sortable: true, 
    renderCell: (item) => <StatusBadge status={item.status} /> 
  }
]}
```
- Generic selection key: `getItemId={(item) => item.id}`
- Configurable select criteria: `isSelectable={(item) => item.available}`
- Render prop for custom row content

**Q: How would you handle real-time updates?**
- WebSocket connection for status changes
- Subscribe on mount: `socket.on('file:status-change', handleUpdate)`
- Update items array when status changes
- If using cursor mode, invalidate cache and refetch
- Could add optimistic updates for better UX

**Q: How would this work in a microfrontend architecture?**
- Already prop-based (no internal config dependencies)
- Could wrap in Web Component for framework-agnostic use
- Emit custom events instead of callbacks
- Package as npm module with peer dependencies
- Style isolation via Shadow DOM or CSS Modules

---

## Trade-Offs & Design Decisions

**Q: Why CSS Modules instead of Tailwind/styled-components?**
- Wanted to demonstrate raw CSS knowledge
- Zero runtime cost (extracted at build time)
- No theme provider needed (component is self-contained)
- Scoped class names prevent collisions
- Trade-off: More verbose than utility classes
- In production, I'd use whatever the team uses

**Q: Why TypeScript over JavaScript?**
- Catch errors at compile time, not runtime
- Better DX with autocomplete and inline docs
- Self-documenting code (types as contracts)
- Refactoring confidence (compiler catches breaks)
- Industry standard for React apps

**Q: What would you do differently with more time?**
1. Generic column configuration (currently hardcoded)
2. Better error handling with retry + exponential backoff
3. `aria-live` for selection announcements
4. Shift-click range selection
5. Skeleton loading states (not just "Loading…")
6. Column resizing and reordering
7. Export to CSV
8. Keyboard shortcuts (Space to select, Ctrl+A for select-all)

**Q: Why build from scratch instead of using a library like TanStack Table?**
- Assignment asked to see HTML/CSS/JS skills
- Libraries abstract away implementation details
- Building from scratch demonstrates deeper understanding
- Shows architectural thinking (pagination modes, selection strategies)
- In production: I'd use a battle-tested library

---

## Potential Extension Problems

### Extension 1: Bulk Actions Beyond Download

**Prompt**: "Add support for multiple actions: Download, Delete, Archive. Each requires different confirmation flows."

**Implementation considerations**:
- Dropdown button instead of single "Download" button
- Each action needs different server endpoint
- Delete requires confirmation modal
- Archive might be optimistic update
- Disable/enable actions based on selection and permissions
- Track action state (loading, success, error)

**Code changes**:
```tsx
interface BulkAction {
  label: string;
  icon?: ReactNode;
  handler: (items: FileItem[]) => Promise<void>;
  requiresConfirm?: boolean;
  isEnabled?: (items: FileItem[]) => boolean;
}
```

---

### Extension 2: Multi-Column Sorting

**Prompt**: "Allow sorting by multiple columns simultaneously (e.g., sort by Device, then by Name within each device)."

**Implementation considerations**:
- Shift+click to add secondary sort
- Visual indicators for sort priority (1, 2, 3)
- Update `SortConfig` to array: `Array<{ column, direction, priority }>`
- More complex sorting logic in `sortItems()`
- UI shows sort chips/badges

---

### Extension 3: Inline Editing

**Prompt**: "Make the Device column editable. Save changes to the server with optimistic updates."

**Implementation considerations**:
- Double-click or icon to enter edit mode
- Input validation (required field, character limit)
- Escape to cancel, Enter to save
- Optimistic update: change UI immediately, revert on error
- Track "dirty" state per row
- Batch API calls (don't save each cell individually)

---

### Extension 4: Column Visibility & Reordering

**Prompt**: "Add a column selector dropdown where users can hide/show columns and drag to reorder."

**Implementation considerations**:
- Store column visibility state
- Drag and drop for reordering (could use `@dnd-kit`)
- Persist preferences (localStorage or server)
- Update table layout dynamically
- Accessibility for drag-drop (keyboard alternative)

---

### Extension 5: Advanced Filtering

**Prompt**: "Add filter dropdowns per column: Status (multi-select), Device (search), Date range for a new 'Last Modified' column."

**Implementation considerations**:
- Different filter UI per column type (text, select, date)
- Combine filters with AND logic
- Show active filters as chips
- "Clear all filters" button
- Debounce text inputs, immediate for selects
- Update URL query params for shareable links

---

### Extension 6: Export to CSV

**Prompt**: "Add 'Export Selected' and 'Export All' options. Export should respect current sort and filters."

**Implementation considerations**:
- Generate CSV from selected items
- Respect column visibility settings
- Handle large exports (stream or chunked download)
- Format dates/special characters properly
- Add loading indicator
- For cursor mode: fetch all pages server-side

---

### Extension 7: Drag-and-Drop File Upload

**Prompt**: "Add a dropzone above the table. Users can drag local files to upload, which appear in the table with 'Uploading...' status."

**Implementation considerations**:
- Drag events: `onDragOver`, `onDrop`
- File validation (type, size limits)
- Upload progress bars
- Optimistic UI (show file immediately)
- Handle errors (file too large, network failure)
- Concurrent uploads (queue or parallel?)

---

### Extension 8: Row Expansion

**Prompt**: "Add a expand/collapse icon. Clicking a row shows details: File size, Created date, Last modified, Owner."

**Implementation considerations**:
- Track expanded rows: `Set<string>` of IDs
- Fetch details on expand (or include in initial data?)
- Animate expansion (CSS transition)
- Keyboard: Enter to expand, Escape to collapse
- Virtualization challenge: expanded rows have variable heights
- Update `estimateSize` for virtualizer

---

### Extension 9: Permissions & Role-Based Access

**Prompt**: "Add user roles. 'Viewers' can only download. 'Editors' can delete. 'Admins' see all files. Implement client-side permission checks."

**Implementation considerations**:
- Pass `currentUser` prop with role
- Filter visible items based on role
- Disable actions user doesn't have permission for
- Show tooltips explaining why action is disabled
- Server must enforce (client is just UX)

---

### Extension 10: Undo/Redo for Bulk Actions

**Prompt**: "After deleting items, show a toast with 'Undo' button for 5 seconds. Implement undo stack."

**Implementation considerations**:
- Track action history: `Array<{ type, items, timestamp }>`
- Toast with countdown timer
- Undo: revert optimistic update, call server
- Max stack size (memory management)
- Can't undo after leaving page (or persist to sessionStorage)

---

## Behavioral & Process Questions

**Q: How long did this take you?**
*Be honest. If over 4 hours, acknowledge the extras:*
- Core requirements: ~4 hours
- Extras (cursor pagination, virtualization, extensive tests): +X hours
- Wanted to demonstrate production-level thinking
- In a real 4-hour constraint, I'd scope to just client mode + tests

**Q: What was the most challenging part?**
- Inverted selection pattern (new technique for me)
- Virtualization testing (jsdom has no layout)
- Keeping selection hooks rules-of-hooks compliant
- Balancing scope (avoiding over-engineering)

**Q: How did you approach the problem?**
1. Read requirements carefully, noted edge cases
2. Quick spike: sketched component tree, data flow
3. TDD for utilities (wrote tests first)
4. Built client mode first, then cursor mode
5. Refactored shared logic into hooks
6. Added accessibility and E2E tests last

**Q: How would you handle feedback/changes from a designer?**
- CSS Modules make styling changes easy (no JS coupling)
- Component structure is flexible (can swap sub-components)
- Would pair with designer on changes
- Discuss trade-offs (e.g., custom select vs native)

**Q: How do you prioritize accessibility vs tight deadlines?**
- Semantic HTML is free (no extra time)
- ARIA labels add ~5-10% time but huge impact
- Screen reader testing takes longer (could defer some)
- Basic accessibility is table stakes, advanced features can iterate

---

## Technical Deep-Dives (If They Want to Dig)

**Q: Walk me through the render cycle when a user clicks "Select All"**

Client mode, all-scope:
1. User clicks select-all checkbox
2. `TableHeader` calls `onToggleAll()`
3. `useFileSelection` hook:
   - Checks current state (none/some/all)
   - If not all: `setSelection(Set of all downloadable indices)`
   - If all: `setSelection(new Set())`
4. State update triggers re-render
5. `ClientPaginatedTable` recalculates `isSelected` for each row
6. Only changed rows re-render (thanks to `React.memo`)
7. Selection count updates in header

Cursor mode, all-scope (inverted):
1. User clicks select-all checkbox
2. `TableHeader` calls `onToggleAll()`
3. `useInvertedSelection` hook:
   - If not all: `setMode('exclude')`, `setIds(new Set())`  ← O(1)!
   - If all: `setMode('include')`, `setIds(new Set())`
4. State update triggers re-render
5. Count calculated from mode + totalSelectableCount
6. Individual rows still checked against `ids` Set

**Q: How does cursor pagination maintain the cursor stack?**

```tsx
// useCursorPagination.ts
const [cursorStack, setCursorStack] = useState<string[]>(['']);
const [stackIndex, setStackIndex] = useState(0);

function nextPage() {
  // Use cursor from response to fetch next page
  const cursor = cursorStack[stackIndex];
  const page = await fetchPage(pageSize, cursor);
  
  // Push new cursor to stack
  if (page.nextCursor) {
    setCursorStack([...cursorStack, page.nextCursor]);
    setStackIndex(stackIndex + 1);
  }
}

function prevPage() {
  // Just decrement index and refetch from stored cursor
  setStackIndex(stackIndex - 1);
}
```

**Q: What's the TypeScript complexity of the discriminated union?**

```tsx
// FileDownloadTable.types.ts
type ClientModeProps = {
  mode: 'client';
  items: FileItem[];
  selectAllScope?: 'page' | 'all';
  onDownload?: (items: FileItem[]) => void;
};

type CursorModeProps = {
  mode: 'cursor';
  fetchPage: (pageSize: number, cursor?: string) => Promise<CursorPage>;
  resolveSelection?: (criteria: SelectionCriteria) => Promise<FileItem[]>;
  selectAllScope?: 'page' | 'all';
  onDownload?: (items: FileItem[]) => void;
};

export type FileDownloadTableProps = ClientModeProps | CursorModeProps;

// Inside component:
export function FileDownloadTable(props: FileDownloadTableProps) {
  if (props.mode === 'client') {
    // TypeScript narrows props to ClientModeProps
    return <ClientPaginatedTable {...props} />;
  }
  // TypeScript narrows props to CursorModeProps
  return <CursorPaginatedTable {...props} />;
}
```

---

## Red Flag Questions (Be Prepared)

**Q: This seems like more than 4 hours of work. Did you use AI assistance?**
*The assignment explicitly forbids AI tools. Be honest and clear:*
- "No AI tools. All code written by me from scratch."
- "I spent [X hours] total because I wanted to demonstrate production-level thinking."
- "The core requirements took ~4 hours. The extras (cursor pagination, 10K rows, E2E tests) were to show scalability thinking."
- "I can walk through any part of the code and explain decisions."

**Q: Why is the README so polished?**
- "I believe documentation is part of the product."
- "Wanted to make it easy for you to run and understand."
- "README took ~20-30 minutes to write after code was done."

**Q: Can you implement [extension] right now?**
- "Yes, let me talk through the approach first..."
- Walk through the design, then code if time allows
- Shows you think before coding

---

## How to Prepare

### Before the Assessment:

1. **Run the project fresh**
   - `rm -rf node_modules && npm install`
   - `npm test` - ensure all pass
   - `npm run test:e2e` - ensure E2E works
   - Toggle feature flags and verify both modes

2. **Practice the demo flow**
   - Basic requirements (30 seconds)
   - Select-all states (15 seconds)
   - Large dataset virtualization (30 seconds)
   - Show test output (15 seconds)

3. **Review your code**
   - Can you explain every line?
   - Why did you make each decision?
   - What would you do differently?

4. **Anticipate questions**
   - Use this doc to prepare answers
   - Practice explaining inverted selection out loud
   - Be ready to live-code an extension

5. **Know your gaps**
   - Acknowledge what's missing (aria-live, shift-click)
   - Show you understand trade-offs
   - Explain what you'd do with more time

---

## During the Assessment:

### Do:
- ✅ Think out loud (shows your process)
- ✅ Ask clarifying questions
- ✅ Acknowledge trade-offs
- ✅ Admit what you don't know
- ✅ Relate to production scenarios

### Don't:
- ❌ Memorize answers (sounds robotic)
- ❌ Oversell ("This is production-ready!" - it's not)
- ❌ Get defensive about choices
- ❌ Handwave complexity ("It just works")
- ❌ Rush through explanations

---

**Good luck! You've built something solid. Be confident, be honest, and show your thinking process.**
