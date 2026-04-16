# Status Updates Implementation Guide

This document shows how to add real-time status updates to the File Download Table.

---

## Architecture Overview

```
Server (SSE/WebSocket)
    │
    │ status update event: { id: "file123", status: "available" }
    ↓
useStatusUpdates hook
    │
    ├─→ CLIENT MODE
    │   • All data in memory
    │   • Update item in full array
    │   • React re-renders affected row only (memo)
    │
    └─→ CURSOR MODE
        • Only current page in memory
        • Update item if on current page
        • Optionally refetch for accurate counts
        • Off-page updates ignored until navigation
```

**Key Difference:** Client mode updates the full dataset, cursor mode only updates visible items.

---

## Approach 1: Server-Sent Events (Recommended for CrowdStrike)

### 1. Add SSE Service

```typescript
// src/api/fileService.ts - Add these functions

export type StatusUpdate = {
  id: string;
  status: Status;
  timestamp: string;
};

/**
 * Subscribe to real-time status updates via Server-Sent Events
 * @param onUpdate - Callback when a file status changes
 * @returns Cleanup function to close connection
 */
export function subscribeToStatusUpdates(
  onUpdate: (update: StatusUpdate) => void
): () => void {
  if (!API_URL) {
    // Mock SSE for demo purposes
    return mockStatusUpdates(onUpdate);
  }

  const eventSource = new EventSource(`${API_URL}/files/status-stream`);

  eventSource.addEventListener('status-update', (event) => {
    const update: StatusUpdate = JSON.parse(event.data);
    onUpdate(update);
  });

  eventSource.addEventListener('error', (error) => {
    console.error('SSE connection error:', error);
  });

  // Return cleanup function
  return () => eventSource.close();
}

/**
 * Mock SSE for demo - simulates files becoming available over time
 */
function mockStatusUpdates(onUpdate: (update: StatusUpdate) => void): () => void {
  const scheduledFiles = sampleFiles.filter(f => f.status === 'scheduled');
  let index = 0;

  const interval = setInterval(() => {
    if (index < scheduledFiles.length) {
      onUpdate({
        id: scheduledFiles[index].id,
        status: 'available',
        timestamp: new Date().toISOString(),
      });
      index++;
    }
  }, 10000); // Every 10 seconds a file becomes available

  return () => clearInterval(interval);
}
```

---

### 2. Create Hook for Status Updates

```typescript
// src/hooks/useStatusUpdates.ts

import { useEffect } from 'react';
import { subscribeToStatusUpdates, type StatusUpdate } from '../api/fileService';
import type { FileItem, Status } from '../components/FileDownloadTable/FileDownloadTable.types';

/**
 * Hook to handle real-time status updates
 * Updates items in place when their status changes on the server
 */
export function useStatusUpdates(
  items: FileItem[],
  onUpdate: (id: string, status: Status) => void
) {
  useEffect(() => {
    const unsubscribe = subscribeToStatusUpdates((update: StatusUpdate) => {
      // Only update if this item exists in current dataset
      const itemExists = items.some(item => item.id === update.id);
      if (itemExists) {
        onUpdate(update.id, update.status);
      }
    });

    // Cleanup on unmount
    return unsubscribe;
  }, [items, onUpdate]);
}
```

---

### 3. Integrate into ClientPaginatedTable

```typescript
// src/components/FileDownloadTable/ClientPaginatedTable.tsx

import { useRef, useState, useMemo, useCallback } from 'react';
import { useStatusUpdates } from '../../hooks/useStatusUpdates';
// ... other imports

export function ClientPaginatedTable({ items: initialItems, selectAllScope = 'all', onDownload }: ClientModeProps) {
  const scrollRef = useRef<HTMLDivElement>(null);
  const [filterQuery, setFilterQuery] = useState('');
  const { sortConfig, toggleSort } = useSorting();
  
  // NEW: Maintain items in state to allow updates
  const [items, setItems] = useState(initialItems);

  // NEW: Handle status updates
  const handleStatusUpdate = useCallback((id: string, status: Status) => {
    setItems(prev =>
      prev.map(item =>
        item.id === id ? { ...item, status } : item
      )
    );
  }, []);

  // NEW: Subscribe to real-time updates
  useStatusUpdates(items, handleStatusUpdate);

  // NEW: Sync with parent prop changes
  useEffect(() => {
    setItems(initialItems);
  }, [initialItems]);

  // Rest of component stays the same, but use `items` instead of `initialItems`
  const processedItems = useMemo(
    () => sortItems(filterItems(items, filterQuery), sortConfig),
    [items, filterQuery, sortConfig],
  );

  // ... rest of component unchanged
}
```

---

### 4. Integrate into CursorPaginatedTable

```typescript
// src/components/FileDownloadTable/CursorPaginatedTable.tsx

import { useRef, useState, useCallback } from 'react';
import { useStatusUpdates } from '../../hooks/useStatusUpdates';
// ... other imports

export function CursorPaginatedTable({
  fetchPage,
  resolveSelection,
  selectAllScope = 'all',
  onDownload,
}: CursorModeProps) {
  const scrollRef = useRef<HTMLDivElement>(null);
  const [isDownloading, setIsDownloading] = useState(false);
  const [filterQuery, setFilterQuery] = useState('');
  const { sortConfig, toggleSort } = useSorting();

  const {
    pageItems: serverPageItems,
    totalCount,
    selectableCount,
    isLoading,
    error,
    currentPage,
    pageSize,
    refetch, // NEW: Get refetch from useCursorPagination
    ...cursorPagination
  } = useCursorPagination(fetchPage, undefined, sortConfig, filterQuery);

  // NEW: Maintain page items in state to allow real-time updates
  const [pageItems, setPageItems] = useState(serverPageItems);

  // NEW: Sync with server data when page changes
  useEffect(() => {
    setPageItems(serverPageItems);
  }, [serverPageItems]);

  // NEW: Handle status updates for items on current page
  const handleStatusUpdate = useCallback((id: string, status: Status) => {
    setPageItems(prev => {
      const itemExists = prev.some(item => item.id === id);
      
      if (itemExists) {
        // Update item in current page
        return prev.map(item =>
          item.id === id ? { ...item, status } : item
        );
      }
      
      // Item not on current page - optionally trigger refetch
      // to update counts if needed
      return prev;
    });
  }, []);

  // NEW: Subscribe to real-time updates
  useStatusUpdates(pageItems, handleStatusUpdate);

  // Rest of component stays the same...
  const allScopeSelection = useInvertedSelection(pageItems, selectableCount);
  const pageScopeSelection = usePageSelection(pageItems, currentPage, pageSize);
  
  // ... rest unchanged
}
```

**Key differences from Client mode:**

1. **Limited scope**: Only current page is in memory, so updates only apply to visible items
2. **Server sync**: Must sync with `serverPageItems` when page changes
3. **Selective updates**: Check if item exists on current page before updating
4. **Optional refetch**: Could trigger `refetch()` to update server-side counts

**Alternative: Optimistic updates with refetch**

```typescript
const handleStatusUpdate = useCallback((id: string, status: Status) => {
  const itemOnCurrentPage = pageItems.some(item => item.id === id);
  
  if (itemOnCurrentPage) {
    // Optimistic update
    setPageItems(prev =>
      prev.map(item => item.id === id ? { ...item, status } : item)
    );
    
    // Refetch to sync with server (updates counts, pagination)
    // Debounce this if many updates come in rapid succession
    refetch();
  }
}, [pageItems, refetch]);
```

---

### 5. Update useCursorPagination to Expose Refetch

```typescript
// src/components/FileDownloadTable/useCursorPagination.ts

export function useCursorPagination(
  fetchPage: FetchPageFn,
  initialPageSize = 25,
  sortConfig: SortConfig | null = null,
  filterQuery = '',
) {
  // ... existing state

  // NEW: Add refetch function
  const refetch = useCallback(() => {
    setIsLoading(true);
    setError(null);
    
    const cursor = cursorStack[stackIndex];
    fetchPage(pageSize, cursor, sortConfig, filterQuery)
      .then(setData)
      .catch((err) => setError(err.message))
      .finally(() => setIsLoading(false));
  }, [fetchPage, pageSize, cursorStack, stackIndex, sortConfig, filterQuery]);

  return {
    pageItems: data.items,
    totalCount: data.totalCount,
    selectableCount: data.selectableCount,
    isLoading,
    error,
    currentPage,
    pageSize,
    refetch, // NEW: Expose refetch
    // ... rest of returns
  };
}
```

---

### 6. Comparison: Client vs Cursor Status Updates

| Aspect | Client Mode | Cursor Mode |
|--------|-------------|-------------|
| **Scope** | All items in memory | Only current page items |
| **Update strategy** | Update item in full dataset | Update item on current page only |
| **Server sync** | Not needed (all data local) | Must sync when page changes |
| **Counts** | Automatically correct | May need refetch for accurate counts |
| **Complexity** | Simple | Moderate |
| **Best for** | Small datasets (<1000 items) | Large datasets (1000+ items) |

**Recommendation:** For CrowdStrike's large security datasets, cursor mode with selective updates and periodic refetch is the right approach.

---

### 7. Update Props Interface (Optional)

```typescript
// src/components/FileDownloadTable/ClientPaginatedTable.tsx

export interface ClientModeProps {
  mode: 'client';
  items: FileItem[];
  selectAllScope?: 'page' | 'all';
  onDownload?: (items: FileItem[]) => void;
  enableRealTimeUpdates?: boolean; // NEW: Feature flag
  onStatusUpdate?: (update: StatusUpdate) => void; // NEW: Callback for parent
}

// src/components/FileDownloadTable/CursorPaginatedTable.tsx

export interface CursorModeProps {
  mode: 'cursor';
  fetchPage: FetchPageFn;
  resolveSelection?: (criteria: SelectionCriteria) => Promise<FileItem[]>;
  selectAllScope?: 'page' | 'all';
  onDownload?: (items: FileItem[]) => void;
  enableRealTimeUpdates?: boolean; // NEW: Feature flag
  onStatusUpdate?: (update: StatusUpdate) => void; // NEW: Callback for parent
}

// Then conditionally use the hook in both components:
if (enableRealTimeUpdates) {
  useStatusUpdates(pageItems, handleStatusUpdate);
}
```

---

## Approach 2: Polling (Simpler Alternative)

### Add Polling Hook

```typescript
// src/hooks/usePolling.ts

import { useEffect, useRef } from 'react';

/**
 * Hook to poll a function at a regular interval
 * @param callback - Function to call on each interval
 * @param interval - Milliseconds between calls (null to disable)
 */
export function usePolling(callback: () => void, interval: number | null) {
  const savedCallback = useRef(callback);

  useEffect(() => {
    savedCallback.current = callback;
  }, [callback]);

  useEffect(() => {
    if (interval === null) return;

    const tick = () => savedCallback.current();
    const id = setInterval(tick, interval);

    return () => clearInterval(id);
  }, [interval]);
}

// Usage in ClientPaginatedTable:
const refetch = useCallback(() => {
  // Refetch logic here - would need to add refetch prop
  if (onRefetch) onRefetch();
}, [onRefetch]);

usePolling(refetch, 30000); // Poll every 30 seconds
```

---

## Approach 3: WebSocket (Full Real-Time)

### Add WebSocket Service

```typescript
// src/api/fileWebSocket.ts

import type { Status } from '../components/FileDownloadTable/FileDownloadTable.types';

type MessageHandler = (message: any) => void;

export class FileStatusWebSocket {
  private ws: WebSocket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;
  private handlers: Set<MessageHandler> = new Set();

  constructor(private url: string) {}

  connect() {
    this.ws = new WebSocket(this.url);

    this.ws.onopen = () => {
      console.log('WebSocket connected');
      this.reconnectAttempts = 0;
    };

    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      this.handlers.forEach(handler => handler(message));
    };

    this.ws.onerror = (error) => {
      console.error('WebSocket error:', error);
    };

    this.ws.onclose = () => {
      console.log('WebSocket closed');
      this.attemptReconnect();
    };
  }

  subscribe(handler: MessageHandler) {
    this.handlers.add(handler);
    return () => this.handlers.delete(handler);
  }

  private attemptReconnect() {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      const delay = Math.min(1000 * Math.pow(2, this.reconnectAttempts), 30000);
      console.log(`Reconnecting in ${delay}ms...`);
      setTimeout(() => this.connect(), delay);
    }
  }

  disconnect() {
    if (this.ws) {
      this.ws.close();
      this.ws = null;
    }
  }
}

// Usage hook
export function useFileWebSocket(
  onStatusUpdate: (id: string, status: Status) => void
) {
  useEffect(() => {
    const ws = new FileStatusWebSocket('wss://api.example.com/files/status');
    ws.connect();

    const unsubscribe = ws.subscribe((message) => {
      if (message.type === 'status-update') {
        onStatusUpdate(message.id, message.status);
      }
    });

    return () => {
      unsubscribe();
      ws.disconnect();
    };
  }, [onStatusUpdate]);
}
```

---

## Handling Edge Cases

### 1. Selection Consistency

When status changes from 'scheduled' → 'available', the item becomes selectable:

```typescript
// Auto-deselect items that become unavailable
useEffect(() => {
  const unavailableSelected = selectedItems.filter(
    item => item.status === 'scheduled'
  );
  
  if (unavailableSelected.length > 0) {
    unavailableSelected.forEach(item => deselectItem(item.id));
  }
}, [items]);
```

### 2. Visual Feedback

Show indicator when status changes:

```typescript
// src/components/FileDownloadTable/StatusBadge.tsx

export function StatusBadge({ status, justUpdated }: Props) {
  return (
    <span className={`${styles.badge} ${justUpdated ? styles.pulse : ''}`}>
      {formatStatus(status)}
    </span>
  );
}

// Track recently updated items
const [recentlyUpdated, setRecentlyUpdated] = useState<Set<string>>(new Set());

const handleStatusUpdate = useCallback((id: string, status: Status) => {
  setItems(prev =>
    prev.map(item => item.id === id ? { ...item, status } : item)
  );
  
  // Flash the updated row
  setRecentlyUpdated(prev => new Set(prev).add(id));
  setTimeout(() => {
    setRecentlyUpdated(prev => {
      const next = new Set(prev);
      next.delete(id);
      return next;
    });
  }, 2000);
}, []);
```

### 3. Cursor Pagination Updates

For cursor mode, updates are trickier since you only have the current page:

```typescript
// Option A: Refetch current page after update
const handleStatusUpdate = useCallback((id: string, status: Status) => {
  // Check if updated item is on current page
  const onCurrentPage = currentPageItems.some(item => item.id === id);
  
  if (onCurrentPage) {
    refetchCurrentPage();
  }
}, [currentPageItems, refetchCurrentPage]);

// Option B: Update in-place but mark as potentially stale
const handleStatusUpdate = useCallback((id: string, status: Status) => {
  setCurrentPageItems(prev =>
    prev.map(item =>
      item.id === id ? { ...item, status, _stale: true } : item
    )
  );
}, []);
```

---

## Performance Considerations

### 1. Debounce Rapid Updates

```typescript
const debouncedUpdate = useMemo(
  () => debounce((id: string, status: Status) => {
    setItems(prev =>
      prev.map(item => item.id === id ? { ...item, status } : item)
    );
  }, 300),
  []
);
```

### 2. Batch Updates

```typescript
type StatusBatch = Array<{ id: string; status: Status }>;

const handleBatchUpdate = useCallback((updates: StatusBatch) => {
  const updateMap = new Map(updates.map(u => [u.id, u.status]));
  
  setItems(prev =>
    prev.map(item => {
      const newStatus = updateMap.get(item.id);
      return newStatus ? { ...item, status: newStatus } : item;
    })
  );
}, []);
```

### 3. Memoize Status Checks

```typescript
const selectableCount = useMemo(
  () => items.filter(isDownloadable).length,
  [items]
);
```

---

## Testing Status Updates

```typescript
// src/hooks/useStatusUpdates.test.ts

import { renderHook } from '@testing-library/react';
import { useStatusUpdates } from './useStatusUpdates';
import * as fileService from '../api/fileService';

describe('useStatusUpdates', () => {
  it('calls onUpdate when status changes', () => {
    const items = [{ id: '1', status: 'scheduled', ... }];
    const onUpdate = vi.fn();
    
    let triggerUpdate: (update: any) => void;
    vi.spyOn(fileService, 'subscribeToStatusUpdates').mockImplementation((cb) => {
      triggerUpdate = cb;
      return () => {};
    });

    renderHook(() => useStatusUpdates(items, onUpdate));

    triggerUpdate!({ id: '1', status: 'available' });
    
    expect(onUpdate).toHaveBeenCalledWith('1', 'available');
  });

  it('unsubscribes on unmount', () => {
    const unsubscribe = vi.fn();
    vi.spyOn(fileService, 'subscribeToStatusUpdates').mockReturnValue(unsubscribe);

    const { unmount } = renderHook(() => useStatusUpdates([], vi.fn()));
    
    unmount();
    
    expect(unsubscribe).toHaveBeenCalled();
  });
});
```

---

## Summary

| Approach | Complexity | Real-Time | Use Case |
|----------|-----------|-----------|----------|
| **Polling** | Low | No (30s+ delay) | Low-frequency updates |
| **SSE** | Medium | Yes (1-way) | Server-driven updates (recommended) |
| **WebSocket** | High | Yes (2-way) | High-frequency, bidirectional |
| **Optimistic** | Medium | Yes (UX only) | Combine with any above |

---

## Interview-Ready Talking Points

### For Client Pagination Mode
```
"In client mode, all data is in memory, so status updates are straightforward:
1. Subscribe to SSE updates
2. When an update arrives, map through the items array and update the matching ID
3. React re-renders only the affected row due to TableRow memoization

This works well for smaller datasets where you have the full list loaded."
```

### For Cursor Pagination Mode
```
"Cursor mode is more interesting because only the current page is in memory:
1. Subscribe to SSE updates for all files
2. When an update arrives, check if that item is on the current page
3. If yes, update it optimistically in local state
4. Optionally trigger a refetch to sync server-side counts

The tradeoff is: do we refetch on every update (accurate but expensive) or 
accept temporary inconsistency (efficient but counts may be stale)?

For CrowdStrike's use case, I'd lean toward debounced refetch - batch updates 
over 500ms, then sync with the server. This balances real-time UX with 
reasonable server load."
```

### Edge Cases to Mention
```
Three key edge cases to handle:

1. Selection consistency: If a user has selected a file and its status changes 
   from 'available' to 'scheduled', we should auto-deselect it and show a 
   notification.

2. Off-page updates: In cursor mode, updates for items not on the current page 
   are ignored. When the user navigates there, they get fresh data from the 
   server anyway.

3. Bulk updates: If thousands of files update at once, batch them in a 300ms 
   window and apply in a single setState to avoid UI thrashing.
```

### Connection Resilience
```
"For production, I'd add:
- Automatic reconnection with exponential backoff (1s, 2s, 4s, up to 30s)
- Visual indicator when disconnected ('Live updates paused')
- Fallback to periodic polling if SSE fails repeatedly
- Manual refresh button as a backup

The goal is graceful degradation - the UI should still work even if 
real-time updates fail."
```

---

## For CrowdStrike Interview

**When they ask:** "How would you handle status updates for this table?"

**Your Answer:**
1. ✅ Propose **SSE** as the starting point (simple, one-way, real-time)
2. ✅ Show the implementation difference between **client** and **cursor** modes
3. ✅ Explain the **edge cases** (selection consistency, off-page updates, bulk updates)
4. ✅ Discuss **resilience** (reconnection, fallback, visual feedback)
5. ✅ Scale path to **WebSocket** if bidirectional communication needed

**Key message:** "Real-time updates are critical for security data. The architecture I built supports adding this with minimal changes - the separation between client and cursor modes, the memoized TableRow, and the existing selection hooks all make it straightforward to integrate SSE or WebSocket updates."
