---
title: Visual Studio Code
tags:
  - tools
  - editor
---

# Visual Studio Code

Visual Studio Code (VS Code) is the free code editor I use for almost all of my app work. It runs on Mac, Windows, and Linux, and it can be shaped into whatever I need through extensions. When I build my React Native apps with [[tools-and-setup/expo-and-react-native|Expo]], VS Code is where I write the screens, edit configuration files, and run commands.

## Why I Use It

- **Built-in terminal.** I can run [[tools-and-setup/node-and-npm|Node.js and npm]] commands like `npx expo start` without leaving the editor.
- **Extensions.** Linting, formatting, and framework support are one install away.
- **IntelliSense.** Autocomplete suggests props, imports, and function names as I type, which saves me from a lot of typos.
- **Source control view.** It shows which files changed, although I usually commit with [[tools-and-setup/git-and-github-desktop|GitHub Desktop]] because I like reviewing my changes there.

## My Setup

### Extensions I Install First

1. **ESLint** flags errors and risky code while I type.
2. **Prettier** formats my code the same way every time.
3. **Expo Tools** adds autocomplete for `app.json` and other Expo config files.
4. **Error Lens** shows error messages right on the line where the problem is.

### Settings Worth Changing

- Turn on **Format On Save** so Prettier cleans up a file every time I save it.
- Set **Auto Save** to `afterDelay` so I never lose work if I switch apps.
- Use a **tab size of 2** spaces, which is the usual style for JavaScript and TypeScript projects.

## Shortcuts I Use Every Day (Mac)

| Shortcut | What it does |
| --- | --- |
| `Cmd + Shift + P` | Opens the Command Palette to search for any command |
| `Cmd + P` | Quick Open, to jump to a file by name |
| ``Ctrl + ` `` | Shows or hides the terminal |
| `Shift + Option + F` | Formats the current file |
| `Cmd + D` | Selects the next match of the highlighted word |

> **Tip:** Always open the whole project folder (File → Open Folder) instead of a single file. VS Code needs the folder to find `package.json`, run the terminal in the right place, and give accurate autocomplete.

When I start a new app, opening the folder in VS Code is one of the first steps in my [[tools-and-setup/new-project-checklist|New Project Setup Checklist]].
