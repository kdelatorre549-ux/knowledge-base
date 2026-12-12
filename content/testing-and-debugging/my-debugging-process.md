---
title: My Debugging Process
date: 2026-12-12
tags:
  - debugging
  - process
---

When something breaks, my first instinct used to be changing random things until it worked. Now I follow the same steps every time, which is faster and teaches me what actually went wrong.

## The Steps

### 1. Read the whole error message

The answer is often right there. I look for:

- **The file name and line number**
- **The first line** that mentions *my* code, not a library
- Words like `undefined`, `cannot find module`, or `network request failed`

### 2. Reproduce it on purpose

If I can't make the bug happen again, I can't prove I fixed it. I write down the exact steps, like "tap Add Lead → leave name empty → tap Save."

### 3. Narrow it down

I add `console.log` lines to see what the values really are:

```javascript
console.log('lead before save:', lead);
const { data, error } = await supabase.from('leads').insert(lead);
console.log('save result:', { data, error });
```

The logs show in the terminal where I ran `npx expo start` (see [[tools-and-setup/node-and-npm|Node.js and npm]]).

### 4. Change one thing at a time

If I change three things and it works, I don't know which one fixed it, and I may have broken something else.

### 5. Search smart

I search the **exact error text in quotes**, plus the library name, like `"Network request failed" expo supabase`. Official docs and GitHub issues usually beat random blog posts.

### 6. Commit the fix with a clear message

```
fix: Show error when lead name is empty
```

That way, my [[tools-and-setup/git-and-github-desktop|Git history]] explains what broke and how I fixed it.

## Rubber Duck Debugging

When I'm stuck, I explain the problem out loud, line by line, as if to someone who knows nothing. Halfway through, I usually notice the mistake myself.

## Bug Notes Template

| Field | Example |
|---|---|
| What happened | Lead list was blank |
| What I expected | My 3 test leads |
| Steps | Sign in → open Leads tab |
| Cause | Row Level Security policy had the wrong column |
| Fix | Changed the policy to use `user_id` |

## Related Pages

- Errors I see over and over: [[testing-and-debugging/common-expo-errors|Common Expo Errors]]
- Testing on a phone: [[testing-and-debugging/testing-on-real-devices|Testing on Real Devices]]
- The database rule from the example: [[backend-and-data/supabase-basics|Supabase Basics]]
