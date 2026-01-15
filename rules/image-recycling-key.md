---
title: Use recyclingKey in Recycling Lists
impact: HIGH
impactDescription: Prevents showing stale images during scroll
tags: image, recyclingkey, flashlist, performance
---

## Use recyclingKey in Recycling Lists

**Impact: HIGH (prevents visual glitches)**

When using `expo-image` in FlashList or other recycling lists, use `recyclingKey` to prevent showing the previous image while the new one loads.

**Incorrect (no recyclingKey, shows stale image):**

```typescript
import { FlashList } from '@shopify/flash-list';
import { Image } from 'expo-image';

function ProductList({ products }) {
  return (
    <FlashList
      data={products}
      renderItem={({ item }) => (
        <View>
          <Image
            source={item.imageUrl}
            style={{ width: 100, height: 100 }}
          />
          <Text>{item.name}</Text>
        </View>
      )}
      estimatedItemSize={120}
    />
  );
}
```

**Correct (with recyclingKey):**

```typescript
import { FlashList } from '@shopify/flash-list';
import { Image } from 'expo-image';

function ProductList({ products }) {
  return (
    <FlashList
      data={products}
      renderItem={({ item }) => (
        <View>
          <Image
            source={item.imageUrl}
            recyclingKey={item.id}  // Unique key for each item
            style={{ width: 100, height: 100 }}
            contentFit="cover"
          />
          <Text>{item.name}</Text>
        </View>
      )}
      estimatedItemSize={120}
    />
  );
}
```

**How it works:**
- When `recyclingKey` changes, the image resets to blank/placeholder
- Prevents showing Product A's image while Product B's image loads
- Essential for any recycling list (FlashList, RecyclerListView)

Reference: [Expo Image API - recyclingKey](https://docs.expo.dev/versions/latest/sdk/image/#recyclingkey)
