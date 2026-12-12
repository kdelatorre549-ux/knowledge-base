---
title: Common Expo Errors
date: 2026-12-12
tags:
  - debugging
  - expo
---

These are errors I've run into more than once while building with [[tools-and-setup/expo-and-react-native|Expo and React Native]], with what usually fixes them. I check this page before searching online.

## Quick Reference

| Error or symptom | Usual cause | First thing I try |
|---|---|---|
| `Unable to resolve module ...` | Package isn't installed, or the import path has a typo | `npx expo install <package>` and check the path |
| App stuck on a white screen | A JavaScript error before the first screen | Check the terminal for the red error |
| `Network request failed` | Wrong URL, no internet, or `http` instead of `https` | Log the URL and test it in a browser |
| Changes don't show up | Old cached bundle | Restart with `npx expo start -c` |
| `Unmatched Route` | File name and link path don't match | Compare the link with the file in `app/` |
| `Text strings must be rendered within a <Text> component` | Text (or a stray space) directly inside a `View` | Wrap it in `<Text>` |
| `Invariant Violation: ... is not a function` | A package version doesn't match my Expo SDK | `npx expo install --fix` |

## Fixes Explained

### Clearing the cache

```bash
npx expo start -c
```

The `-c` flag clears the bundler cache. When the app shows old code even though I saved my files, this fixes it most of the time.

### Version mismatches

Expo works with specific versions of each package. Using `npx expo install` instead of `npm install` picks a version that matches my Expo SDK. To check the whole project:

```bash
npx expo-doctor
```

### "It works in Expo Go but not in my build"

Some packages need native code that Expo Go doesn't include. Those need a **development build** instead of Expo Go ([Expo docs](https://docs.expo.dev/)).

## When None of These Work

I go back to [[testing-and-debugging/my-debugging-process|My Debugging Process]] and start from step 1: read the whole error.

> Most of my "impossible" bugs were a typo, a missing package, or a stale cache.

## Related Pages

- [[testing-and-debugging/my-debugging-process|My Debugging Process]]
- [[testing-and-debugging/testing-on-real-devices|Testing on Real Devices]]
- Package basics: [[tools-and-setup/node-and-npm|Node.js and npm]]
