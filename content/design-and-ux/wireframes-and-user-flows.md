---
title: Wireframes and User Flows
date: 2026-12-12
tags:
  - design
  - ux
---

A **user flow** is the path someone takes through the app to finish one task. A **wireframe** is a simple sketch of a screen, with boxes and labels instead of colors and images. I make both before I design anything pretty.

## Step 1: Write the User Flow

I pick one task and write each step as an arrow chain. For Travel AI Pro, the main task is turning a saved reel into a map pin:

```
Open app → Paste reel link → AI finds the place → Preview the pin → Save to trip map
```

If a flow has more than about five steps, I look for steps to cut.

## Step 2: Sketch Low-Fidelity Wireframes

I sketch on paper or in Figma using only:

- **Gray boxes** for images
- **Lines** for text
- **Rounded rectangles** for buttons

Low-fidelity is the point. If it looks too finished, I get attached to it and stop questioning the layout.

## Step 3: Check the Wireframe

I go through each screen and ask:

1. Is it clear what this screen is for in **three seconds**?
2. Is the **main button** the easiest thing to see and tap?
3. Can the user **go back** without losing their work?
4. Does each screen match a step in the user flow?

These questions come from usability heuristics like "user control and freedom" and "visibility of system status" ([Nielsen Norman Group](https://www.nngroup.com/articles/ten-usability-heuristics/)).

## Low vs. High Fidelity

| | Low fidelity | High fidelity |
|---|---|---|
| Looks like | Boxes and lines | The real app |
| Made with | Paper, simple Figma frames | Figma with real colors and fonts |
| Best for | Testing the flow | Testing the look and feel |
| Time to change | Minutes | Hours |

## Related Pages

- Where the task comes from: [[planning-and-ideas/feature-scoping-mvp|Feature Scoping and the MVP]]
- Turning wireframes into a real look: [[design-and-ux/color-and-typography|Color and Typography]]
- Building the screens: [[frontend-development/react-native-components|React Native Components]]
