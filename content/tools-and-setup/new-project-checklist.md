---
title: New Project Setup Checklist
tags:
  - tools
  - checklist
---

Every time I start a new app, I follow the same steps. Doing setup in the same order means I don't forget the boring but important parts, like the `.gitignore` file, that are painful to fix later. This page ties together every tool in the Tools & Setup category.

![Diagram of my app development setup. Code is written in VS Code, packages are installed with Node.js and npm, the app runs on a phone or simulator through Expo, and changes are committed in GitHub Desktop and pushed to GitHub.](dev-setup-diagram.png)

## Before Writing Any Code

1. **Plan the idea.** Write down the problem, who the app is for, and the first few features. My planning notes live in [[planning-and-ideas/index|Planning & Ideas]].
2. **Check my tools.** Make sure [[tools-and-setup/node-and-npm|Node.js and npm]] are installed and up to date by running `node -v`.

## Creating the Project

### Step 1: Generate the App

Run `npx create-expo-app@latest` in the terminal and give the project a short, lowercase name. The details are in [[tools-and-setup/expo-and-react-native|Expo and React Native]].

### Step 2: Open It in the Editor

Open the whole project folder in [[tools-and-setup/visual-studio-code|VS Code]], then confirm that ESLint and Prettier are working by saving a file.

### Step 3: Put It Under Version Control

1. Add the folder to [[tools-and-setup/git-and-github-desktop|GitHub Desktop]] as a repository.
2. Check that `.gitignore` includes `node_modules/` and `.env`.
3. Make the first commit: "Initial Expo project setup."
4. Publish the repository to GitHub as **private** until I'm ready to share it.

### Step 4: Run It Once

Start the app with `npx expo start` and open it on my phone. If the starter screen loads, the setup works.

## Connecting the Backend

Once the app runs, I set up the database and sign-in. That work is covered in [[backend-and-data/index|Backend & Data]].

### A Real Bug From BusyBee

The hardest part of building my app BusyBee was coding the backend. The code kept failing, and the error message didn't make sense. It would just say "error" and then tell me to read the error and fix it, without saying what was actually wrong or where. That taught me why setup matters so much: when the tools are installed and connected correctly from the start, there are fewer mystery errors later. When an error is that vague, these steps help me narrow it down:

- Scroll up in the [[tools-and-setup/visual-studio-code|VS Code]] terminal, because the first error line usually explains more than the last one.
- Look for a file name and line number in the message, then check that exact line.
- Undo back to my last working commit in [[tools-and-setup/git-and-github-desktop|GitHub Desktop]] and add the changes back one at a time to find which one broke it.

> **My rule:** Setup isn't done until the app runs on a real phone **and** the first commit is pushed to GitHub. If either one fails, I fix it before building any features.

#### Quick Final Check

- [ ] App opens on my phone
- [ ] First commit pushed
- [ ] No secret keys in the repo
