---
title: Navigation with Expo Router
date: 2026-12-12
tags:
  - frontend
  - expo
---

Navigation is how users move between screens. I use **Expo Router**, which uses **file-based routing**: every file in the `app` folder automatically becomes a screen ([Expo docs](https://docs.expo.dev/router/introduction/)). It works a lot like how this knowledge base turns each Markdown file into a page.

## How Files Become Screens

```
app/
├── _layout.tsx        → wraps every screen (tabs or stack)
├── index.tsx          → the home screen  ( / )
├── leads/
│   ├── index.tsx      → list of leads     ( /leads )
│   └── [id].tsx       → one lead's page   ( /leads/42 )
└── settings.tsx       → settings          ( /settings )
```

The `[id]` in square brackets is a **dynamic route**. The same file shows any lead, depending on the ID in the link.

## Moving to Another Screen

I use the `Link` component for simple links and `router` for code:

```javascript
import { Link, router } from 'expo-router';

<Link href="/settings">Settings</Link>

// After saving a lead, go to its page
router.push(`/leads/${newLead.id}`);
```

To read the ID on the lead's page:

```javascript
import { useLocalSearchParams } from 'expo-router';
const { id } = useLocalSearchParams();
```

## Stacks vs. Tabs

| Type | How it feels | When I use it |
|---|---|---|
| **Stack** | Screens slide on top of each other, with a back button | Going deeper, like list → details |
| **Tabs** | A bar at the bottom to switch sections | The app's main sections |

Most of my apps use **tabs on the outside and stacks inside each tab**. For example, BusyBee has tabs for Leads, Calendar and Settings, and the Leads tab has a stack that goes from the list to one lead.

## Tips I Learned

1. Keep the number of tabs between **3 and 5**.
2. Match the routes to the [[design-and-ux/wireframes-and-user-flows|user flow]] I sketched, so the code follows the plan.
3. If a screen shows "Unmatched Route," the file name or link path has a typo. I keep more fixes in [[testing-and-debugging/common-expo-errors|Common Expo Errors]].

## Related Pages

- [[frontend-development/react-native-components|React Native Components]]
- [[frontend-development/styling-and-layout|Styling and Layout]]
- Screens that need a signed-in user: [[backend-and-data/authentication|Authentication]]
