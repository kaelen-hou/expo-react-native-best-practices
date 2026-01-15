---
title: Memoize Expensive Computations with useMemo
impact: MEDIUM
impactDescription: Avoids recalculating on every render
tags: rerender, usememo, hooks, performance
---

## Memoize Expensive Computations with useMemo

**Impact: MEDIUM (avoids unnecessary computation)**

Use useMemo to cache expensive calculations and only recompute when dependencies change.

**Incorrect (recalculates every render):**

```typescript
function ProductList({ products, searchQuery }) {
  // Expensive filtering runs on every render
  const filteredProducts = products
    .filter(p => p.name.toLowerCase().includes(searchQuery.toLowerCase()))
    .sort((a, b) => b.rating - a.rating);

  return <FlatList data={filteredProducts} renderItem={renderItem} />;
}
```

**Correct (memoized computation):**

```typescript
function ProductList({ products, searchQuery }) {
  const filteredProducts = useMemo(() => {
    return products
      .filter(p => p.name.toLowerCase().includes(searchQuery.toLowerCase()))
      .sort((a, b) => b.rating - a.rating);
  }, [products, searchQuery]);

  return <FlatList data={filteredProducts} renderItem={renderItem} />;
}
```

**Complex example with multiple memos:**

```typescript
function Analytics({ data, filters }) {
  // Memoize data transformations
  const processedData = useMemo(() => {
    return data.map(item => ({
      ...item,
      computed: expensiveComputation(item),
    }));
  }, [data]);

  // Memoize filtered results
  const filteredData = useMemo(() => {
    return processedData.filter(item => matchesFilters(item, filters));
  }, [processedData, filters]);

  // Memoize aggregations
  const summary = useMemo(() => ({
    total: filteredData.reduce((sum, item) => sum + item.value, 0),
    average: filteredData.length ? total / filteredData.length : 0,
  }), [filteredData]);

  return <AnalyticsView data={filteredData} summary={summary} />;
}
```

**When to use:**
- Filtering/sorting large arrays
- Complex calculations
- Creating derived objects from props/state

Reference: [useMemo Documentation](https://react.dev/reference/react/useMemo)
