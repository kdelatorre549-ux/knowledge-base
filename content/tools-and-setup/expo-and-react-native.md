---
title: Expo and React Native
date: 2026-11-25
tags:
  - tools
  - mobile
  - react-native
---

**React Native** lets me build iPhone and Android apps with JavaScript. **Expo** is a set of tools built on top of React Native that makes it easier to start, run, and test an app. I use both to build BusyBee.

## Why I Chose Expo and React Native

Expo Go is entirely free, and you get to review your revisions right away. React Native works hand in hand with Expo Go, meaning you can review, test, and sample everything. It also works perfectly with Apple devices.

## How I Test My Apps

I start my app from the [[tools-and-setup/visual-studio-code|VS Code]] terminal with:

```bash
npx expo start
```

The command comes from [[tools-and-setup/node-and-npm|Node.js and npm]]. From there, I have a few ways to test:

- **Expo Go** on my phone, to review my revisions
- **The iOS Simulator** on my Mac, to test everything on a computer
- **TestFlight**, so testers can truly test the app on their own iPhones. All you need is a TestFlight account to review the revisions.

### Touching vs. Clicking

> Sometimes on your computer, when you touch everything with a mouse, it works completely different than when you're working with it on your phone.

Items work a little bit differently when you're touching them versus clicking them. Going from the simulator on a computer to TestFlight on a real phone, some things may change, and screens may vary.

## Publishing to the App Store

I have submitted an app to the App Store: Travel AI Pro. It is pending review, and it has gone through multiple versions. I keep my publishing notes in [[launch-and-growth/index|Launch & Growth]]. For the full setup from the start, see my [[tools-and-setup/new-project-checklist|New Project Setup Checklist]].
