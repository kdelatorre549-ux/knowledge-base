---
title: Publishing a Website with GitHub Pages
date: 2026-12-12
tags:
  - launch
  - web
---

**GitHub Pages** hosts a website for free, straight from a GitHub repository ([GitHub Docs](https://docs.github.com/en/pages)). I use it for this knowledge base, my personal site, and the privacy and support pages my apps need for the App Store.

## Two Ways to Publish

| Method | How it works | What I use it for |
|---|---|---|
| **Deploy from a branch** | GitHub serves the HTML files in the repo as they are | Simple HTML/CSS sites |
| **GitHub Actions** | A workflow builds the site first, then publishes it | This knowledge base (built with Quartz) |

## Publishing a Simple HTML Site

1. Create a repo and add `index.html` (the homepage must be named `index.html`).
2. Commit and push with [[tools-and-setup/git-and-github-desktop|GitHub Desktop]].
3. On GitHub, go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
5. After a minute or two, the site is live at:

```
https://<username>.github.io/<repo-name>/
```

## How This Knowledge Base Publishes

This site is written in Markdown with Obsidian. When I push to `main`, a GitHub Actions workflow runs **Quartz**, which turns the Markdown files into web pages and publishes them. So for me, **pushing is publishing**.

```
Write in Obsidian → Commit in GitHub Desktop → Push → Actions builds → Site is live
```

## Things That Broke My Site (and the Fixes)

- **Renamed or moved the main `index` page:** the homepage disappeared. It must stay at `content/index.md`.
- **Broken frontmatter**, like a missing `---`: the build failed. I check the **Actions** tab on GitHub to see the error.
- **Links with the wrong path:** pages showed "not found." I use the full folder path in links, like `[[launch-and-growth/index]]`.
- **Changes not showing:** the build was still running, or my browser had cached the old version. I wait a minute and hard-refresh.

## Related Pages

- [[tools-and-setup/git-and-github-desktop|Git and GitHub Desktop]]
- Pages the App Store asks for: [[launch-and-growth/app-store-submission|App Store Submission]]
- What this site is built on: [[tools-and-setup/index|Tools & Setup]]
