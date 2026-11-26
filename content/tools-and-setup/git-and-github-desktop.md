---
title: Git and GitHub Desktop
tags:
  - tools
  - version-control
---

# Git and GitHub Desktop

**Git** is a version control system. It saves snapshots of my project over time, so I can see what changed, undo mistakes, and keep a backup online. **GitHub** is the website that stores those snapshots, and **GitHub Desktop** is the app I use to work with Git without typing commands.

## Key Terms

- **Repository (repo):** a project folder that Git tracks.
- **Commit:** a saved snapshot with a short message describing the change.
- **Push:** uploads my local commits to GitHub.
- **Pull / Fetch:** downloads changes from GitHub to my computer.
- **Branch:** a separate line of work, so I can try something without breaking `main`.

## My Everyday Workflow in GitHub Desktop

1. Make changes in [[tools-and-setup/visual-studio-code|VS Code]] and save the files.
2. Open GitHub Desktop and review each file in the **Changes** tab. The green and red lines show exactly what was added or removed.
3. Uncheck any file I don't want in this commit.
4. Type a short summary, like "Add login screen layout."
5. Click **Commit to main**.
6. Click **Push origin** to send the commit to GitHub.

### Writing Good Commit Messages

I write commit messages as commands that describe one change, like "Fix crash when profile photo is empty." A message like "update" or "stuff" makes the history useless later, because I can't tell which commit broke something.

## What Not to Commit

A `.gitignore` file tells Git which files to skip. In my projects it always includes:

- `node_modules/`, which npm can rebuild at any time (see [[tools-and-setup/node-and-npm|Node.js and npm]])
- `.env` files that hold API keys and passwords
- `.DS_Store`, the hidden folder-settings file macOS creates

> **Warning:** If a secret key ever gets pushed to a public repo, deleting the file is not enough, because it's still in the commit history. Treat the key as leaked: create a new one and turn off the old one right away.

## How This Knowledge Base Uses Git

This site is a Git repo too. Every time I push from GitHub Desktop, GitHub Actions rebuilds the site and publishes it to GitHub Pages, so pushing is also how I publish. Setting up the repo is step two of my [[tools-and-setup/new-project-checklist|New Project Setup Checklist]].
