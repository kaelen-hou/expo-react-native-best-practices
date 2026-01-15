---
title: Memoize List Item Components
impact: CRITICAL
impactDescription: Prevents re-renders of unchanged items
tags: list, memo, react, performance
---

## Memoize List Item Components

**Impact: CRITICAL (prevents unnecessary re-renders)**

List items should be wrapped with React.memo() to prevent re-rendering when their props haven't changed.

**Incorrect (item re-renders on every list update):**

```typescript
const ListItem = ({ title, onPress }) => (
  <Pressable onPress={onPress}>
    <Text>{title}</Text>
  </Pressable>
);

function MyList({ items }) {
  return (
    <FlatList
      data={items}
      renderItem={({ item }) => (
        <ListItem title={item.title} onPress={() => handlePress(item)} />
      )}
    />
  );
}
```

**Correct (memoized item component):**

```typescript
import { memo } from 'react';

const ListItem = memo(
  ({ title, onPress }) => (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
    </Pressable>
  ),
  (prevProps, nextProps) => {
    return prevProps.title === nextProps.title;
  }
);

function MyList({ items }) {
  const handlePress = useCallback((item) => {
    // handle press
  }, []);

  const renderItem = useCallback(({ item }) => (
    <ListItem
      title={item.title}
      onPress={() => handlePress(item)}
    />
  ), [handlePress]);

  return (
    <FlatList
      data={items}
      renderItem={renderItem}
    />
  );
}
```

Reference: [React.memo Documentation](https://react.dev/reference/react/memo)
