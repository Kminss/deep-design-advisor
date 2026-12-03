# deep-design-advisor

A Claude Code skill that reviews what you are about to build — before you build it.

Most rework does not come from bad code. It comes from decisions made early without noticing what they lock in: an order state that cannot express partial refunds, data you only start collecting after it is too late, a product you want to sell that your content structure cannot represent. This skill looks for those decisions while they are still cheap to change, and records what you chose and why.

## What it does

1. **Context first.** Asks what it needs to judge (the real problem, scale, who operates it) — one question at a time, each with a recommended answer. It reads your codebase instead of asking what the code can tell it.
2. **Blind-spot audit.** Looks through business, user flow, operations, data, technical, regulation, and "XY problem" lenses. Each finding is rated by how hard it is to reverse and how likely it is, and explained as a concrete scenario.
3. **Evidence.** Checks the facts that matter against official docs and primary sources, with links. Unconfirmed facts are marked as such; legal and tax questions are flagged for a professional.
4. **Options.** Two or three real alternatives in a comparison table, with one recommendation — or a single path when there is only one.
5. **Decision and ADR.** Asks only the questions that change the design. When a decision is hard to reverse, surprising without context, and had a real rejected alternative, it drafts an Architecture Decision Record and saves it after you confirm.

It does not write implementation code until you say so. If there is nothing wrong with your plan, it says that.

Domain checklists are loaded only when relevant: commerce, auth and permissions, notifications, data and privacy, data collection and analytics, AI features, mobile apps, and monetization. Region-specific rules live in separate regulation packs.

## Install

**As a Claude Code plugin**

```text
/plugin marketplace add Kminss/deep-design-advisor
/plugin install deep-design-advisor@deep-design-advisor
```

**As a plain skill with the [skills CLI](https://github.com/vercel-labs/skills)** — installs only the skill folder:

```bash
npx skills add Kminss/deep-design-advisor -a claude-code
```

This installs into the current project (`./.claude/skills/`). Add `-g` to install for your user instead.

**As a plain skill, manually** — copy or symlink the skill folder into your skills directory:

```bash
git clone https://github.com/Kminss/deep-design-advisor.git
ln -s "$PWD/deep-design-advisor/skills/deep-design-advisor" ~/.claude/skills/deep-design-advisor
```

## Use

Describe what you plan to build and ask for a review:

- "Review this plan before I start: …"
- "I'm going to add coupons with first-come limits using a Redis lock. What am I missing?"
- "Should we use WebSockets or SSE for notifications?"
- Share a design doc: "Here's the spec for the new reporting dashboard. Anything I've overlooked?"

Or call it directly. The name depends on how you installed it:

- Plugin: `/deep-design-advisor:deep-design-advisor` (plugin skills are namespaced as `plugin:skill`)
- Plain skill: `/deep-design-advisor`

It replies in the language you write in.

## Configure (optional)

The skill works without configuration. To adapt it, add a short block to your `CLAUDE.md` (global or per project). Anything you specify there overrides the defaults.

```markdown
## deep-design-advisor
- ADRs: write to docs/adr/ in each repo, numbered 0001, using the repo's README format.
- Team projects: repos under ~/work/ are company projects.
- Region: South Korea (use the kr regulation pack).
- Production DB / analytics warehouse: read-only queries allowed without asking.
- Case log: ~/notes/design-misses.md
```

Defaults when nothing is configured:

| Setting | Default |
| :--- | :--- |
| ADR location | The repo's existing ADR folder and its conventions; otherwise asks you |
| ADR format | The repo's format; otherwise [templates/adr.md](skills/deep-design-advisor/templates/adr.md) |
| Team vs personal project | Inferred from the repo (several commit authors, organization remote); asks if unclear |
| Region | Unknown — regional regulation is flagged as unchecked |
| Production data | Read-only, and only after asking |
| "We missed this" case log | Asks where to write; never written into the skill folder |

## Regulation packs

Checklists stay region-neutral. Concrete rules for a region live in `skills/deep-design-advisor/references/regulations/<region>.md`. South Korea is available now. Packs are summaries with sources and a check date — **not legal advice**. See [regulations/README.md](skills/deep-design-advisor/references/regulations/README.md) for how to add one.

## Contributing

Useful contributions, roughly in order:

1. **Missed cases.** "We built X, and later had to change Y because Z." If no checklist question would have caught it, propose one. Please remove anything confidential.
2. **Regulation packs** for other regions, following the pack format.
3. **New domain checklists**, written as questions, each tagged with how hard it is to reverse.

Keep checklist items as questions that change a design decision, not general best practices.

## License

[MIT](LICENSE)
