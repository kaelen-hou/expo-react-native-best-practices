---
title: Configure Appropriate Cache Policies
impact: MEDIUM
impactDescription: Balance between freshness and performance
tags: image, cache, caching, policy, performance
---

## Configure Appropriate Cache Policies

**Impact: MEDIUM (reduces network requests)**

Choose the right cache policy based on how frequently your images change.

**Cache policies:**

```typescript
import { Image } from 'expo-image';

// Memory + Disk cache (default, best for most cases)
<Image source={uri} cachePolicy="memory-disk" />

// Memory only (for frequently changing images)
<Image source={uri} cachePolicy="memory" />

// Disk only (for large images, saves memory)
<Image source={uri} cachePolicy="disk" />

// No caching (for real-time images)
<Image source={uri} cachePolicy="none" />
```

**Use cases:**

```typescript
// User avatars - cache aggressively
<Image
  source={user.avatarUrl}
  cachePolicy="memory-disk"
/>

// Product images - cache on disk (many images)
<Image
  source={product.imageUrl}
  cachePolicy="disk"
/>

// Live camera feed - no cache
<Image
  source={cameraStreamUrl}
  cachePolicy="none"
/>

// Chat images - memory only (may update)
<Image
  source={message.imageUrl}
  cachePolicy="memory"
/>
```

**Clearing cache when needed:**

```typescript
import { Image } from 'expo-image';

// Clear all cached images
await Image.clearDiskCache();
await Image.clearMemoryCache();

// Force refresh a specific image
<Image
  source={{ uri: imageUrl, headers: { 'Cache-Control': 'no-cache' } }}
/>
```

Reference: [Expo Image Cache Policy](https://docs.expo.dev/versions/latest/sdk/image/#cachepolicy)
