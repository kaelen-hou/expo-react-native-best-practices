---
title: Use Hermes Engine for Better Performance
impact: HIGH
impactDescription: 2x faster startup, lower memory usage
tags: native, hermes, engine, performance
---

## Use Hermes Engine for Better Performance

**Impact: HIGH (2x faster startup, lower memory)**

Hermes is Meta's JavaScript engine optimized for React Native. It's enabled by default in Expo SDK 48+.

**Verify Hermes is enabled:**

```typescript
// Check at runtime
const isHermes = () => !!global.HermesInternal;
console.log('Using Hermes:', isHermes());
```

**In app.json (Expo):**

```json
{
  "expo": {
    "jsEngine": "hermes"
  }
}
```

**Hermes benefits:**
- Bytecode precompilation (faster startup)
- Optimized garbage collection
- Lower memory footprint
- Better performance on low-end devices

**Debugging with Hermes:**

```bash
# Use Flipper for debugging (recommended)
# Or Chrome DevTools via:
npx expo start --dev-client
# Then shake device > "Debug JS Remotely"
```

**Hermes-compatible code patterns:**

```typescript
// Hermes supports modern JS, but avoid:
// - eval() - not supported
// - with() - not supported
// - Proxies have some limitations

// Prefer typed arrays for binary data
const buffer = new Uint8Array(1024);

// Use standard Date instead of moment.js for better performance
const now = new Date();
```

**Profiling with Hermes:**

```bash
# Generate CPU profile
npx react-native profile-hermes

# Analyze with Chrome DevTools
```

Reference: [Hermes Documentation](https://hermesengine.dev/)
