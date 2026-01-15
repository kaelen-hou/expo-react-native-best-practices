---
title: Properly Structure Nested Navigators
impact: HIGH
impactDescription: Prevents navigation bugs and performance issues
tags: navigation, nested, stack, tabs, architecture
---

## Properly Structure Nested Navigators

**Impact: HIGH (prevents bugs and improves UX)**

Properly nesting navigators ensures smooth navigation and prevents common issues.

**Common patterns:**

**1. Tabs with nested stacks:**

```typescript
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';

export default function TabLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="(home)" options={{ title: 'Home' }} />
      <Tabs.Screen name="(profile)" options={{ title: 'Profile' }} />
    </Tabs>
  );
}

// app/(tabs)/(home)/_layout.tsx
import { Stack } from 'expo-router';

export default function HomeLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: 'Home' }} />
      <Stack.Screen name="details" options={{ title: 'Details' }} />
    </Stack>
  );
}
```

**2. Auth flow pattern:**

```typescript
// app/_layout.tsx
import { Stack } from 'expo-router';
import { useAuth } from '@/hooks/useAuth';

export default function RootLayout() {
  const { isAuthenticated } = useAuth();

  return (
    <Stack screenOptions={{ headerShown: false }}>
      {isAuthenticated ? (
        <Stack.Screen name="(app)" />
      ) : (
        <Stack.Screen name="(auth)" />
      )}
    </Stack>
  );
}
```

**3. Modal presentation:**

```typescript
// app/_layout.tsx
export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen
        name="modal"
        options={{
          presentation: 'modal',
          headerShown: true,
        }}
      />
    </Stack>
  );
}
```

**Best practices:**
- Keep navigator nesting shallow (max 3 levels)
- Use route groups `(groupName)` for organization
- Hide headers at parent level, customize at child level

Reference: [Expo Router Nesting Navigators](https://docs.expo.dev/router/advanced/nesting-navigators/)
