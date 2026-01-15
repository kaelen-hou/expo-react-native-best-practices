---
title: Optimize Image Assets with expo-optimize
impact: CRITICAL
impactDescription: 30-70% reduction in image file size
tags: image, optimize, compression, assets
---

## Optimize Image Assets with expo-optimize

**Impact: CRITICAL (30-70% size reduction)**

Use `npx expo-optimize` to compress all image assets in your project before building.

**Run optimization:**

```bash
# Default quality (80)
npx expo-optimize

# Custom quality (90 for higher quality)
npx expo-optimize --quality 90

# Lower quality for smaller size
npx expo-optimize --quality 60
```

**What it does:**
- Compresses PNG and JPEG images
- Maintains visual quality while reducing file size
- Updates images in-place (backup first if needed)

**Best practices:**

1. Run before each production build:
```bash
npx expo-optimize && eas build --platform all
```

2. Use appropriate image sizes:
```typescript
// Bad: using a 2000x2000 image for a 100x100 avatar
<Image source={require('./huge-avatar.png')} style={{ width: 100, height: 100 }} />

// Good: use appropriately sized source images
// avatar@1x.png (100x100), avatar@2x.png (200x200), avatar@3x.png (300x300)
<Image source={require('./avatar.png')} style={{ width: 100, height: 100 }} />
```

3. Consider WebP format for smaller sizes:
```typescript
// WebP typically 25-35% smaller than JPEG
<Image source={require('./photo.webp')} />
```

Reference: [Expo Optimize Documentation](https://docs.expo.dev/eas-update/optimize-assets/)
