---
title: Set Image Priority for Loading Order
impact: MEDIUM
impactDescription: Ensures critical images load first
tags: image, priority, loading, performance
---

## Set Image Priority for Loading Order

**Impact: MEDIUM (improves perceived performance)**

Use the `priority` prop to control which images load first when multiple images are queued.

**Default behavior (normal priority):**

```typescript
<Image source={uri} />  // priority defaults to 'normal'
```

**High priority for above-the-fold images:**

```typescript
function HeroSection({ imageUri }) {
  return (
    <Image
      source={imageUri}
      priority="high"  // Load this first
      style={{ width: '100%', height: 300 }}
    />
  );
}
```

**Low priority for below-the-fold or secondary images:**

```typescript
function ThumbnailGallery({ images }) {
  return (
    <View style={styles.gallery}>
      {images.map((uri, index) => (
        <Image
          key={index}
          source={uri}
          priority={index < 4 ? 'normal' : 'low'}  // First 4 normal, rest low
          style={styles.thumbnail}
        />
      ))}
    </View>
  );
}
```

**Priority levels:**
- `high` - Critical images that should load immediately
- `normal` - Default priority (most images)
- `low` - Images that can wait (off-screen, lazy-loaded)

Reference: [Expo Image Priority](https://docs.expo.dev/versions/latest/sdk/image/#priority)
