---
title: Clean Up Effects Properly on Unmount
impact: MEDIUM
impactDescription: Prevents memory leaks
tags: memory, cleanup, useeffect, leaks
---

## Clean Up Effects Properly on Unmount

**Impact: MEDIUM (prevents memory leaks)**

Always clean up subscriptions, timers, and listeners in useEffect cleanup functions.

**Incorrect (memory leak):**

```typescript
function LocationTracker() {
  const [location, setLocation] = useState(null);

  useEffect(() => {
    // This subscription is never cleaned up!
    Location.watchPositionAsync({}, (loc) => {
      setLocation(loc);
    });
  }, []);

  return <Text>{location?.coords.latitude}</Text>;
}
```

**Correct (with cleanup):**

```typescript
function LocationTracker() {
  const [location, setLocation] = useState(null);

  useEffect(() => {
    let subscription;

    (async () => {
      subscription = await Location.watchPositionAsync(
        { accuracy: Location.Accuracy.High },
        (loc) => setLocation(loc)
      );
    })();

    // Cleanup function
    return () => {
      if (subscription) {
        subscription.remove();
      }
    };
  }, []);

  return <Text>{location?.coords.latitude}</Text>;
}
```

**Common cleanup patterns:**

```typescript
// Timer cleanup
useEffect(() => {
  const timer = setInterval(() => {
    // do something
  }, 1000);

  return () => clearInterval(timer);
}, []);

// Event listener cleanup
useEffect(() => {
  const subscription = AppState.addEventListener('change', handleAppStateChange);

  return () => subscription.remove();
}, []);

// Abort fetch on unmount
useEffect(() => {
  const controller = new AbortController();

  fetch(url, { signal: controller.signal })
    .then(res => res.json())
    .then(setData);

  return () => controller.abort();
}, [url]);

// Keyboard listener cleanup
useEffect(() => {
  const showSub = Keyboard.addListener('keyboardDidShow', onKeyboardShow);
  const hideSub = Keyboard.addListener('keyboardDidHide', onKeyboardHide);

  return () => {
    showSub.remove();
    hideSub.remove();
  };
}, []);
```

Reference: [React useEffect Cleanup](https://react.dev/learn/synchronizing-with-effects#step-3-add-cleanup-if-needed)
