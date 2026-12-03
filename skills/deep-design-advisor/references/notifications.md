# Notifications checklist (push, SMS, email, messaging apps, in-app)

Legend: [high] / [medium] / [low] = how hard it is to change later.

## Classification and consent
- [high] Are transactional messages (order, shipping) separated from marketing messages (events, coupons), with separate sending paths? Marketing messages usually require opt-in consent.
- [high] Do you store consent state and its history (when, which channel, opt-in / opt-out) per recipient and channel? Many regulations require periodic re-confirmation or notices on opt-out, and those run off these dates.
- [medium] Is consent collected per channel (push / SMS / email)?
- [medium] Do marketing messages carry the required disclosures (sender identity, an easy opt-out)? Are there quiet hours in your region that need separate consent?
- If a regulation pack exists for the user's region (`regulations/<region>.md`), read its notifications section.

## Delivery reliability
- [high] Are sends processed through an async queue? On provider outages, do you retry — and do retries cause duplicate sends?
- [medium] Do you batch or throttle so the same event does not send several messages in a short time?
- [medium] Do you record delivery results (sent, failed, opted out) so support can answer "I never got the notification"?
- [medium] For bulk sends, have you calculated the provider's rate limits and per-message cost?

## Content and operations
- [medium] Is message copy hard-coded or managed as templates? Some channels (e.g. business messaging on chat apps) require template pre-approval that takes days, and may forbid any marketing content in transactional templates. Put that review time into launch and copy-change schedules.
- [medium] Does the deep link opened by a push work across app versions?
- [low] If real-time notifications are needed, is there a reason for the transport (polling / SSE / WebSocket)? Have you checked concurrent-connection scale and infrastructure limits (proxy idle timeouts, etc.)?
