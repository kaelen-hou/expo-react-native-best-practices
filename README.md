# Expo React Native Best Practices

A comprehensive performance optimization guide for Expo and React Native applications, designed as a Claude Code skill.

Contains **26 rules** across 8 categories, prioritized by impact to guide code review, refactoring, and development.

## Rule Categories

| Priority | Category | Impact | Rules |
|----------|----------|--------|-------|
| 1 | List Rendering | CRITICAL | 6 |
| 2 | Image Optimization | CRITICAL | 6 |
| 3 | Bundle Size | HIGH | 3 |
| 4 | Navigation | HIGH | 3 |
| 5 | Re-render Optimization | MEDIUM | 3 |
| 6 | Startup Performance | MEDIUM | 2 |
| 7 | Memory Management | MEDIUM | 1 |
| 8 | Native Modules | LOW-MEDIUM | 2 |

## Installation

### For Claude Code Users

1. Clone this repository to your Claude skills directory:

```bash
git clone https://github.com/kaelen-hou/expo-react-native-best-practices.git ~/.claude/skills/expo-react-native-best-practices
```

2. The skill will be automatically available in Claude Code.

### Manual Installation

1. Download or clone this repository
2. Copy the entire folder to `~/.claude/skills/`

```bash
cp -r expo-react-native-best-practices ~/.claude/skills/
```

## Usage

### Automatic Triggering

The skill automatically triggers when you:
- Write new React Native components or Expo screens
- Implement list rendering (FlatList, FlashList)
- Optimize images and assets
- Review code for performance issues
- Set up navigation with Expo Router
- Work on bundle size or startup time optimization

### Manual Invocation

In Claude Code, you can explicitly invoke the skill:

```
/expo-react-native-best-practices
```

### Example Prompts

- "Review this React Native component for performance issues"
- "Help me optimize this FlatList"
- "What's the best way to handle images in Expo?"
- "How should I structure my Expo Router navigation?"

## Key Rules

### List Rendering (CRITICAL)

- **list-use-flashlist** - Use FlashList instead of FlatList (5-10× improvement)
- **list-getitemlayout** - Implement getItemLayout for fixed-height items (2-3× faster)
- **list-memo-items** - Memoize list item components with React.memo()
- **list-callback-renderitem** - Use useCallback for renderItem function

### Image Optimization (CRITICAL)

- **image-use-expo-image** - Use expo-image instead of RN Image (2-5× faster)
- **image-optimize-assets** - Run `npx expo-optimize` (30-70% size reduction)
- **image-recycling-key** - Use recyclingKey in recycling lists
- **image-placeholder** - Use BlurHash/ThumbHash placeholders

### Bundle Size (HIGH)

- **bundle-tree-shaking** - Enable tree shaking for dead code elimination
- **bundle-direct-imports** - Import directly, avoid barrel files
- **bundle-lazy-load** - Lazy load heavy screens and components

### Navigation (HIGH)

- **nav-expo-router** - Use Expo Router for file-based routing
- **nav-nested-navigators** - Properly structure nested navigators

### Memory & Performance

- **memory-cleanup-effects** - Clean up effects properly on unmount
- **native-hermes** - Use Hermes engine (2× faster startup)
- **native-worklets** - Use Reanimated worklets for 60fps animations

## File Structure

```
expo-react-native-best-practices/
├── SKILL.md              # Main skill definition
├── AGENTS.md             # Compiled full documentation
├── metadata.json         # Skill metadata
├── README.md             # This file
└── rules/
    ├── _template.md      # Rule template
    ├── _sections.md      # Category definitions
    ├── list-*.md         # List rendering rules
    ├── image-*.md        # Image optimization rules
    ├── bundle-*.md       # Bundle size rules
    ├── nav-*.md          # Navigation rules
    ├── rerender-*.md     # Re-render optimization rules
    ├── startup-*.md      # Startup performance rules
    ├── memory-*.md       # Memory management rules
    └── native-*.md       # Native module rules
```

## Contributing

Contributions are welcome! To add a new rule:

1. Copy `rules/_template.md` to `rules/<category>-<rule-name>.md`
2. Fill in the rule details with examples
3. Update `SKILL.md` to include the new rule in the quick reference
4. Update `AGENTS.md` with the compiled content
5. Submit a pull request

## References

- [Expo Documentation](https://docs.expo.dev)
- [React Native Performance](https://reactnative.dev/docs/performance)
- [FlashList](https://shopify.github.io/flash-list/)
- [Expo Image](https://docs.expo.dev/versions/latest/sdk/image/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/)

## License

MIT License - feel free to use and modify for your projects.
