---
title: Feature Scoping and the MVP
date: 2026-12-12
tags:
  - planning
  - product
---

My biggest problem when I start an app is wanting to build *everything*. An **MVP** (minimum viable product) is the smallest version of the app that still solves the main problem. Shipping the MVP first lets real people try it before I spend months on extras.

## How I Sort Features

I write every feature idea on a list, then sort each one into a bucket. This is a version of the **MoSCoW** method:

| Bucket | Meaning | Goes in the MVP? |
|---|---|---|
| **Must have** | The app doesn't work without it | ✅ Yes |
| **Should have** | Important, but there's a workaround | Maybe |
| **Could have** | Nice extra | ❌ Later |
| **Won't have (for now)** | Out of scope | ❌ No |

## Example: Water Tracker App

My water tracker idea is modeled on how apps like Waterllama work. Here's how I scoped it:

- **Must have:** set a daily goal, log a drink with one tap, see progress for today
- **Should have:** reminders, a weekly history chart
- **Could have:** themes, achievements, a mascot
- **Won't have (for now):** syncing with Apple Health, social sharing

The mascot was fun to design, but it is not what makes the app useful. That's why it moved to "could have."

## My Scoping Rules

1. If a feature doesn't help with the [[planning-and-ideas/problem-statements|problem statement]], it waits.
2. Every "must have" should fit on **one screen sketch**.
3. Anything with payments, accounts, or other people's data takes extra time, so I add it only when I need it.

> Saying "not yet" to a feature is not the same as saying "never."

## What Comes After Scoping

The must-have list turns into my first screens in [[design-and-ux/wireframes-and-user-flows|Wireframes and User Flows]] and my build steps in the [[tools-and-setup/new-project-checklist|New Project Setup Checklist]]. Features that need sign-in or saved data depend on [[backend-and-data/index|Backend & Data]].
