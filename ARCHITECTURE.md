# Architecture & Flow Diagrams

Visual reference for understanding the application structure and data flow.

---

## 1. High-Level Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                          App.tsx                             │
│  - Reads featureFlags.ts                                     │
│  - Decides which mode to use                                 │
│  - Passes props down                                         │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ props
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              FileDownloadTable.tsx                           │
│  - Discriminated union router                                │
│  - No logic, just routing based on mode prop                 │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        │ mode='client'           │ mode='cursor'
        ▼                         ▼
┌──────────────────┐      ┌──────────────────┐
│ ClientPaginated  │      │ CursorPaginated  │
│     Table        │      │     Table        │
└──────────────────┘      └──────────────────┘
```

---

## 2. Component Tree (Detailed)

```
App
│
└─── FileDownloadTable (router)
     │
     ├─── ClientPaginatedTable
     │    │
     │    ├─── State & Hooks:
     │    │    ├─── useState(filterQuery)
     │    │    ├─── useSorting() → sortConfig, toggleSort()
     │    │    ├─── useMemo(processedItems) → filter + sort
     │    │    ├─── usePagination() → currentPage, pageSize, navigation
     │    │    ├─── useMemo(pageItems) → slice for current page
     │    │    ├─── useVirtualizer() → virtualRows
     │    │    ├─── useFileSelection() → for 'all' scope
     │    │    └─── usePageSelection() → for 'page' scope
     │    │
     │    ├─── UI Components:
     │    │    ├─── TableHeader (toolbar)
     │    │    │    ├─── select-all checkbox
     │    │    │    ├─── selection count
     │    │    │    └─── download button
     │    │    │
     │    │    ├─── FilterInput (debounced text input)
     │    │    │
     │    │    ├─── <table>
     │    │    │    ├─── <thead>
     │    │    │    │    └─── SortableColumnHeader × 3
     │    │    │    │
     │    │    │    └─── <tbody>
     │    │    │         └─── TableRow[] (virtualized, memoized)
     │    │    │              └─── StatusBadge
     │    │    │
     │    │    └─── Pagination (page controls)
     │    │
     │    └─── Utils (pure functions):
     │         ├─── isDownloadable(item)
     │         ├─── formatStatus(status)
     │         ├─── filterItems(items, query)
     │         ├─── sortItems(items, sortConfig)
     │         ├─── getSelectionLabel(count)
     │         └─── buildDownloadAlert(items)
     │
     │
     └─── CursorPaginatedTable
          │
          ├─── State & Hooks:
          │    ├─── useCursorPagination() → async fetch, cursor stack
          │    ├─── useInvertedSelection() → for 'all' scope
          │    └─── usePageSelection() → for 'page' scope
          │
          ├─── UI Components: (same as client mode)
          │    ├─── TableHeader
          │    ├─── FilterInput
          │    ├─── <table> with TableRows
          │    └─── Pagination
          │
          └─── API Layer:
               ├─── fetchPage(pageSize, cursor, sort, filter)
               └─── resolveSelection(criteria)
```

---

## 3. Data Flow - Client Mode

```
┌──────────────┐
│ sampleFiles  │  (static data import)
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│   useFiles() hook    │  - Simulates fetch with 300ms delay
└──────┬───────────────┘
       │
       │ returns: { files, isLoading, error }
       ▼
┌─────────────────────────────────────────────────────────┐
│              ClientPaginatedTable                        │
│                                                          │
│  items prop (all data in memory)                        │
│         │                                                │
│         ▼                                                │
│  filterItems(items, query)                              │
│         │                                                │
│         ▼                                                │
│  sortItems(filtered, sortConfig)                        │
│         │                                                │
│         ▼                                                │
│  processedItems (memoized)                              │
│         │                                                │
│         ▼                                                │
│  usePagination(processedItems.length)                   │
│         │                                                │
│         ▼                                                │
│  pageItems = processedItems.slice(start, end)           │
│         │                                                │
│         ▼                                                │
│  useVirtualizer(pageItems)                              │
│         │                                                │
│         ▼                                                │
│  Render only visible rows (~35)                         │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Data Flow - Cursor Mode

```
┌──────────────────────────────────────────────────────────┐
│             CursorPaginatedTable                          │
│                                                           │
│  Mounts                                                   │
│    │                                                      │
│    ▼                                                      │
│  useCursorPagination()                                   │
│    │                                                      │
│    ├─── useEffect on mount                               │
│    │      │                                               │
│    │      ▼                                               │
│    │   fetchPage(pageSize, cursor=null, sort, filter)    │
│    │      │                                               │
│    │      ▼                                               │
│    │   fileService.ts                                     │
│    │      │                                               │
│    │      ├─── Mock mode: slice data, create cursor      │
│    │      └─── Real mode: fetch(`${API_URL}/files`)      │
│    │      │                                               │
│    │      ▼                                               │
│    │   returns CursorPage:                               │
│    │   { items, nextCursor, totalCount, selectableCount }│
│    │      │                                               │
│    │      ▼                                               │
│    └─── setState(currentPage, cursorStack)               │
│         │                                                 │
│         ▼                                                 │
│    Render items from current page only                   │
│    (no full dataset in memory)                           │
└───────────────────────────────────────────────────────────┘

User clicks "Next" →  fetchPage with nextCursor
User clicks "Prev" →  use cursorStack[index-1], refetch
User changes filter → reset cursor stack, refetch from start
```

---

## 5. Selection State Management

### Client Mode - All Scope (useFileSelection)

```
State: Set<number>  (indices of selected items in full array)

┌─────────────────────────────────────────────────────────┐
│  processedItems = [item0, item1, item2, ..., item9999]  │
│                                                          │
│  selection = Set([0, 2, 5, 100])  ← tracks indices      │
└─────────────────────────────────────────────────────────┘

Toggle item at index 7:
  ├─── if (selection.has(7)) → selection.delete(7)
  └─── else → selection.add(7)

Select All:
  └─── selection = Set([0, 2, 4, 6, ...]) ← all downloadable indices

Deselect All:
  └─── selection = new Set()

Get selected items:
  └─── [...selection].map(idx => processedItems[idx])
```

### Cursor Mode - All Scope (useInvertedSelection)

```
State: 
  - mode: 'include' | 'exclude'
  - ids: Set<string>
  - totalSelectableCount: number

┌──────────────────────────────────────────────────────────┐
│  Current page: [item0, item1, item2, ..., item49]        │
│  Total selectable: 5000                                   │
│                                                           │
│  Case 1: Include Mode (default)                          │
│  ├─ mode: 'include'                                      │
│  ├─ ids: Set(['f1', 'f3', 'f5'])                         │
│  └─ meaning: ONLY these 3 items are selected             │
│                                                           │
│  Case 2: Exclude Mode (after "Select All")               │
│  ├─ mode: 'exclude'                                      │
│  ├─ ids: Set(['f10', 'f23'])                             │
│  └─ meaning: All 5000 EXCEPT these 2 are selected        │
└──────────────────────────────────────────────────────────┘

Toggle item 'f1':
  ├─── if mode='include':
  │    ├─ if (ids.has('f1')) → ids.delete('f1')
  │    └─ else → ids.add('f1')
  └─── if mode='exclude':
       ├─ if (ids.has('f1')) → ids.delete('f1')  (un-exclude)
       └─ else → ids.add('f1')  (exclude it)

Select All:
  └─── mode = 'exclude', ids = new Set()  ← O(1)!

Deselect All:
  └─── mode = 'include', ids = new Set()

Calculate count:
  ├─── if mode='include': return ids.size
  └─── if mode='exclude': return totalSelectableCount - ids.size

Download:
  └─── resolveSelection({ mode, ids: [...ids] })
       Server resolves to actual FileItem[]
```

### Page Scope (usePageSelection)

```
State: Set<string>  (IDs of selected items on current page only)

┌─────────────────────────────────────────────────────────┐
│  Page 1: [item0, item1, ..., item49]                    │
│  selection = Set(['f1', 'f3', 'f5'])                     │
└─────────────────────────────────────────────────────────┘

User navigates to Page 2:
  └─── useEffect([currentPage]) → setSelection(new Set())

Select All (page scope):
  └─── selection = Set([all downloadable IDs on current page])

This mode doesn't need server resolution - we have the full page.
```

---

## 6. Selection Flow - User Actions

### Scenario: User Clicks Individual Checkbox

```
User clicks checkbox for "netsh.exe"
          │
          ▼
    onChange handler fires
          │
          ▼
    TableRow.onToggle()
          │
          ▼
┌─────────┴──────────┐
│                    │
│ Client Mode:       │ Cursor Mode:
│ toggleItem(index)  │ toggleItem(id)
│     │              │     │
│     ▼              │     ▼
│ useFileSelection   │ useInvertedSelection
│     │              │     │
│     ├─ Add/remove  │     ├─ Add/remove ID from set
│     │  index       │     └─ Possibly flip mode
│     └─ Update Set  │
│                    │
└─────────┬──────────┘
          │
          ▼
    setState triggers re-render
          │
          ▼
    Only affected row re-renders (React.memo)
          │
          ▼
    Selection count updates in header
```

### Scenario: User Clicks "Select All"

```
User clicks select-all checkbox
          │
          ▼
    TableHeader.onToggleAll()
          │
          ▼
    Check current selectAllState
          │
          ├─── 'none' or 'indeterminate'
          │        │
          │        ▼
          │    Select all downloadable items
          │
          └─── 'all'
                   │
                   ▼
               Deselect all
          │
          ▼
┌─────────┴────────────────────────────────────┐
│                                               │
│ Client + All Scope:                           │
│   selection = Set([all downloadable indices]) │
│                                               │
│ Cursor + All Scope:                           │
│   mode = 'exclude'                            │
│   ids = new Set()  ← O(1)!                    │
│                                               │
│ Page Scope:                                   │
│   selection = Set([IDs on current page])     │
│                                               │
└───────────────┬───────────────────────────────┘
                │
                ▼
    All visible rows update (re-render)
                │
                ▼
    Selection count shows total
```

### Scenario: User Clicks "Download Selected"

```
User clicks "Download Selected" button
          │
          ▼
    handleDownload()
          │
          ▼
┌─────────┴──────────────────────────────────┐
│                                             │
│ Client Mode:                                │
│   selectedItems already in memory          │
│   (mapped from indices/IDs)                │
│        │                                    │
│        ▼                                    │
│   buildDownloadAlert(selectedItems)        │
│        │                                    │
│        └─────────┐                          │
│                  │                          │
│ Cursor Mode (all scope):                   │
│   Must resolve selection from server       │
│        │                                    │
│        ▼                                    │
│   resolveSelection({ mode, ids })          │
│        │                                    │
│        ▼                                    │
│   Server returns FileItem[]                │
│        │                                    │
│        ▼                                    │
│   buildDownloadAlert(resolvedItems)        │
│        │                                    │
│        └─────────┐                          │
│                  │                          │
│ Cursor Mode (page scope):                  │
│   selectedItems already in memory          │
│   (current page only)                      │
│        │                                    │
│        ▼                                    │
│   buildDownloadAlert(selectedItems)        │
│        │                                    │
└──────────┴──────────────────────────────────┘
          │
          ▼
    window.alert(downloadMessage)
    or
    onDownload callback with items
```

---

## 7. Pagination Logic

### Client Mode Pagination (usePagination)

```
Input: totalItems = 10000

State:
  - currentPage = 1
  - pageSize = 50

Calculations (all in memory):
  ├─── totalPages = Math.ceil(10000 / 50) = 200
  ├─── startIndex = (1 - 1) * 50 = 0
  ├─── endIndex = startIndex + 50 = 50
  └─── pageItems = processedItems.slice(0, 50)

Navigation:
  ├─── nextPage() → currentPage = 2, re-slice
  ├─── prevPage() → currentPage = 0, re-slice
  ├─── goToPage(n) → currentPage = n, re-slice
  └─── setPageSize(100) → currentPage = 1, re-slice

All data stays in memory, just showing different slice.
```

### Cursor Mode Pagination (useCursorPagination)

```
State:
  - currentPage = { items, nextCursor, totalCount }
  - cursorStack = ['', 'cursor1', 'cursor2', ...]
  - stackIndex = 2
  - isLoading = false

Initial Load:
  fetchPage(50, undefined)
    └─── Server returns: { items: [...], nextCursor: 'abc123' }
         cursorStack = ['', 'abc123']
         stackIndex = 1

Next Page:
  ├─── cursor = cursorStack[1] = 'abc123'
  ├─── fetchPage(50, 'abc123')
  │      └─── returns: { items: [...], nextCursor: 'xyz789' }
  └─── cursorStack = ['', 'abc123', 'xyz789']
       stackIndex = 2

Previous Page:
  ├─── stackIndex = 1
  ├─── cursor = cursorStack[1] = 'abc123'
  └─── fetchPage(50, 'abc123')
       Re-fetches same page (cursors are opaque, can't go backwards)

Change Page Size:
  └─── Reset everything:
       cursorStack = ['']
       stackIndex = 0
       fetchPage(newSize, undefined)

Only current page in memory at any time!
```

---

## 8. Discriminated Union Type Flow

```
User calls component:
<FileDownloadTable mode="client" items={files} />
          │
          ▼
TypeScript checks props:
          │
          ├─── mode = 'client'
          │    └─── TypeScript narrows to ClientModeProps
          │         ├─ items: FileItem[] ✓ required
          │         ├─ selectAllScope?: optional
          │         └─ onDownload?: optional
          │
          ▼
FileDownloadTable.tsx router:
if (props.mode === 'client') {
  return <ClientPaginatedTable {...props} />
          │
          └─── props are type-safe ClientModeProps

───────────────────────────────────────────────────

User calls component:
<FileDownloadTable mode="cursor" fetchPage={fn} />
          │
          ▼
TypeScript checks props:
          │
          ├─── mode = 'cursor'
          │    └─── TypeScript narrows to CursorModeProps
          │         ├─ fetchPage: Function ✓ required
          │         ├─ resolveSelection?: optional
          │         ├─ selectAllScope?: optional
          │         └─ onDownload?: optional
          │
          ▼
FileDownloadTable.tsx router:
return <CursorPaginatedTable {...props} />
          │
          └─── props are type-safe CursorModeProps

───────────────────────────────────────────────────

Compile-time error example:
<FileDownloadTable mode="cursor" items={files} />
                                  ^^^^^^^^^^^^
          ❌ TypeScript Error:
          Property 'items' does not exist on type 'CursorModeProps'
```

---

## 9. Virtualization Flow

```
Container: 600px tall
Row height: 41px
Overscan: 20 rows

┌────────────────────────────────────┐
│  Scroll Container (600px)          │  ← Viewport
│                                    │
│  ┌──────────────────────────────┐ │
│  │ Rendered Row 0  (translateY: 0)│ │
│  │ Rendered Row 1  (translateY: 41px)│
│  │ Rendered Row 2  (translateY: 82px)│
│  │ ...                            │ │
│  │ Rendered Row 34 (translateY: 1394px)│
│  └──────────────────────────────┘ │
│                                    │
│  [Virtual space for rows 35-9999] │  ← Not in DOM
│  (empty div, absolute positioned) │
│                                    │
└────────────────────────────────────┘

useVirtualizer calculations:
  ├─── Visible rows: 600 / 41 ≈ 15
  ├─── With overscan: 15 + 20 = 35 rows
  └─── Only these 35 are in DOM

User scrolls down:
  ├─── virtualizer detects scroll position
  ├─── Calculates new visible range: rows 50-85
  ├─── React re-renders with new set of 35 rows
  └─── Old rows are unmounted, new ones mounted

Performance:
  ├─── DOM nodes: ~35 (constant, not 10,000)
  ├─── Memory: O(1) relative to dataset size
  └─── Smooth 60fps scrolling
```

---

## 10. Feature Flag Configuration Flow

```
┌──────────────────────────────┐
│  src/config/featureFlags.ts  │
│                               │
│  export const featureFlags = {│
│    useCursorPagination: false,│
│    selectAllScope: 'all',     │
│    useLargeDataset: false     │
│  }                            │
└───────────────┬──────────────┘
                │
                │ import
                ▼
┌──────────────────────────────────────────────┐
│              App.tsx                          │
│                                               │
│  if (featureFlags.useCursorPagination) {     │
│    return <FileDownloadTable mode="cursor">  │
│  }                                            │
│  return <FileDownloadTable mode="client">    │
│                                               │
│  selectAllScope={featureFlags.selectAllScope}│
└───────────────────────────────────────────────┘
                │
                │ props down
                ▼
┌──────────────────────────────────────────────┐
│       FileDownloadTable                       │
│  Component never imports featureFlags        │
│  Config comes via props only                 │
└──────────────────────────────────────────────┘

Why this pattern?
  ├─ Component is reusable (no hard dependencies)
  ├─ Easy to test (pass different props)
  ├─ Config can come from anywhere (env vars, API, etc.)
  └─ Clear separation: App = composition, Component = presentation
```

---

## 11. Test Architecture

```
┌────────────────────────────────────────────────────────┐
│                    Test Suites                          │
└────────────────────────────────────────────────────────┘

Integration Tests (FileDownloadTable.test.tsx)
  │
  ├─── Shared tests via describe.each(['client', 'cursor'])
  │    ├─ Renders all items ✓
  │    ├─ Select-all states ✓
  │    ├─ Download button behavior ✓
  │    └─ Disabled checkboxes ✓
  │
  ├─── Client-only tests
  │    ├─ Alert with correct content ✓
  │    └─ Custom onDownload callback ✓
  │
  └─── Cursor-only tests
       ├─ Loading state ✓
       ├─ Error state ✓
       └─ resolveSelection called correctly ✓

Unit Tests (Hooks)
  │
  ├─── useFileSelection.test.ts
  │    └─ renderHook, act(), assert state changes
  │
  ├─── useInvertedSelection.test.ts
  │    └─ Test mode flipping, count calculations
  │
  ├─── usePageSelection.test.ts
  │    └─ Test page-change clearing
  │
  └─── usePagination.test.ts
       └─ Test page math, boundaries

Utility Tests (FileDownloadTable.utils.test.ts)
  │
  └─── Pure function tests (no React)
       ├─ isDownloadable() ✓
       ├─ formatStatus() ✓
       ├─ getSelectionLabel() ✓
       ├─ buildDownloadAlert() ✓
       ├─ filterItems() ✓
       └─ sortItems() ✓

E2E Tests (Playwright)
  │
  └─── Real browser, full user flows
       ├─ Table rendering ✓
       ├─ Pagination navigation ✓
       ├─ Selection across pages ✓
       ├─ Download alert ✓
       ├─ Sorting ✓
       ├─ Filtering ✓
       └─ Accessibility checks ✓
```

---

## 12. Quick Reference - When to Use What

```
┌───────────────────────────────────────────────────────────┐
│                  Decision Matrix                           │
└───────────────────────────────────────────────────────────┘

Data Size:
  ├─ < 1,000 items        → Client mode, no virtualization
  ├─ 1,000 - 10,000       → Client mode + virtualization
  └─ > 10,000             → Cursor mode (server pagination)

Select-All Scope:
  ├─ User wants page-only → selectAllScope='page'
  └─ User wants all pages → selectAllScope='all'

Selection Strategy:
  ├─ Client + all scope   → useFileSelection (index-based)
  ├─ Cursor + all scope   → useInvertedSelection (O(1) select-all)
  └─ Either + page scope  → usePageSelection (clears on nav)

When to Use Each Hook:
  ├─ useFileSelection     → Full array in memory, need indices
  ├─ useInvertedSelection → Cursor pagination, need O(1) select-all
  └─ usePageSelection     → Selection shouldn't persist across pages
```

---

## 13. Performance Optimization Points

```
┌────────────────────────────────────────────────────────┐
│            Where Performance Matters                    │
└────────────────────────────────────────────────────────┘

1. Virtualization
   └─ Only render visible rows (35 vs 10,000)

2. React.memo on TableRow
   └─ Prevent re-renders of unchanged rows

3. useMemo for processedItems
   └─ Avoid re-filtering/sorting on every render

4. useCallback for handlers
   └─ Stable references for memoized children

5. Inverted selection (cursor mode)
   └─ O(1) select-all instead of O(n)

6. Debounced filter input
   └─ Prevent API spam on every keystroke

7. Selection hooks call order
   └─ Both hooks always called (rules-of-hooks)
   └─ Pick active one based on prop
```

---

## 14. State Update Flow Example

```
User types "smss" in filter input (cursor mode)
          │
          ▼
    onChange fires immediately
          │
          ▼
    Debouncer waits 300ms
          │
          ▼
    setFilterQuery('smss')
          │
          ▼
    useEffect([filterQuery]) detects change
          │
          ▼
    clearSelection() (to avoid stale selections)
          │
          ▼
    resetCursorStack()
          │
          ▼
    fetchPage(pageSize, null, sort, 'smss')
          │
          ▼
    API applies filter server-side
          │
          ▼
    Returns: { items: [...filtered], nextCursor, totalCount }
          │
          ▼
    setState(currentPage, cursorStack)
          │
          ▼
    Component re-renders with filtered results
          │
          ▼
    Virtualizer recalculates visible rows
          │
          ▼
    User sees filtered table
```

---

## Summary: How It All Connects

```
User Interaction
      │
      ▼
Event Handler (onChange, onClick)
      │
      ▼
Hook Updates State (useState, custom hooks)
      │
      ▼
React Re-renders
      │
      ├─── useMemo recalculates derived state
      ├─── useEffect triggers side effects (API calls)
      └─── Child components check if props changed
      │
      ▼
Virtualized Rendering (only visible rows)
      │
      ▼
DOM Updated (minimal diff)
      │
      ▼
User Sees Result
```

**Key Principles:**
1. **Single source of truth** - State lives in one place
2. **Unidirectional data flow** - Props down, callbacks up
3. **Separation of concerns** - Presentation vs logic
4. **Pure functions** - No side effects in utils
5. **Type safety** - Discriminated unions prevent bugs
6. **Performance** - Memo, virtualization, O(1) operations

---

This architecture supports:
- ✅ Scalability (client → cursor as data grows)
- ✅ Testability (hooks, utils, components isolated)
- ✅ Reusability (props-based config, no hard dependencies)
- ✅ Maintainability (clear separation, typed interfaces)
- ✅ Performance (virtualization, memo, inverted selection)
