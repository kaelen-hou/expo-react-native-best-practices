---
title: Lazy Load Heavy Screens and Components
impact: HIGH
impactDescription: Faster initial load, reduced memory usage
tags: bundle, lazy-loading, react, suspense
---

## Lazy Load Heavy Screens and Components

**Impact: HIGH (faster initial load)**

Use React.lazy() and Suspense to load heavy screens only when needed.

**Incorrect (eager loading all screens):**

```typescript
import HomeScreen from './screens/HomeScreen';
import ProfileScreen from './screens/ProfileScreen';
import SettingsScreen from './screens/SettingsScreen';
import AnalyticsScreen from './screens/AnalyticsScreen';  // Heavy screen

const Stack = createNativeStackNavigator();

function App() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Home" component={HomeScreen} />
      <Stack.Screen name="Profile" component={ProfileScreen} />
      <Stack.Screen name="Settings" component={SettingsScreen} />
      <Stack.Screen name="Analytics" component={AnalyticsScreen} />
    </Stack.Navigator>
  );
}
```

**Correct (lazy loading heavy screens):**

```typescript
import { lazy, Suspense } from 'react';
import { ActivityIndicator, View } from 'react-native';

import HomeScreen from './screens/HomeScreen';  // Keep main screen eager
const ProfileScreen = lazy(() => import('./screens/ProfileScreen'));
const SettingsScreen = lazy(() => import('./screens/SettingsScreen'));
const AnalyticsScreen = lazy(() => import('./screens/AnalyticsScreen'));

function LoadingFallback() {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <ActivityIndicator size="large" />
    </View>
  );
}

function LazyScreen({ component: Component }) {
  return (
    <Suspense fallback={<LoadingFallback />}>
      <Component />
    </Suspense>
  );
}
```

**With Expo Router:**

```typescript
// app/(tabs)/analytics.tsx
import { lazy, Suspense } from 'react';

const AnalyticsContent = lazy(() => import('@/components/AnalyticsContent'));

export default function AnalyticsScreen() {
  return (
    <Suspense fallback={<LoadingIndicator />}>
      <AnalyticsContent />
    </Suspense>
  );
}
```

Reference: [React Lazy Documentation](https://react.dev/reference/react/lazy)
