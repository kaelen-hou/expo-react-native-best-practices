# Rule Sections

This document defines the structure and organization of rules in this skill.

## Categories

### 1. List Rendering (CRITICAL)
Optimizations for FlatList, FlashList, and other list components. Poor list performance is the #1 cause of janky mobile apps.

### 2. Image Optimization (CRITICAL)
Image loading, caching, and display optimizations. Images often dominate bundle size and memory usage.

### 3. Bundle Size (HIGH)
Techniques to reduce JavaScript bundle size for faster downloads and parsing.

### 4. Navigation (HIGH)
Expo Router and React Navigation patterns for smooth navigation experiences.

### 5. Re-render Optimization (MEDIUM)
Preventing unnecessary component re-renders through memoization and state management.

### 6. Startup Performance (MEDIUM)
Reducing time-to-interactive and improving perceived startup speed.

### 7. Memory Management (MEDIUM)
Preventing memory leaks and managing memory efficiently on mobile devices.

### 8. Native Modules (LOW-MEDIUM)
Leveraging native capabilities and optimizing JS-to-native bridge usage.

## Rule Naming Convention

Rules are named with a prefix indicating their category:
- `list-*` - List rendering optimizations
- `image-*` - Image optimizations
- `bundle-*` - Bundle size optimizations
- `nav-*` - Navigation patterns
- `rerender-*` - Re-render optimizations
- `startup-*` - Startup performance
- `memory-*` - Memory management
- `native-*` - Native module optimizations
