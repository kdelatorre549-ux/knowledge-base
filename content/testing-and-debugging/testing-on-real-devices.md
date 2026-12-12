---
title: Testing on Real Devices
date: 2026-12-12
tags:
  - testing
  - mobile
---

The simulator on my Mac is great for quick checks, but some things only show up on a real phone: performance, the camera, notifications, how big buttons feel under a thumb, and real-world internet.

## My Three Levels of Testing

| Level | Tool | When I use it |
|---|---|---|
| **1. Quick checks** | Expo Go on my phone, or the iOS Simulator | Every day while building |
| **2. Real build** | A development or preview build on my phone | Before adding a feature that needs native code |
| **3. Beta testers** | **TestFlight** | Before sending the app to App Review |

## Testing With Expo Go

1. Run `npx expo start` in the [[tools-and-setup/visual-studio-code|VS Code]] terminal.
2. Scan the QR code with my iPhone camera.
3. The app opens in Expo Go and reloads when I save a file.

My phone and laptop need to be on the same Wi-Fi network, or I start Expo with `--tunnel`.

## Testing With TestFlight

**TestFlight** is Apple's beta-testing app. I upload a build, add testers by email, and they install it like a normal app ([Apple TestFlight](https://developer.apple.com/testflight/)). It's the best way to test the version that will actually go to the App Store.

## My Manual Test Checklist

Before each release I go through:

- [ ] Sign up, sign in, sign out, and sign in again
- [ ] The main task works from start to finish (for example, saving a reel to the map)
- [ ] The app works with **Wi-Fi off**, or shows a clear message
- [ ] Every screen at the **largest text size** ([[design-and-ux/accessibility-checklist|Accessibility Checklist]])
- [ ] Light mode and dark mode
- [ ] A small phone and a large phone
- [ ] Purchases in the **sandbox** (see [[launch-and-growth/subscriptions-with-revenuecat|Subscriptions with RevenueCat]])

## What Real-Device Testing Caught for Me

- A button hidden behind the home bar on newer iPhones, fixed with a safe area ([[frontend-development/styling-and-layout|Styling and Layout]])
- Images loading slowly on cell data
- A keyboard covering the text field I was typing in

## Related Pages

- [[testing-and-debugging/my-debugging-process|My Debugging Process]]
- [[testing-and-debugging/common-expo-errors|Common Expo Errors]]
- The next step after testing: [[launch-and-growth/app-store-submission|App Store Submission]]
