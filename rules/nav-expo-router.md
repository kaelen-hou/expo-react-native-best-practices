---
title: Use Expo Router for File-Based Routing
impact: HIGH
impactDescription: Automatic code splitting, deep linking support
tags: navigation, expo-router, routing, architecture
---

## Use Expo Router for File-Based Routing

**Impact: HIGH (automatic optimizations, better DX)**

Expo Router provides file-based routing with automatic code splitting, deep linking, and type safety.

**Project structure:**

```
app/
├── _layout.tsx          # Root layout
├── index.tsx            # Home screen (/)
├── (tabs)/              # Tab group
│   ├── _layout.tsx      # Tab layout
│   ├── index.tsx        # First tab
│   ├── explore.tsx      # /explore
│   └── profile.tsx      # /profile
├── [id].tsx             # Dynamic route (/123)
└── settings/
    ├── _layout.tsx      # Settings stack
    └── index.tsx        # /settings
```

**Root layout:**

```typescript
// app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen name="settings" options={{ title: 'Settings' }} />
    </Stack>
  );
}
```

**Tab layout:**

```typescript
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';

export default function TabLayout() {
  return (
    <Tabs screenOptions={{ headerShown: false }}>
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color }) => <Ionicons name="home" size={24} color={color} />,
        }}
      />
      <Tabs.Screen
        name="explore"
        options={{
          title: 'Explore',
          tabBarIcon: ({ color }) => <Ionicons name="search" size={24} color={color} />,
        }}
      />
    </Tabs>
  );
}
```

**Navigation:**

```typescript
import { Link, useRouter } from 'expo-router';

// Declarative
<Link href="/settings">Settings</Link>
<Link href={{ pathname: '/[id]', params: { id: '123' } }}>Item 123</Link>

// Imperative
const router = useRouter();
router.push('/settings');
router.replace('/login');
router.back();
```

Reference: [Expo Router Documentation](https://docs.expo.dev/router/introduction/)
