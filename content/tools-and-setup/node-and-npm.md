---
title: Node.js and npm
date: 2026-11-25
tags:
  - tools
  - javascript
---

**Node.js** lets JavaScript run on a computer instead of only inside a web browser. The Expo tools I use in [[tools-and-setup/expo-and-react-native|Expo and React Native]] run on it. **npm** (Node Package Manager) comes with Node.js and downloads the packages that a project needs.

## The Command I Use Most

The command I run the most is:

```bash
npx expo start
```

I run it in the [[tools-and-setup/visual-studio-code|VS Code]] terminal to start my app so I can open it in Expo Go.

#### npm vs. npx

`npm` installs and manages packages, while `npx` runs a package's command without installing it on the whole computer.

## My Package Error

I have had an npm package error, but it was because I downloaded the package for the wrong software. Some packages have to be downloaded for the right computer. Mine is a MacBook, so it has to be the Mac version. It also has to be updated properly.

## What Confused Me About Packages

### package.json and node_modules

`package.json` lists the packages a project needs, and the `node_modules` folder is where npm downloads them. `node_modules` should not be committed, which I cover in [[tools-and-setup/git-and-github-desktop|Git and GitHub Desktop]].

When it comes to downloading packages, I have to understand why specific packages are necessary. Sometimes I understand why, because it's a step I need for my apps or VS Code to work.

> Sometimes I would skip these steps, and I would get errors because of skipping them. I wouldn't get access to my applications or be able to view my work in VS Code.

That is why installing packages is one of the steps in my [[tools-and-setup/new-project-checklist|New Project Setup Checklist]].
