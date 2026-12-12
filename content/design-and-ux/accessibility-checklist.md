---
title: Accessibility Checklist
date: 2026-12-12
tags:
  - design
  - accessibility
---

Accessibility means people with disabilities can use my app too, including people who use screen readers, have low vision, or have trouble tapping small targets. It also makes the app easier for everyone.

## My Checklist Before Every Release

### Seeing

- [ ] Text contrast is at least **4.5:1** (checked with the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/))
- [ ] Color is **never the only signal**. Errors also have an icon or text, not just red.
- [ ] Text gets bigger when the phone's text size setting is turned up

### Touching

- [ ] Buttons and tap targets are at least **44 × 44 points**, which is Apple's recommended minimum ([Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/))
- [ ] Buttons aren't packed so close together that it's easy to tap the wrong one

### Screen readers (VoiceOver and TalkBack)

- [ ] Every icon-only button has an `accessibilityLabel`
- [ ] Images that matter have a description; decorative images are hidden
- [ ] The reading order makes sense from top to bottom

## Code Example

React Native has built-in accessibility props ([React Native docs](https://reactnative.dev/docs/accessibility)):

```javascript
<Pressable
  accessibilityRole="button"
  accessibilityLabel="Add a glass of water"
  onPress={addDrink}
>
  <PlusIcon />
</Pressable>
```

Without the label, VoiceOver would only say "button," which tells the user nothing.

## How I Test It

1. Turn on **VoiceOver** on my iPhone and try to finish the main task without looking.
2. Set the phone's text size to the **largest** setting and check every screen.
3. Use the app with **one thumb** only.

## The POUR Principles

The WCAG guidelines group accessibility into four ideas ([W3C](https://www.w3.org/WAI/standards-guidelines/wcag/)):

| Principle | Meaning |
|---|---|
| **Perceivable** | Users can see or hear the content |
| **Operable** | Users can use every control |
| **Understandable** | Content and controls make sense |
| **Robust** | Works with assistive technology |

## Related Pages

- Picking readable colors: [[design-and-ux/color-and-typography|Color and Typography]]
- Building accessible components: [[frontend-development/react-native-components|React Native Components]]
- Testing on a real phone: [[testing-and-debugging/testing-on-real-devices|Testing on Real Devices]]
