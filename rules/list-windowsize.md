---
title: Adjust windowSize for Memory/Rendering Balance
impact: MEDIUM
impactDescription: Trade-off between memory usage and scroll smoothness
tags: list, windowsize, memory, performance
---

## Adjust windowSize for Memory/Rendering Balance

**Impact: MEDIUM (memory vs rendering trade-off)**

`windowSize` controls how many items are rendered outside the visible area. Lower values reduce memory but may cause blank areas during fast scrolling.

**Default behavior:**

```typescript
// Default windowSize is 21 (10 screens above + current + 10 screens below)
<FlatList data={items} renderItem={renderItem} />
```

**Memory-optimized (for very long lists):**

```typescript
<FlatList
  data={items}
  renderItem={renderItem}
  windowSize={5}  // 2 screens above + current + 2 screens below
  maxToRenderPerBatch={5}
  updateCellsBatchingPeriod={50}
/>
```

**Scroll-optimized (for fast scrolling):**

```typescript
<FlatList
  data={items}
  renderItem={renderItem}
  windowSize={21}  // More items pre-rendered
  initialNumToRender={15}
  maxToRenderPerBatch={10}
/>
```

**Key properties:**
- `windowSize` - Number of viewport heights to render
- `initialNumToRender` - Items rendered on initial mount
- `maxToRenderPerBatch` - Items per render batch
- `updateCellsBatchingPeriod` - Delay between batch renders

Reference: [FlatList VirtualizedList Props](https://reactnative.dev/docs/virtualizedlist)
