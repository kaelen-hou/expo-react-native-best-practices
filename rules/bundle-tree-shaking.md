---
title: Enable Tree Shaking for Dead Code Elimination
impact: HIGH
impactDescription: 10-30% bundle size reduction
tags: bundle, tree-shaking, optimization, metro
---

## Enable Tree Shaking for Dead Code Elimination

**Impact: HIGH (10-30% bundle size reduction)**

Tree shaking removes unused code from your production bundle. Expo SDK 50+ has experimental tree shaking support.

**Enable in app.json:**

```json
{
  "expo": {
    "experiments": {
      "treeShaking": true
    }
  }
}
```

**How it works:**

```typescript
// icons.ts - barrel file with many exports
export function ArrowUp() { /* ... */ }
export function ArrowDown() { /* ... */ }
export function ArrowLeft() { /* ... */ }
export function ArrowRight() { /* ... */ }

// Your component - only uses ArrowUp
import { ArrowUp } from './icons';
export default function Home() {
  return <ArrowUp />;
}

// Result: ArrowDown, ArrowLeft, ArrowRight are removed from bundle
```

**Requirements:**
- Use ES modules (`import`/`export`), not CommonJS (`require`)
- Avoid side effects in modules
- Use static imports, not dynamic `require()`

**Verify tree shaking:**

```bash
# Generate bundle stats
npx expo export --platform web --dump-assetmap

# Or use bundle analyzer
npx expo install expo-dev-client
npx expo export:embed --dump-sourcemap
```

Reference: [Expo Tree Shaking Guide](https://docs.expo.dev/guides/tree-shaking/)
