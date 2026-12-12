---
title: Subscriptions with RevenueCat
date: 2026-12-12
tags:
  - launch
  - monetization
---

To charge for premium features, an iPhone app has to use Apple's **in-app purchase** system. Setting that up directly is complicated, so I use **RevenueCat**, a service that handles purchases and tells my app whether the user is subscribed ([RevenueCat docs](https://www.revenuecat.com/docs/)).

## Key Words

| Term | Meaning |
|---|---|
| **Product** | One thing to buy, like "Pro Monthly," created in App Store Connect |
| **Entitlement** | What the user unlocks, like `pro` |
| **Offering** | The set of products shown on the paywall |
| **Paywall** | The screen that shows the plans and the buy button |
| **Sandbox** | Apple's test mode, where purchases are free |

## How the Pieces Connect

```
App Store Connect products → RevenueCat (products + entitlement) → my app's paywall
```

1. Create the subscription products in **App Store Connect**.
2. Add the same products in **RevenueCat** and attach them to an entitlement called `pro`.
3. Put them in an **offering** that the paywall shows.

## In the App

```javascript
import Purchases from 'react-native-purchases';

// Show the plans
const offerings = await Purchases.getOfferings();

// Buy one
const { customerInfo } = await Purchases.purchasePackage(selectedPackage);

// Check access anywhere
const isPro = customerInfo.entitlements.active['pro'] !== undefined;
```

I check the **entitlement**, not the product. That way, if I add a yearly plan later, the code that unlocks features doesn't change.

## What Apple Requires on the Paywall

Based on the [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), my paywall shows:

- [ ] The **price** and **billing period** (for example, "$4.99 / month")
- [ ] What the user gets
- [ ] A **Restore Purchases** button
- [ ] Links to the **Terms of Use** and **Privacy Policy**

## Testing Purchases

I sign in with a **sandbox tester** account on my iPhone and buy through a TestFlight build. Sandbox subscriptions renew much faster than real ones, so I can test a renewal in minutes. This is part of my checklist in [[testing-and-debugging/testing-on-real-devices|Testing on Real Devices]].

## Related Pages

- [[launch-and-growth/app-store-submission|App Store Submission]]
- Who pays and why: [[planning-and-ideas/target-users-and-personas|Target Users and Personas]]
