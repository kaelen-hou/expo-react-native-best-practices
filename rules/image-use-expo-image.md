---
title: Use expo-image Instead of React Native Image
impact: CRITICAL
impactDescription: 2-5× faster image loading
tags: image, expo-image, performance, caching
---

## Use expo-image Instead of React Native Image

**Impact: CRITICAL (2-5× faster loading)**

`expo-image` provides superior performance with disk caching, memory caching, and modern image format support.

**Incorrect (using RN Image):**

```typescript
import { Image } from 'react-native';

function Avatar({ uri }) {
  return (
    <Image
      source={{ uri }}
      style={{ width: 100, height: 100, borderRadius: 50 }}
    />
  );
}
```

**Correct (using expo-image):**

```typescript
import { Image } from 'expo-image';

function Avatar({ uri }) {
  return (
    <Image
      source={uri}
      style={{ width: 100, height: 100, borderRadius: 50 }}
      contentFit="cover"
      transition={200}
    />
  );
}
```

**With placeholder and caching:**

```typescript
import { Image } from 'expo-image';

const blurhash = '|rF?hV%2WCj[ayj[a|j[az_NaeWBj@ayfRayfQfQM{M|azj[azf6fQfQfQIpWXofj[ayj[j[fQayWCoeoeaya}j[ayfQa{oLj?j[WVj[ayayj[fQoff7telenga{j[j[ayofayayayj[fQj[ayayj[ayfjj[j[ayjuayj[';

function Avatar({ uri }) {
  return (
    <Image
      source={uri}
      placeholder={{ blurhash }}
      contentFit="cover"
      transition={300}
      cachePolicy="memory-disk"
      style={{ width: 100, height: 100, borderRadius: 50 }}
    />
  );
}
```

**Key benefits:**
- Built-in disk and memory caching
- BlurHash/ThumbHash placeholder support
- Modern formats (WebP, AVIF) support
- Smooth transitions

Reference: [Expo Image Documentation](https://docs.expo.dev/versions/latest/sdk/image/)
