---
title: Authentication
date: 2026-12-12
tags:
  - backend
  - security
---

**Authentication** ("auth") is how an app knows *who* a user is. **Authorization** is what that user is *allowed* to do. I mix these up less now that I keep them separate:

| | Question it answers | Example |
|---|---|---|
| **Authentication** | Who are you? | Signing in with email |
| **Authorization** | What can you do? | Seeing only your own leads |

## Sign-In Options I've Used

1. **Email and password**: simplest to build, but users forget passwords.
2. **Magic link**: the user gets an email link, so there's no password to remember.
3. **Sign in with Apple**: Apple requires this option if an iPhone app offers other third-party sign-ins like Google ([App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)).

## Email Sign-In with Supabase

Supabase Auth handles the hard parts, like storing passwords safely and sending confirmation emails ([Supabase docs](https://supabase.com/docs/guides/auth)).

```javascript
// Create an account
await supabase.auth.signUp({ email, password });

// Sign in
const { data, error } = await supabase.auth.signInWithPassword({ email, password });

// Sign out
await supabase.auth.signOut();
```

## Keeping Users Signed In

Nobody wants to sign in every time they open the app. Supabase saves a **session** on the phone and refreshes it in the background. In my root layout I listen for changes:

```javascript
supabase.auth.onAuthStateChange((event, session) => {
  setSession(session);
});
```

If there is no session, I send the user to the sign-in screen with [[frontend-development/navigation-with-expo-router|Expo Router]].

## My Auth Rules

- Never store passwords myself. Let the auth provider do it.
- Always combine sign-in with **Row Level Security**, explained in [[backend-and-data/supabase-basics|Supabase Basics]].
- Give a clear error message ("Email or password is incorrect") without saying *which* one was wrong.
- Add a **delete account** option. Apple requires apps that let you create an account to also let you delete it ([App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)).

## Related Pages

- [[backend-and-data/supabase-basics|Supabase Basics]]
- [[backend-and-data/apis-and-environment-variables|APIs and Environment Variables]]
- Getting the app approved: [[launch-and-growth/app-store-submission|App Store Submission]]
