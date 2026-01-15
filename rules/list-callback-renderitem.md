---
title: Use useCallback for renderItem
impact: HIGH
impactDescription: Prevents FlatList re-render cycles
tags: list, usecallback, renderitem, performance
---

## Use useCallback for renderItem

**Impact: HIGH (prevents re-render cycles)**

Wrap `renderItem` with `useCallback` to maintain a stable reference and prevent unnecessary FlatList re-renders.

**Incorrect (renderItem recreated every render):**

```typescript
function MyList({ items }) {
  return (
    <FlatList
      data={items}
      renderItem={({ item }) => (
        <View>
          <Text>{item.title}</Text>
        </View>
      )}
    />
  );
}
```

**Correct (stable renderItem reference):**

```typescript
function MyList({ items }) {
  const renderItem = useCallback(({ item }) => (
    <View>
      <Text>{item.title}</Text>
    </View>
  ), []);

  return (
    <FlatList
      data={items}
      renderItem={renderItem}
    />
  );
}
```

**With dependencies:**

```typescript
function MyList({ items, onItemPress }) {
  const renderItem = useCallback(({ item }) => (
    <Pressable onPress={() => onItemPress(item.id)}>
      <Text>{item.title}</Text>
    </Pressable>
  ), [onItemPress]);

  return (
    <FlatList
      data={items}
      renderItem={renderItem}
    />
  );
}
```

Reference: [React Native FlatList Configuration](https://reactnative.dev/docs/optimizing-flatlist-configuration)
