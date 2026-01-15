---
title: Wrap Callbacks with useCallback
impact: MEDIUM
impactDescription: Maintains stable function references
tags: rerender, usecallback, hooks, performance
---

## Wrap Callbacks with useCallback

**Impact: MEDIUM (stable function references)**

Use useCallback to maintain stable function references and prevent child component re-renders.

**Incorrect (new function reference every render):**

```typescript
function ParentComponent() {
  const [count, setCount] = useState(0);

  // New function created every render
  const handlePress = () => {
    console.log('Pressed');
  };

  return (
    <View>
      <Text>{count}</Text>
      <MemoizedButton onPress={handlePress} />  {/* Re-renders despite memo */}
    </View>
  );
}
```

**Correct (stable function reference):**

```typescript
function ParentComponent() {
  const [count, setCount] = useState(0);

  // Same function reference across renders
  const handlePress = useCallback(() => {
    console.log('Pressed');
  }, []);

  return (
    <View>
      <Text>{count}</Text>
      <MemoizedButton onPress={handlePress} />  {/* Doesn't re-render */}
    </View>
  );
}
```

**With dependencies:**

```typescript
function SearchComponent({ onSearch }) {
  const [query, setQuery] = useState('');

  const handleSubmit = useCallback(() => {
    onSearch(query);
  }, [query, onSearch]);

  const handleClear = useCallback(() => {
    setQuery('');
  }, []);

  return (
    <View>
      <TextInput value={query} onChangeText={setQuery} />
      <Button onPress={handleSubmit} title="Search" />
      <Button onPress={handleClear} title="Clear" />
    </View>
  );
}
```

**When to use:**
- Passing callbacks to memoized components
- Callbacks used as effect dependencies
- Event handlers in lists

Reference: [useCallback Documentation](https://react.dev/reference/react/useCallback)
