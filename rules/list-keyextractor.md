---
title: Use Stable keyExtractor
impact: HIGH
impactDescription: Prevents item remounting on data changes
tags: list, keyextractor, performance
---

## Use Stable keyExtractor

**Impact: HIGH (prevents item remounting)**

Use a stable, unique identifier for `keyExtractor` instead of array index to prevent unnecessary item remounting when data changes.

**Incorrect (using array index):**

```typescript
<FlatList
  data={items}
  renderItem={({ item }) => <ItemComponent item={item} />}
  keyExtractor={(item, index) => index.toString()}
/>
```

**Correct (using unique ID):**

```typescript
<FlatList
  data={items}
  renderItem={({ item }) => <ItemComponent item={item} />}
  keyExtractor={(item) => item.id}
/>
```

**For composite keys:**

```typescript
<FlatList
  data={items}
  keyExtractor={(item) => `${item.type}-${item.id}`}
/>
```

**Why index is problematic:**
- Item insertion/deletion causes all subsequent items to remount
- Scroll position can jump unexpectedly
- Animation states are lost

Reference: [React Native Lists Documentation](https://reactnative.dev/docs/flatlist#keyextractor)
