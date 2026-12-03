# Data collection and analytics checklist (external platforms, observations over time, metrics)

Use when the feature collects data from an outside platform (APIs, crawlers, webhooks), tracks values over time, or turns collected data into metrics and judgments.
Legend: [high] / [medium] / [low] = how hard it is to change later.

## Observations you can never get back
- [high] Which values can only be observed at the moment they happen (e.g. a post's views on day 1, a price at a given hour)? If the trigger to start collecting depends on a later event (approval, matching, a manual review), everything before that event is lost for good. Can collection start independently of that event?
- [high] If collection is delayed by the release plan (e.g. the collector change sits on a long-lived branch), how much irreplaceable data is lost in the meantime? Should that part ship first?

## Identity across sources
- [high] Can the same real-world item be found through several paths (search, tags, profiles, mentions, different APIs)? What is the stable identifier you merge on? Are path-specific IDs (short codes, URLs) able to change or collide?
- [high] Do you keep *how* and *when* each item was found (source, first seen, last seen) as its own records, rather than a single "source" field that can hold only one value?

## Observation history
- [high] Different sources return different fields. If you keep only the latest full row per day, can a later response with missing fields erase a value you already had? Store observations per metric, with value, time, and source.
- [high] Do you distinguish a real 0, a missing value, and "not applicable"? A missing value shown as 0 reads as "nobody cared".
- [high] Never fill gaps by copying a previous value or interpolating and then presenting it as an observation. If an exact observation for a point in time is missing, say so.
- [medium] How large will the history tables grow, and what is the retention period?

## Collection capacity and platform risk
- [high] What is the steady-state load: (items added per day) × (tracking window) re-collected every cycle? Does it fit the collector's capacity? When it does not fit, which items get priority?
- [medium] When capacity runs out, is the shortfall visible (delayed / failed status), or are items silently skipped?
- [medium] Do the platform's terms allow this collection? Is there a risk of rate limits or account bans, and what is the fallback?
- [low] Do media or file URLs from the platform expire (signed CDN URLs)? Do you need to store a copy?

## Metric validity
- [high] Is there a minimum sample size before showing a median, percentile, or "good / bad" verdict? Below it, withhold the verdict.
- [high] Are comparisons fair? Cumulative totals favor older items; compare at the same age (e.g. day 7 vs day 7). Avoid one combined score with arbitrary weights when reach and reaction can be shown separately.
- [medium] Selection bias: are items that were found late, or never matched, systematically excluded from the comparison group?
- [medium] Are thresholds and formulas versioned, so a past verdict can be explained after the rule changes?
- [low] Are day boundaries (time zone) defined for "day N"?

See also data-privacy.md for collecting data about people who are not your users.
