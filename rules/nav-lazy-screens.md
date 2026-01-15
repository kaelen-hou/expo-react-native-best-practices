---
title: Lazy Load Screens Not Immediately Needed
impact: MEDIUM
impactDescription: Faster initial app load
tags: navigation, lazy-loading, screens, performance
---

## Lazy Load Screens Not Immediately Needed

**Impact: MEDIUM (faster initial load)**

Defer loading screens that users won't see immediately to speed up app startup.

**With React Navigation:**

```typescript
import { lazy, Suspense } from 'react';

// Eager load main screens
import HomeScreen from './screens/HomeScreen';

// Lazy load secondary screens
const ProfileScreen = lazy(() => import('./screens/ProfileScreen'));
const SettingsScreen = lazy(() => import('./screens/SettingsScreen'));
const OnboardingScreen = lazy(() => import('./screens/OnboardingScreen'));

function withSuspense(Component) {
  return (props) => (
    <Suspense fallback={<ScreenLoader />}>
      <Component {...props} />
    </Suspense>
  );
}

const Stack = createNativeStackNavigator();

export default function App() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Home" component={HomeScreen} />
      <Stack.Screen name="Profile" component={withSuspense(ProfileScreen)} />
      <Stack.Screen name="Settings" component={withSuspense(SettingsScreen)} />
    </Stack.Navigator>
  );
}
```

**With Expo Router (automatic lazy loading):**

Expo Router automatically lazy loads route components. To optimize further:

```typescript
// app/settings/index.tsx
import { lazy, Suspense } from 'react';
import { View, ActivityIndicator } from 'react-native';

// Lazy load heavy content
const HeavySettingsContent = lazy(() => import('@/components/HeavySettingsContent'));

export default function SettingsScreen() {
  return (
    <View style={{ flex: 1 }}>
      <Suspense fallback={<ActivityIndicator />}>
        <HeavySettingsContent />
      </Suspense>
    </View>
  );
}
```

Reference: [React Navigation Lazy Loading](https://reactnavigation.org/docs/lazy-loading/)
