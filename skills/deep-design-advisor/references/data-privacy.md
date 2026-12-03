# Data and privacy checklist

Legend: [high] / [medium] / [low] = how hard it is to change later.

## Data structure
- [high] Does data that gets edited or deleted need change history (prices, policies, states)? Will you be able to answer "what was the value back then?"
- [high] Is deletion a hard delete or a soft delete? If soft, is it filtered out of every query?
- [high] Are externally exposed IDs sequential, so others' records can be guessed?
- [medium] If this feature has to be rolled back, can the data migration be rolled back? If not, what is the backup and staged-rollout plan?
- [medium] Are you storing now the data that future reports will need? (Past data cannot be recovered later.)
- [low] In what time zone are timestamps stored, and how are day boundaries (midnight, month end) cut?

## Personal data about your own users
- [high] Are you collecting any new personal data fields? Are the purpose and retention period reflected in the privacy policy, with consent where required?
- [high] Are you passing personal data to outside vendors (messaging providers, analytics, shipping, payment, LLM providers)? Is it outsourced processing or a transfer to a third party? Their requirements usually differ. Is any of it stored or processed in another country (cross-border transfer rules)?
- [high] On account deletion or end of retention, do you separate data that must be destroyed from data other laws require you to keep (e.g. transaction records — see commerce.md)?
- [medium] Do sensitive values (phone, address, date of birth) stay out of logs, error trackers, and analytics tools?
- [medium] Do admin screens mask personal data and log who viewed or downloaded it?
- [medium] Is there a path to handle access, correction, and deletion requests?

## Personal data about people who are not your users
- [high] Are you collecting or displaying public data about people who never signed up (e.g. social-media posts, profiles, reviews)? "Public" does not always mean free to reuse: many jurisdictions limit processing to what the person could reasonably expect. Making it searchable, combining it, or keeping it after they delete it can cross that line. Needs professional confirmation.
- [high] What happens when the original is deleted or made private? Do you keep a copy, and for how long?
- [medium] Who inside the company can see it, and is it ever shown to customers or partners?

If a regulation pack exists for the user's region (`regulations/<region>.md`), read its privacy section.
