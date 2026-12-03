# Auth and permissions checklist

Legend: [high] / [medium] / [low] = how hard it is to change later.

## Accounts and identifiers
- [high] What identifies a user (email / phone number / internal ID)? Is it still the same person after they change email or phone number?
- [high] Can several social logins be linked to one account? What happens when the same email signs up through a different provider?
- [high] Can one person hold several roles (e.g. buyer and brand admin)? Separate accounts, or roles attached to one account?
- [medium] After deletion and re-signup, what happens to old data and benefits? (Re-signup coupon abuse.)

## Permission model
- [high] What is the unit of permission (role / organization or brand / individual resource)? Can it absorb a later request like "this staff member may only see this brand"?
- [high] Where is cross-organization data access blocked (in every API / in a shared layer)? One API that forgets the check is a data leak.
- [medium] Is there an audit log for permission changes and admin actions (who, when, what)?
- [medium] Do internal operators need to view as a customer (impersonation)? If so, how is it recorded and limited?

## Sessions and tokens
- [medium] When a password is changed, an account deleted, or a permission revoked, can existing sessions and tokens be cut immediately?
- [medium] Do web and app (including webviews) share authentication? Where are tokens stored?
- [low] Do you need a limit on concurrently logged-in devices?
