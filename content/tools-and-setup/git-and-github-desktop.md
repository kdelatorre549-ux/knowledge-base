---
title: Git and GitHub Desktop
date: 2026-11-25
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

## The Three Areas of a Git Project

This diagram helped me understand what GitHub Desktop is doing behind the scenes. My edits start in the **working directory**, checking a file in the Changes tab puts it in the **staging area**, and clicking **Commit** saves it into the **.git directory** (the repository).

![[assets/git-three-areas.png]]

*Diagram from [Pro Git](https://git-scm.com/book/en/v2) by Scott Chacon and Ben Straub, licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/).*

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

## Further Reading

The "Getting Started" chapter of *Pro Git* explains version control, what Git is, and first-time setup. I keep a copy here so I can come back to it.

![[assets/pro-git-getting-started.pdf]]

*Excerpt from [Pro Git](https://git-scm.com/book/en/v2) by Scott Chacon and Ben Straub, licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/).*
