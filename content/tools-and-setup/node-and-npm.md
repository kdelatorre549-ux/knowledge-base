---
title: Node.js and npm
tags:
  - tools
  - javascript
---

# Node.js and npm

**Node.js** lets JavaScript run on my computer instead of only inside a web browser. Almost every tool I use for app development depends on it, including the Expo command line tools described in [[tools-and-setup/expo-and-react-native|Expo and React Native]]. **npm** (Node Package Manager) comes bundled with Node.js. It downloads the libraries, or "packages," that my projects need.

## Installing Node.js

I install the **LTS** (Long-Term Support) version from the official Node.js website because it is the most stable choice and is what most tools are tested against. After installing, I check that everything worked by running these commands in the [[tools-and-setup/visual-studio-code|VS Code]] terminal:

```bash
node -v
npm -v
```

If both commands print a version number, Node.js and npm are ready.

## Files npm Creates

### package.json

This file is the project's ID card. It lists the app's name, its dependencies, and its **scripts**, which are shortcuts for commands I run often.

### package-lock.json

This file records the exact version of every installed package so the project installs the same way on any computer. I always commit it to Git.

### node_modules

This folder holds the downloaded packages and can contain thousands of files. It should **never** be committed. It belongs in `.gitignore`, which I explain in [[tools-and-setup/git-and-github-desktop|Git and GitHub Desktop]].

## Commands I Use Most

- `npm install` installs everything listed in `package.json`.
- `npm install package-name` adds a new package to the project.
- `npm run script-name` runs one of the project's scripts.
- `npx tool-name` runs a tool without installing it globally.

#### npm vs. npx

`npm` *installs and manages* packages, while `npx` *runs* a package's command. For example, `npx create-expo-app@latest` downloads the newest project creator, runs it once, and leaves nothing extra installed on my computer.

> **Tip:** In Expo projects, I use `npx expo install` instead of `npm install` for libraries like the camera or maps. Expo picks the version that matches my SDK, which prevents a lot of "incompatible version" errors.

When a project acts strangely after an update, deleting `node_modules` and running `npm install` again fixes the problem more often than you'd expect.
