---
title: App Store Submission
date: 2026-12-12
tags:
  - launch
  - ios
---

I've submitted **Travel AI Pro** to the App Store, and it has gone through multiple versions. These are the steps I follow and the things that are easy to forget.

## What I Need Before Submitting

- [ ] An **Apple Developer Program** membership
- [ ] An app record in **App Store Connect** with the app's name and bundle ID
- [ ] **Screenshots** for the required iPhone sizes
- [ ] An **app icon** (1024 × 1024, no transparency)
- [ ] A **privacy policy URL** and a **support URL**
- [ ] The **privacy "nutrition label"** answers about what data the app collects
- [ ] A **demo account** for the reviewer if the app needs sign-in

For Travel AI Pro, I host the privacy policy, terms, and support pages on a simple website, built the same way as in [[launch-and-growth/publishing-with-github-pages|Publishing a Website with GitHub Pages]].

## Building and Uploading With EAS

Expo's **EAS Build** makes the app file in the cloud, and **EAS Submit** uploads it to App Store Connect ([Expo docs](https://docs.expo.dev/submit/ios/)):

```bash
eas build --platform ios --profile production
eas submit --platform ios
```

After it uploads, the build shows up in **TestFlight** first, where I test it one more time ([[testing-and-debugging/testing-on-real-devices|Testing on Real Devices]]).

## The Review

1. In App Store Connect, I attach the build to the new version and fill in **"What's New."**
2. I click **Submit for Review**.
3. Apple reviews it, usually within a few days.

## Reasons Apps Get Rejected (and How I Avoid Them)

Apple's [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) are long, so these are the ones I watch most:

| Problem | How I avoid it |
|---|---|
| App crashes or has broken features | Full test pass in TestFlight |
| Reviewer can't sign in | Add a working demo account in the review notes |
| Subscription terms aren't clear | Show the price, length, and links to Terms and Privacy on the paywall |
| No way to delete an account | Add "Delete account" in Settings ([[backend-and-data/authentication|Authentication]]) |
| Screenshots don't match the app | Take new screenshots every version |

> A rejection isn't the end. I read the message, fix that one thing, reply in App Store Connect, and resubmit.

## Related Pages

- [[launch-and-growth/subscriptions-with-revenuecat|Subscriptions with RevenueCat]]
- [[launch-and-growth/marketing-with-short-videos|Marketing with Short Videos]]
- [[tools-and-setup/expo-and-react-native|Expo and React Native]]
