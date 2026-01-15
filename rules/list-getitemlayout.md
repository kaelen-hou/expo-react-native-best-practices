---
title: Implement getItemLayout for FlatList
impact: CRITICAL
impactDescription: 2-3× improvement in scroll performance
tags: list, flatlist, getitemlayout, performance
---

## Implement getItemLayout for FlatList

**Impact: CRITICAL (2-3× improvement)**

When items have fixed heights, implementing `getItemLayout` allows FlatList to skip expensive measurement calculations.

**Incorrect (no getItemLayout, causes measurement on each item):**

```typescript
<FlatList
  data={items}
  renderItem={({ item }) => (
    <View style={{ height: 80 }}>
      <Text>{item.title}</Text>
    </View>
  )}
/>
```

**Correct (with getItemLayout):**

```typescript
const ITEM_HEIGHT = 80;

<FlatList
  data={items}
  renderItem={({ item }) => (
    <View style={{ height: ITEM_HEIGHT }}>
      <Text>{item.title}</Text>
    </View>
  )}
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: ITEM_HEIGHT * index,
    index,
  })}
/>
```

**For items with separators:**

```typescript
const ITEM_HEIGHT = 80;
const SEPARATOR_HEIGHT = 1;

getItemLayout={(data, index) => ({
  length: ITEM_HEIGHT + SEPARATOR_HEIGHT,
  offset: (ITEM_HEIGHT + SEPARATOR_HEIGHT) * index,
  index,
})}
```

Reference: [React Native FlatList Optimization](https://reactnative.dev/docs/optimizing-flatlist-configuration)
