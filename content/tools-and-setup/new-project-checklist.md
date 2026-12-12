---
title: New Project Setup Checklist
date: 2026-11-25
tags:
  - tools
  - checklist
---

When I start a new app, the first thing I do is figure out what the app actually needs to do. This page ties together every tool in the Tools & Setup category.

![Diagram of my app development setup. Code is written in VS Code, packages are installed with Node.js and npm, the app runs on a phone or simulator through Expo, and changes are committed in GitHub Desktop and pushed to GitHub.](dev-setup-diagram.png)

## Start With One Core Function

First, I write out a visual of what the app actually needs to do. It needs one core function. Everything else, meaning the additional details of the app, can't take over. The app does not need to do multiple things, and it does not need multiple screens and multiple functions. Everything else has to be very minimal.

> We need to stay very minimal, because as creators, we will try to do multiple things at once. Minimalism is important for a simple function.

My planning notes live in [[planning-and-ideas/index|Planning & Ideas]].

## The Tools I Build With

Once I know the core function, these are the tools I use to build it:

- [[tools-and-setup/expo-and-react-native|Expo and React Native]] to create the app and test it in Expo Go
- [[tools-and-setup/node-and-npm|Node.js and npm]] to download the packages the app needs
- [[tools-and-setup/visual-studio-code|VS Code]] to write the app screens and run commands
- [[tools-and-setup/git-and-github-desktop|GitHub Desktop]] to commit my changes and keep my repos private

## When Setup Is Done

### The Core Function Works

The setup is done when the core function works. After the build is done, the core feature has to function properly. For example, it has to function properly on Expo Go.

## Connecting the Backend

Backend work, like databases and sign-in, is covered in [[backend-and-data/index|Backend & Data]].

### A Real Bug From BusyBee

The hardest part of building my app BusyBee was coding the backend. It did not make sense. It would say "error" and then tell me to read the error and fix it, without saying what was actually wrong.

#### Quick Final Check

- [ ] The app has one core function
- [ ] The core function works properly in Expo Go
- [ ] My repos and API keys are kept private
