---
title: Use React.memo() for Expensive Components
impact: MEDIUM
impactDescription: Prevents unnecessary re-renders
tags: rerender, memo, optimization, performance
---

## Use React.memo() for Expensive Components

**Impact: MEDIUM (prevents unnecessary re-renders)**

Wrap components that are expensive to render or receive complex props with React.memo().

**Incorrect (re-renders on every parent update):**

```typescript
function ExpensiveChart({ data }) {
  // Heavy computation and rendering
  return <View>{/* complex chart visualization */}</View>;
}

function Dashboard({ data, counter }) {
  return (
    <View>
      <Text>Counter: {counter}</Text>
      <ExpensiveChart data={data} />  {/* Re-renders when counter changes */}
    </View>
  );
}
```

**Correct (memoized component):**

```typescript
import { memo } from 'react';

const ExpensiveChart = memo(function ExpensiveChart({ data }) {
  return <View>{/* complex chart visualization */}</View>;
});

// Or with custom comparison
const ExpensiveChart = memo(
  function ExpensiveChart({ data, config }) {
    return <View>{/* complex chart visualization */}</View>;
  },
  (prevProps, nextProps) => {
    // Return true if props are equal (skip re-render)
    return (
      prevProps.data.length === nextProps.data.length &&
      prevProps.config.type === nextProps.config.type
    );
  }
);
```

**When to use memo:**
- Components that render frequently
- Components with expensive render logic
- Pure components with simple props
- List item components

**When NOT to use memo:**
- Components that always receive new props
- Very simple components (memo overhead > render cost)
- Components that need to re-render on context changes

Reference: [React.memo Documentation](https://react.dev/reference/react/memo)
