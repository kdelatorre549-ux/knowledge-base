---
title: Git and GitHub Desktop
tags:
  - tools
  - version-control
---

**Git** saves snapshots of a project over time, so I can see what changed and go back if something breaks. **GitHub** is the website that stores those snapshots online, and **GitHub Desktop** is the app I use to work with Git without typing commands.

## How I Started

I started using GitHub through BusyBee. I was creating my own business application, app, and website to freelance.

## Key Terms

- **Repository (repo):** a project folder that Git tracks.
- **Commit:** a saved snapshot with a short message describing the change.
- **Push:** uploads my commits to GitHub.
- **Branch:** a separate line of work, so changes don't break `main`.

## My Workflow in GitHub Desktop

Before I commit, I look at my changes so I know exactly what I'm saving.

1. Make changes in [[tools-and-setup/visual-studio-code|VS Code]] and save the files.
2. Open GitHub Desktop and look over the changes in the **Changes** tab.
3. Type a short message that says what changed.
4. Click **Commit to main**.
5. Click **Push origin** to send it to GitHub.

## Keeping Things Private

> I make sure that everything, my repos and my API keys, are kept private.

### What Stays Out of a Repo

A `.gitignore` file tells Git which files to skip, like:

- `node_modules/`, which npm can download again (see [[tools-and-setup/node-and-npm|Node.js and npm]])
- `.env` files that hold API keys

## How This Knowledge Base Uses Git

This site is a Git repo too. When I push from GitHub Desktop, GitHub rebuilds the site and publishes it, so pushing is how I publish. Setting up the repo is one of the steps in my [[tools-and-setup/new-project-checklist|New Project Setup Checklist]].
