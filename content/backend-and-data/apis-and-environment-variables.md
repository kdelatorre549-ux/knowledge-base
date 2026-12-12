---
title: APIs and Environment Variables
date: 2026-12-12
tags:
  - backend
  - security
---

An **API** (application programming interface) is a way for my app to ask another service for data or to do a job. Travel AI Pro uses APIs to find places from a video and show them on a map. Almost every API needs a **key**, and keys need to be handled carefully.

## How an API Call Works

1. My app sends a **request** to a URL (an "endpoint"), often with a key.
2. The service does the work.
3. It sends back a **response**, usually in **JSON** format.

```javascript
const response = await fetch('https://api.example.com/places?q=Taipei');
if (!response.ok) {
  throw new Error(`Request failed: ${response.status}`);
}
const places = await response.json();
```

## Status Codes I See Most

| Code | Meaning | What I check |
|---|---|---|
| **200** | OK | Nothing, it worked |
| **400** | Bad request | The data I sent |
| **401 / 403** | Not allowed | The API key or sign-in |
| **404** | Not found | The URL |
| **429** | Too many requests | I'm calling it too often |
| **500** | Server error | Their side; try again later |

## Environment Variables

An **environment variable** stores a setting, like an API URL or key, outside the code. I keep them in a file called `.env`:

```bash
EXPO_PUBLIC_SUPABASE_URL=https://myproject.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=public-anon-key-here
```

In Expo, only variables that start with **`EXPO_PUBLIC_`** are added to the app, and anything with that prefix can be seen by anyone who has the app ([Expo docs](https://docs.expo.dev/guides/environment-variables/)).

### My rules for keys

- ✅ Public keys meant for apps (like the Supabase anon key) can use `EXPO_PUBLIC_`.
- ❌ **Secret keys** (like an AI provider's API key) never go in the app. They stay on a server, such as a Supabase Edge Function, and the app calls that server instead.
- ✅ `.env` is listed in `.gitignore` so it never gets committed (see [[tools-and-setup/git-and-github-desktop|Git and GitHub Desktop]]).

> If a secret key is ever committed to GitHub, deleting the file isn't enough. I have to **make a new key** and turn off the old one.

## Related Pages

- [[backend-and-data/supabase-basics|Supabase Basics]]
- [[backend-and-data/authentication|Authentication]]
- Fixing failed requests: [[testing-and-debugging/my-debugging-process|My Debugging Process]]
