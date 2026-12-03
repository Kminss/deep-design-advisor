# Commerce checklist (orders, payments, coupons, inventory, refunds, settlement)

Legend: [high] / [medium] / [low] = how hard it is to change later. Skip items that do not apply.

## Orders and payments
- [high] What states does an order go through? Can partial cancellation, partial refund, and exchange be expressed as states? (Order states spread into data, reports, and support screens, so they are hard to change later.)
- [high] What happens if payment is approved but order creation fails? (Money taken, no order → do you need reconciliation and automatic cancellation?)
- [high] How do you prevent double charging when the same payment request arrives twice (double click, retry, duplicate payment-gateway webhook)?
- [medium] Are the order of price calculations (item price, discounts, coupons, points, shipping) and the rounding rules defined in one place?
- [medium] Do you snapshot product name, price, and options at order time? (Otherwise editing a product rewrites past orders.)

## Coupons and promotions
- [high] If an order that used a coupon is cancelled or partially refunded, is the coupon restored? How is the discount split across items for refunds?
- [medium] For first-come or limited-quantity coupons, how do you prevent over-issuing under concurrent load?
- [medium] What are the stacking rules between coupons, and between coupons, points, and instant discounts?
- [low] Do you record who bears the cost (platform, brand, seller)? Settlement needs it.

## Inventory
- [high] When is stock deducted (cart / payment start / payment complete)? When is it restored if the user abandons payment?
- [medium] How is stock computed for options and bundles?
- [medium] Is stock shared with other channels (other marketplaces, offline stores)?

## Cancellation, refund, exchange
- [high] For each shipping stage, is it defined whether cancellation is allowed and who handles it (automatic / manual by support)?
- [medium] Who pays return shipping, and how is it deducted?
- [medium] Is there a retry path when a refund fails (bad account details, payment-gateway outage)?

## Settlement (marketplace or multi-brand setups)
- [high] What is the settlement basis date (payment date / purchase-confirmed date)? How is the history of commission-rate changes kept?
- [medium] How are refunds that happen after settlement offset?

## Regulation
- [high] Consumer-protection law in your region usually sets a cancellation/withdrawal period and conditions where withdrawal can be restricted. Can you compute the deadline from the data you store (e.g. when the contract terms were delivered and when goods were delivered)?
- [high] Record-retention rules usually require keeping transaction, payment, and complaint records for years — even after account deletion. Are these stored separately from personal data that must be deleted? (See data-privacy.md.)
- [medium] Industry rules may restrict advertising claims (e.g. cosmetics, health products, finance). Do product pages, reviews, or AI-generated copy need a claims review before publishing?
- If a regulation pack exists for the user's region (`regulations/<region>.md`), read its commerce section.
