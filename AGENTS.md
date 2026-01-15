# Expo React Native Best Practices

> Comprehensive performance optimization guide for Expo and React Native applications.
> Contains 26 rules across 8 categories, prioritized by impact.

## Table of Contents

1. [List Rendering (CRITICAL)](#1-list-rendering-critical)
2. [Image Optimization (CRITICAL)](#2-image-optimization-critical)
3. [Bundle Size (HIGH)](#3-bundle-size-high)
4. [Navigation (HIGH)](#4-navigation-high)
5. [Re-render Optimization (MEDIUM)](#5-re-render-optimization-medium)
6. [Startup Performance (MEDIUM)](#6-startup-performance-medium)
7. [Memory Management (MEDIUM)](#7-memory-management-medium)
8. [Native Modules (LOW-MEDIUM)](#8-native-modules-low-medium)

---

## 1. List Rendering (CRITICAL)

### list-use-flashlist: Use FlashList Instead of FlatList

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

---

### list-getitemlayout: Implement getItemLayout for FlatList

**Impact: CRITICAL (2-3× improvement)**

When items have fixed heights, implementing `getItemLayout` allows FlatList to skip expensive measurement calculations.

**Incorrect:**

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

**Correct:**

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

---

### list-memo-items: Memoize List Item Components

**Impact: CRITICAL (prevents unnecessary re-renders)**

List items should be wrapped with React.memo() to prevent re-rendering when their props haven't changed.

```typescript
import { memo } from 'react';

const ListItem = memo(
  ({ title, onPress }) => (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
    </Pressable>
  ),
  (prevProps, nextProps) => prevProps.title === nextProps.title
);
```

---

### list-callback-renderitem: Use useCallback for renderItem

**Impact: HIGH (prevents re-render cycles)**

```typescript
function MyList({ items }) {
  const renderItem = useCallback(({ item }) => (
    <View>
      <Text>{item.title}</Text>
    </View>
  ), []);

  return <FlatList data={items} renderItem={renderItem} />;
}
```

---

### list-keyextractor: Use Stable keyExtractor

**Impact: HIGH (prevents item remounting)**

```typescript
// Incorrect
keyExtractor={(item, index) => index.toString()}

// Correct
keyExtractor={(item) => item.id}
```

---

### list-windowsize: Adjust windowSize for Memory/Rendering Balance

**Impact: MEDIUM**

```typescript
<FlatList
  data={items}
  windowSize={5}  // Lower = less memory, may show blanks
  maxToRenderPerBatch={5}
  updateCellsBatchingPeriod={50}
/>
```

---

## 2. Image Optimization (CRITICAL)

### image-use-expo-image: Use expo-image Instead of RN Image

**Impact: CRITICAL (2-5× faster loading)**

```typescript
import { Image } from 'expo-image';

<Image
  source={uri}
  placeholder={{ blurhash }}
  contentFit="cover"
  transition={300}
  cachePolicy="memory-disk"
/>
```

---

### image-optimize-assets: Optimize with expo-optimize

**Impact: CRITICAL (30-70% size reduction)**

```bash
npx expo-optimize
npx expo-optimize --quality 90
```

---

### image-recycling-key: Use recyclingKey in Recycling Lists

**Impact: HIGH (prevents visual glitches)**

```typescript
<Image
  source={item.imageUrl}
  recyclingKey={item.id}
  style={{ width: 100, height: 100 }}
/>
```

---

### image-priority: Set Image Priority

**Impact: MEDIUM**

```typescript
<Image source={heroImage} priority="high" />
<Image source={thumbnail} priority="low" />
```

---

### image-placeholder: Use BlurHash/ThumbHash Placeholders

**Impact: MEDIUM**

```typescript
const blurhash = 'LGF5]+Yk^6#M@-5c,1J5@[or[Q6.';

<Image
  source={uri}
  placeholder={{ blurhash }}
  transition={300}
/>
```

---

### image-cache-policy: Configure Cache Policies

**Impact: MEDIUM**

```typescript
// Options: "memory-disk" (default), "memory", "disk", "none"
<Image source={uri} cachePolicy="memory-disk" />
```

---

## 3. Bundle Size (HIGH)

### bundle-tree-shaking: Enable Tree Shaking

**Impact: HIGH (10-30% reduction)**

```json
{
  "expo": {
    "experiments": {
      "treeShaking": true
    }
  }
}
```

---

### bundle-direct-imports: Import Directly, Avoid Barrel Files

**Impact: HIGH**

```typescript
// Incorrect
import { Button } from '@/components';

// Correct
import { Button } from '@/components/Button';
```

---

### bundle-lazy-load: Lazy Load Heavy Screens

**Impact: HIGH**

```typescript
import { lazy, Suspense } from 'react';

const AnalyticsScreen = lazy(() => import('./screens/AnalyticsScreen'));

<Suspense fallback={<Loading />}>
  <AnalyticsScreen />
</Suspense>
```

---

## 4. Navigation (HIGH)

### nav-expo-router: Use Expo Router

**Impact: HIGH**

```typescript
// app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
    </Stack>
  );
}
```

---

### nav-lazy-screens: Lazy Load Screens

**Impact: MEDIUM**

```typescript
const ProfileScreen = lazy(() => import('./screens/ProfileScreen'));
```

---

### nav-nested-navigators: Properly Structure Nested Navigators

**Impact: HIGH**

```typescript
// app/(tabs)/_layout.tsx
export default function TabLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="(home)" />
      <Tabs.Screen name="(profile)" />
    </Tabs>
  );
}
```

---

## 5. Re-render Optimization (MEDIUM)

### rerender-memo: Use React.memo()

```typescript
const ExpensiveChart = memo(function ExpensiveChart({ data }) {
  return <View>{/* chart */}</View>;
});
```

---

### rerender-usecallback: Wrap Callbacks

```typescript
const handlePress = useCallback(() => {
  console.log('Pressed');
}, []);
```

---

### rerender-usememo: Memoize Computations

```typescript
const filteredData = useMemo(() => {
  return data.filter(item => item.active).sort((a, b) => b.date - a.date);
}, [data]);
```

---

## 6. Startup Performance (MEDIUM)

### startup-splash-screen: Keep Splash Until Ready

```typescript
import * as SplashScreen from 'expo-splash-screen';

SplashScreen.preventAutoHideAsync();

// After loading...
await SplashScreen.hideAsync();
```

---

### startup-font-loading: Load Fonts Efficiently

```typescript
const [fontsLoaded] = useFonts({
  'Inter-Regular': require('./assets/fonts/Inter-Regular.ttf'),
});
```

---

## 7. Memory Management (MEDIUM)

### memory-cleanup-effects: Clean Up Effects

```typescript
useEffect(() => {
  const subscription = someService.subscribe(handler);

  return () => subscription.unsubscribe();  // Cleanup!
}, []);
```

---

## 8. Native Modules (LOW-MEDIUM)

### native-hermes: Use Hermes Engine

**Impact: HIGH (2x faster startup)**

```json
{
  "expo": {
    "jsEngine": "hermes"
  }
}
```

---

### native-worklets: Use Reanimated Worklets

```typescript
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';

const offset = useSharedValue(0);

const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ translateX: offset.value }],
}));
```

---

## References

- [Expo Documentation](https://docs.expo.dev)
- [React Native Performance](https://reactnative.dev/docs/performance)
- [FlashList](https://shopify.github.io/flash-list/)
- [Expo Image](https://docs.expo.dev/versions/latest/sdk/image/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/)
- [Hermes Engine](https://hermesengine.dev/)
