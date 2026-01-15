---
title: Use BlurHash/ThumbHash Placeholders
impact: MEDIUM
impactDescription: Improves perceived loading speed
tags: image, blurhash, thumbhash, placeholder, ux
---

## Use BlurHash/ThumbHash Placeholders

**Impact: MEDIUM (improves perceived performance)**

Show a blurred preview while the full image loads to improve perceived loading speed and prevent layout shift.

**Without placeholder (jarring load):**

```typescript
<Image source={uri} style={{ width: 200, height: 200 }} />
```

**With BlurHash placeholder:**

```typescript
const blurhash = 'LGF5]+Yk^6#M@-5c,1J5@[or[Q6.';

<Image
  source={uri}
  placeholder={{ blurhash }}
  transition={300}
  style={{ width: 200, height: 200 }}
/>
```

**With ThumbHash placeholder (better color accuracy):**

```typescript
const thumbhash = '1QcSHQRnh493V4dIh4eXh1h4kJUI';

<Image
  source={uri}
  placeholder={{ thumbhash }}
  transition={300}
  style={{ width: 200, height: 200 }}
/>
```

**Generating BlurHash on backend:**

```javascript
// Node.js example
import { encode } from 'blurhash';
import sharp from 'sharp';

async function generateBlurhash(imagePath) {
  const { data, info } = await sharp(imagePath)
    .raw()
    .ensureAlpha()
    .resize(32, 32, { fit: 'inside' })
    .toBuffer({ resolveWithObject: true });

  return encode(data, info.width, info.height, 4, 3);
}
```

**Best practices:**
- Generate hashes server-side and store with image metadata
- Use `transition` for smooth fade from placeholder to image
- ThumbHash preserves colors better but BlurHash is more widely used

Reference: [Expo Image Placeholder](https://docs.expo.dev/versions/latest/sdk/image/#placeholder)
