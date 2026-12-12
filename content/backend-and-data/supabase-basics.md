---
title: Supabase Basics
date: 2026-12-12
tags:
  - backend
  - database
---

**Supabase** is the backend I use for BusyBee. It gives me a **Postgres database**, user sign-in, file storage, and an API, so I don't have to build and run my own server ([Supabase docs](https://supabase.com/docs)).

## Why I Picked Supabase

- It has a **free tier**, which is enough while I'm building and testing.
- The database is real **SQL (Postgres)**, so what I learn transfers to other jobs.
- It has a JavaScript library that works in [[tools-and-setup/expo-and-react-native|Expo and React Native]].
- Sign-in is built in (see [[backend-and-data/authentication|Authentication]]).

## Tables, Rows, and Columns

A database table is like a spreadsheet. In BusyBee, the `leads` table looks like this:

| Column | Type | Example |
|---|---|---|
| `id` | uuid | `a1b2…` |
| `user_id` | uuid | the salesperson who owns the lead |
| `name` | text | Ana López |
| `company` | text | Acme Auto |
| `status` | text | `new`, `contacted`, `won`, `lost` |
| `next_follow_up` | date | 2026-12-15 |
| `created_at` | timestamp | added automatically |

## Reading and Writing Data in the App

First I create one Supabase client for the whole app:

```javascript
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY
);
```

Then I can read and save leads:

```javascript
// Get my leads, soonest follow-up first
const { data, error } = await supabase
  .from('leads')
  .select('*')
  .order('next_follow_up', { ascending: true });

// Add a new lead
await supabase.from('leads').insert({ name, company, status: 'new' });
```

I always check `error` before using `data`. Skipping that is how I ended up with blank screens and no idea why.

## Row Level Security (RLS)

**RLS** is a rule in the database that decides which rows each user can see. Without it, anyone with my app's public key could read every lead. With RLS turned on, I add a policy like "a user can only see rows where `user_id` matches their own ID" ([Supabase docs](https://supabase.com/docs/guides/database/postgres/row-level-security)).

> Turning on RLS is the first thing I do after creating a table, not the last.

## Related Pages

- [[backend-and-data/authentication|Authentication]]
- [[backend-and-data/apis-and-environment-variables|APIs and Environment Variables]]
- Showing the data on screen: [[frontend-development/react-native-components|React Native Components]]
