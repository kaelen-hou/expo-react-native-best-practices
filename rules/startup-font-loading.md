---
title: Load Fonts Efficiently
impact: MEDIUM
impactDescription: Prevents text flash and layout shift
tags: startup, fonts, loading, expo-font
---

## Load Fonts Efficiently

**Impact: MEDIUM (prevents FOUT - Flash of Unstyled Text)**

Load custom fonts before rendering text to prevent layout shifts and text flashing.

**Basic font loading:**

```typescript
import { useFonts } from 'expo-font';
import * as SplashScreen from 'expo-splash-screen';

SplashScreen.preventAutoHideAsync();

export default function App() {
  const [fontsLoaded] = useFonts({
    'Inter-Regular': require('./assets/fonts/Inter-Regular.ttf'),
    'Inter-Bold': require('./assets/fonts/Inter-Bold.ttf'),
  });

  useEffect(() => {
    if (fontsLoaded) {
      SplashScreen.hideAsync();
    }
  }, [fontsLoaded]);

  if (!fontsLoaded) {
    return null;
  }

  return <App />;
}
```

**Using Google Fonts:**

```bash
npx expo install @expo-google-fonts/inter expo-font
```

```typescript
import {
  useFonts,
  Inter_400Regular,
  Inter_700Bold,
} from '@expo-google-fonts/inter';

export default function App() {
  const [fontsLoaded] = useFonts({
    Inter_400Regular,
    Inter_700Bold,
  });

  // ...
}
```

**Create a typography system:**

```typescript
// theme/fonts.ts
export const fonts = {
  regular: 'Inter-Regular',
  bold: 'Inter-Bold',
};

export const typography = {
  h1: { fontFamily: fonts.bold, fontSize: 32 },
  h2: { fontFamily: fonts.bold, fontSize: 24 },
  body: { fontFamily: fonts.regular, fontSize: 16 },
  caption: { fontFamily: fonts.regular, fontSize: 12 },
};

// Usage
<Text style={typography.h1}>Heading</Text>
```

Reference: [Expo Font Documentation](https://docs.expo.dev/versions/latest/sdk/font/)
