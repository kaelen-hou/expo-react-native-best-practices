---
title: Keep Splash Screen Until Assets Ready
impact: MEDIUM
impactDescription: Prevents white flash on app start
tags: startup, splash-screen, loading, ux
---

## Keep Splash Screen Until Assets Ready

**Impact: MEDIUM (prevents white flash)**

Use expo-splash-screen to keep the splash screen visible until all critical assets are loaded.

**Installation:**

```bash
npx expo install expo-splash-screen
```

**Implementation:**

```typescript
// app/_layout.tsx
import { useEffect, useState, useCallback } from 'react';
import { View } from 'react-native';
import * as SplashScreen from 'expo-splash-screen';
import * as Font from 'expo-font';
import { Stack } from 'expo-router';

// Prevent auto-hiding
SplashScreen.preventAutoHideAsync();

export default function RootLayout() {
  const [appIsReady, setAppIsReady] = useState(false);

  useEffect(() => {
    async function prepare() {
      try {
        // Load fonts
        await Font.loadAsync({
          'Inter-Regular': require('../assets/fonts/Inter-Regular.ttf'),
          'Inter-Bold': require('../assets/fonts/Inter-Bold.ttf'),
        });

        // Load other critical resources
        // await fetchInitialData();
        // await prefetchImages();
      } catch (e) {
        console.warn(e);
      } finally {
        setAppIsReady(true);
      }
    }

    prepare();
  }, []);

  const onLayoutRootView = useCallback(async () => {
    if (appIsReady) {
      await SplashScreen.hideAsync();
    }
  }, [appIsReady]);

  if (!appIsReady) {
    return null;
  }

  return (
    <View style={{ flex: 1 }} onLayout={onLayoutRootView}>
      <Stack />
    </View>
  );
}
```

**Best practices:**
- Keep loading time under 3 seconds
- Show meaningful loading progress for longer waits
- Preload only critical assets

Reference: [Expo Splash Screen](https://docs.expo.dev/versions/latest/sdk/splash-screen/)
