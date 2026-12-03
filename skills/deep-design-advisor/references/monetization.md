# Monetization checklist (ads, in-app product structure, pricing, registering a business)

Use when deciding the revenue model of an app or product. For pricing, coupons, and promotions inside an existing commerce business, use commerce.md instead.
Legend: [high] / [medium] / [low] = how hard it is to change later.

## What exactly is being sold
- [high] What do users actually pay for (the unit of sale)? Can the current data, asset, and content structure switch that unit on and off by itself? (Example: if you want to sell outfits but the art is drawn as "character already wearing the outfit", you cannot sell outfits separately.)
- [high] What is the product structure (individual items / bundles or packs / one-time unlock / subscription / consumable currency)? Using one structure keeps ownership checks, the store screen, and the data simple.
- [high] Without a server, consumable products (coins, credits) cannot be preserved or restored across devices. Non-consumable purchases can be restored by the app store.
- [medium] Have you written down exactly what stays free? "Free forever" makes users expect compatibility with everything added later.
- [medium] Have you checked how similar products price (one-time, subscription, price range)?

## Ads
- [high] Where will ads actually be shown? On iOS, ads are allowed only in the main app binary, not in widgets, extensions, or notifications (App Review Guidelines 2.5.18). If users rarely open the app, impressions will be close to zero.
- [medium] Have you compared expected revenue (impressions × eCPM) with what ads bring along: ad SDKs, tracking consent prompts, consent banners in some regions, privacy policy and label changes, and screen space taken from the product?
- [medium] If the goal is to validate demand, can you measure the same thing (installs, retention) without ads?
- [medium] Kids categories and young audiences restrict third-party ads (App Review Guidelines 1.3, 5.1.4).

## Store agreements and product setup
- [high] In-app product IDs cannot be reused once used, even after deletion. Is your internal item ID separate from the store product ID?
- [medium] Selling requires a paid-apps agreement plus tax and bank information; some regions require a business registration number. Is that in the launch schedule?
- [medium] In the EU, developers must declare trader status under the Digital Services Act. Monetizing (ads or sales) can count toward being a trader, and a trader's address, phone, and email are shown on the store.

## Business registration and tax (individual developers)
- [medium] What is the real reason for delaying business registration (paperwork / employer's side-job policy / health-insurance or dependent status / other)? The answer decides whether "ads are fine but selling is not" actually holds — ad income is usually taxable income too.
- Do not state tax conclusions. Rules on when registration is required and how ad income is classified vary by country; mark them "needs professional confirmation" and make dependent options conditional. The user's regulation pack may cover them.

Sources (checked 2026-12-03): [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) (2.5.18, 3.1.1, 1.3, 5.1.4) · [In-app purchase information](https://www.developer.apple.com/help/app-store-connect/reference/in-app-purchases-and-subscriptions/in-app-purchase-information) · [EU DSA trader requirements](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/)
