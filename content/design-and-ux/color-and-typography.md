---
title: Color and Typography
date: 2026-12-12
tags:
  - design
  - branding
---

Color and fonts are the first things people notice about an app. I keep my choices small and consistent so every screen feels like the same product.

## My Color System

I pick a palette with clear jobs for each color:

| Role | What it's used for | Example (water tracker) |
|---|---|---|
| **Primary** | Main buttons, highlights | Sky blue |
| **Background** | Screen backgrounds | White or very light blue |
| **Text** | Body text and headings | Dark navy, not pure black |
| **Accent** | Small details, success states | Soft green |
| **Error** | Warnings and errors | Red |

For my water tracker, I switched from a busy mascot style to a clean **sky-blue** look, because blue already makes people think of water and it felt calmer.

### Contrast

Text has to be readable against its background. I check every text color with the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). Normal text should have a contrast ratio of at least **4.5:1** ([W3C WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/)).

## Typography

- **One or two font families**, maximum. On iPhone, the system font (San Francisco) already looks clean and supports Dynamic Type.
- **A clear size scale**, for example: 28 for titles, 20 for section headings, 16 for body text, 13 for captions.
- **Bold for headings**, regular for body text. I don't underline anything that isn't a link.

> If everything is bold, nothing is bold.

## Saving Choices as Design Tokens

Instead of typing color codes everywhere, I save them in one file in my code:

```javascript
export const colors = {
  primary: '#38A8E8',
  background: '#F5FBFF',
  text: '#16324F',
  error: '#D64545',
};
```

Then every screen imports `colors`. If I change the blue, it changes everywhere. I explain how I use these in [[frontend-development/styling-and-layout|Styling and Layout]].

## Related Pages

- Checking that colors work for everyone: [[design-and-ux/accessibility-checklist|Accessibility Checklist]]
- Apple's design advice: [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
