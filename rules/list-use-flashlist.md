---
title: Use FlashList Instead of FlatList
impact: CRITICAL
impactDescription: 5-10× improvement in list performance
tags: list, flashlist, flatlist, performance
---

## Use FlashList Instead of FlatList

**Impact: CRITICAL (5-10× improvement)**

FlashList from Shopify is a drop-in replacement for FlatList that provides significantly better performance through cell recycling and optimized rendering.

**Incorrect (using FlatList for large lists):**

```typescript
import { FlatList } from 'react-native';

function ProductList({ products }) {
  return (
    <FlatList
      data={products}
      renderItem={({ item }) => <ProductCard product={item} />}
      keyExtractor={(item) => item.id}
    />
  );
}
```

**Correct (using FlashList):**

```typescript
import { FlashList } from '@shopify/flash-list';

function ProductList({ products }) {
  return (
    <FlashList
      data={products}
      renderItem={({ item }) => <ProductCard product={item} />}
      keyExtractor={(item) => item.id}
      estimatedItemSize={100}
    />
  );
}
```

**Key differences:**
- `estimatedItemSize` is required for optimal performance
- FlashList recycles cells like native iOS/Android lists
- Maintains 60fps even with thousands of items

Reference: [FlashList Documentation](https://shopify.github.io/flash-list/)
