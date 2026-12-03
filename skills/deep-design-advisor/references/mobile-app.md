# Mobile app checklist (native, webview, in-app purchases)

Legend: [high] / [medium] / [low] = how hard it is to change later.

## Releases and versions
- [high] Old app versions keep running until users update. When the server API changes, do old versions still work? Is there a forced-update mechanism?
- [medium] Is app review time (days) in the schedule? Have you separated what can be fixed without review (server config, webviews) from what cannot?
- [medium] Can features be turned on and off remotely (feature flags)?

## Webviews
- [medium] Are auth, payment, and deep-link handoffs between webview and native defined? When the webview sends users to an external payment or login page, how do they come back?
- [medium] Could webview changes run into store review policies (e.g. apps that only wrap a website)?

## In-app purchases (iOS rules checked 2026-12-03; check Google Play separately)
- [high] Unlocking features or content inside the app must use in-app purchase (App Review Guidelines 3.1.1). Physical goods or services consumed outside the app must use payment methods other than in-app purchase (3.1.3(e)).
- [high] Some storefronts allow alternative payment providers under special entitlements, usually with their own conditions (separate binaries, reduced but non-zero commission, reporting). Compare the savings with the ongoing build and review cost. Check the current rules for the storefront in question; the user's regulation pack may cover it.
- [high] Where is a purchase verified, and how is access revoked after a refund?
  - With a server: server-side verification plus App Store Server Notifications for refunds and subscription changes.
  - Without a server: StoreKit 2 on-device verification (`Transaction.currentEntitlements`) can handle ownership and refunds (unverified — confirm in Apple's docs before implementing). Add a server when scale calls for it.
- [medium] Do purchases restore after a device change or reinstall? How are purchases tied to accounts?
- [medium] When prices or bundles change, how are people who already bought treated?
- [low] Is the business and tax setup needed to sell (paid-apps agreement, tax forms, bank details) in the schedule?

## Offline and device
- [medium] What does the screen show with no or slow network? Are offline actions synced later?
- [low] Is there a fallback flow when permissions (location, notifications, photos) are denied?

Sources: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
