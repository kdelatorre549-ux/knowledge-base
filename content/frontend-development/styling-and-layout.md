---
title: Styling and Layout
date: 2026-12-12
tags:
  - frontend
  - css
---

React Native styling looks a lot like CSS, but it's written in JavaScript and uses **camelCase** names (`backgroundColor` instead of `background-color`). Layout uses **Flexbox** for everything ([React Native docs](https://reactnative.dev/docs/flexbox)).

## StyleSheet Basics

```javascript
import { StyleSheet } from 'react-native';
import { colors } from '../theme';

const styles = StyleSheet.create({
  card: {
    backgroundColor: colors.background,
    padding: 16,
    borderRadius: 12,
    marginBottom: 12,
  },
  name: {
    fontSize: 18,
    fontWeight: '600',
    color: colors.text,
  },
});
```

Numbers have no units. They mean density-independent pixels, so `16` looks about the same size on every phone. The `colors` come from my design tokens in [[design-and-ux/color-and-typography|Color and Typography]].

## Flexbox: The One Big Difference From the Web

In React Native, `flexDirection` is **`column` by default**, which means items stack top to bottom. On the web, the default is `row`.

| Property | What it controls | Common values |
|---|---|---|
| `flexDirection` | Which way items line up | `column`, `row` |
| `justifyContent` | Spacing along that direction | `flex-start`, `center`, `space-between` |
| `alignItems` | Spacing across it | `stretch`, `center` |
| `flex` | How much space an item takes | `1` = fill the leftover space |
| `gap` | Space between items | any number |

### Example: A row with text on the left and a button on the right

```javascript
row: {
  flexDirection: 'row',
  justifyContent: 'space-between',
  alignItems: 'center',
}
```

## Safe Areas

iPhones have a notch or Dynamic Island at the top and a home bar at the bottom. I wrap screens in `SafeAreaView` (from `react-native-safe-area-context`) so content doesn't hide behind them.

## Mistakes I Made

- Forgetting that **text styles don't inherit** like on the web. A `Text` inside a `View` doesn't get the `View`'s font color.
- Using `height: '100%'` when `flex: 1` was what I needed.
- Hard-coding colors on every screen instead of using one theme file.

## Related Pages

- [[frontend-development/react-native-components|React Native Components]]
- [[frontend-development/navigation-with-expo-router|Navigation with Expo Router]]
- Making sure tap targets are big enough: [[design-and-ux/accessibility-checklist|Accessibility Checklist]]
