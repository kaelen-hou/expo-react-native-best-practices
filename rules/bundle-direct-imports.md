---
title: Import Directly, Avoid Barrel Files
impact: HIGH
impactDescription: Faster bundling and smaller bundles
tags: bundle, imports, barrel-files, optimization
---

## Import Directly, Avoid Barrel Files

**Impact: HIGH (faster builds, smaller bundles)**

Import components directly from their source files instead of through barrel files (index.ts re-exports).

**Incorrect (importing through barrel file):**

```typescript
// components/index.ts (barrel file)
export { Button } from './Button';
export { Card } from './Card';
export { Modal } from './Modal';
export { Avatar } from './Avatar';
// ... 50 more components

// Your file - imports everything even though you only need Button
import { Button } from '@/components';
```

**Correct (direct import):**

```typescript
// Direct import - only Button is included in bundle
import { Button } from '@/components/Button';
```

**Configure path aliases for cleaner imports:**

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/components/*": ["components/*"],
      "@/hooks/*": ["hooks/*"],
      "@/utils/*": ["utils/*"]
    }
  }
}
```

**Then use:**

```typescript
import { Button } from '@/components/Button';
import { useAuth } from '@/hooks/useAuth';
import { formatDate } from '@/utils/date';
```

Reference: [Expo Tree Shaking - Barrel Files](https://docs.expo.dev/guides/tree-shaking/)
