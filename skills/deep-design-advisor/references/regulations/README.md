# Regulation packs

The domain checklists are region-neutral: they only say "check the regulation in your region".
A regulation pack adds the concrete rules for one region, so the skill can ask sharper questions.

**These packs are not legal advice.** They are summaries, often from secondary sources, checked on a stated date. Laws change. When a rule affects a decision, confirm it against the primary source and, where it matters, with a professional.

## Available packs

| Region | File | Last checked |
| :--- | :--- | :--- |
| South Korea | [kr.md](kr.md) | 2026-12-03 |

## How the skill picks a pack

The skill uses a pack when the user's region is known — from the user's or project's instructions (e.g. a line in `CLAUDE.md` such as "Region: South Korea") or from the conversation. If no pack exists for that region, it says that regional regulation has not been checked.

## Adding a pack

1. Name the file with the region code, e.g. `us.md`, `eu.md`, `jp.md`.
2. Use the same section names as the checklists it extends (`Commerce`, `Notifications`, `Privacy`, `Mobile apps`, `Monetization`), so the skill can find the relevant part.
3. For every rule, give: the law or official guidance and article, a one-line summary, and a **design impact** line (what to store, show, or decide because of it).
4. Link a source for every rule. Mark rules taken only from secondary sources, and rules you could not confirm.
5. Put the date you checked at the top, and add the pack to the table above.
6. Mark industry-specific rules with the industry (e.g. "cosmetics", "finance") so they are not applied to everyone.
