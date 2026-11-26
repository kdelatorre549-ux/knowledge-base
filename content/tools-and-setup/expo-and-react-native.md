---
title: Expo and React Native
tags:
  - tools
  - mobile
  - react-native
---

# Expo and React Native

**React Native** lets me build iPhone and Android apps with JavaScript and React. Instead of drawing web pages, it turns my components into real native buttons, text, and lists, so the app looks and feels like it belongs on the phone. **Expo** is a framework and set of tools built on top of React Native. It handles the hardest parts of setup, so I can go from an idea to an app running on my phone in a few minutes.

## Starting a New Project

With [[tools-and-setup/node-and-npm|Node.js]] installed, I create and run a project from the terminal:

```bash
npx create-expo-app@latest my-app
cd my-app
npx expo start
```

The last command starts a development server and shows a QR code.

### Running the App

- **On my phone:** scan the QR code with the **Expo Go** app.
- **On the iOS Simulator:** press `i` in the terminal (this needs Xcode on a Mac).
- **On an Android emulator:** press `a` (this needs Android Studio).

When I save a file in [[tools-and-setup/visual-studio-code|VS Code]], the app reloads almost instantly. This is called Fast Refresh.

## Project Structure

New Expo projects use **Expo Router**, which turns files into screens:

- `app/index.tsx` is the home screen.
- `app/_layout.tsx` wraps the screens and sets up navigation, like tabs or stacks.
- `app/profile.tsx` automatically becomes a `/profile` screen.
- `assets/` holds images, fonts, and the app icon.
- `app.json` stores the app's name, icon, and other settings.

### Expo Go vs. Development Builds

Expo Go is perfect for getting started, but it only includes a fixed set of native libraries. Once an app needs a custom native package, I switch to a **development build**, which is my own version of Expo Go that includes my app's exact libraries.

> **Lesson learned:** Test on a real phone early. Some things, like the keyboard covering a text input or the notch hiding a header, only show up on a physical device.

## Getting to the App Store

When the app is ready, **EAS Build** creates the iOS and Android files in the cloud, and **EAS Submit** uploads them to the stores. I keep my publishing notes in [[launch-and-growth/index|Launch & Growth]]. For the full start-to-finish setup, see my [[tools-and-setup/new-project-checklist|New Project Setup Checklist]].
