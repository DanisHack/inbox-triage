# inbox-triage

A Claude Code skill that triages your Gmail inbox. It categorizes mail into four buckets, drafts replies to the routine stuff, and gives you a short summary of the 3–5 things that actually need your attention.

It never sends, deletes, or archives anything. Drafts only.

## What it does

When you run it, the skill:

1. Reads your recent Gmail inbox (last 24–48 hours of threads).
2. Sorts each message into one of four buckets:
   - **Needs a decision** — requires your judgment, can't be auto-replied.
   - **Routine** — has an obvious reply you'd send 9 times out of 10.
   - **FYI** — informational, no response needed.
   - **Noise** — zero value (spam, cold outreach, promos).
3. Creates Gmail drafts for the routine bucket. Does not send them.
4. Prints a summary you can scan in under a minute.

That's it. One inbox, one pass, then it stops.

## Install

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working.
- A Gmail account connected to Claude Code via the Gmail MCP connector.

### Connect Gmail

If you haven't connected Gmail to Claude Code yet:

1. Open Claude Code.
2. Go to Settings (or type `/settings`).
3. Under Integrations / MCP Connectors, connect your Gmail account.
4. Verify it's working: ask Claude "list my recent emails" — if it responds with email content, you're set.

### Add the skill

Clone this repo and register the skill with Claude Code:

```bash
# Clone the repo
git clone https://github.com/DanisHack/inbox-triage.git

# Add the skill to Claude Code
# Option A: Copy SKILL.md to your Claude Code skills directory
cp inbox-triage/SKILL.md ~/.claude/skills/inbox-triage.md

# Option B: Or point Claude Code at this repo's SKILL.md directly
# (check Claude Code docs for the latest way to register external skills)
```

## Run

In Claude Code, say any of:

- `/inbox-triage`
- "triage my inbox"
- "check my email"
- "what needs me in my inbox"

The skill will read your inbox, categorize everything, draft replies to routine messages, and print a summary.

## Example output

Here's what a typical run looks like on a morning with 10 threads:

```
## Inbox Triage

**10 new threads reviewed** | June 30, 2026

### Needs You (3 items)
- **Partnership proposal — revenue share terms** — alice@partner.co wants your review of 70/30 split terms by Friday.
- **Should we hire the contractor?** — sarah@team.co asking whether to proceed at 20% over budget.
- **Board deck review** — mark@investor.vc requesting two changes to Q2 deck before board meeting.

### Drafted Replies (2 items)
- **Re: Invoice #4821 — confirming receipt** — Acknowledged, no action needed. *(draft saved, not sent)*
- **Re: Project timeline** — Confirmed the 15th deliverable date. *(draft saved, not sent)*

### FYI (3 items)
- **[repo] New issue: Fix typo in README** — Minor typo report on GitHub.
- **Reminder: Team standup tomorrow at 9am** — Calendar reminder.
- **Your June payout has been initiated** — Stripe payout of $12,340 arriving in 2 days.

### Noise (2 items)
Skipped 2 messages (promotional offer, unsolicited cold outreach).
```

Drafts are saved in Gmail but nothing has been sent. Review them before sending.

<!-- PLACEHOLDER: Real before/after
     Replace the example above with a real run from YOUR inbox.
     Show the raw state ("42 unread, no idea what matters") and the
     triage output. Blur or redact sensitive details, but keep it real.
-->

## Customize

The categorization rules live in `SKILL.md` under Step 3. You can add your own rules to the placeholder section:

```markdown
<!-- PLACEHOLDER: Your custom rules -->
- "Emails from @importantclient.com → always needs-a-decision"
- "Emails from accounting@mycompany.com → always routine"
- "Subject contains 'unsubscribe' or 'webinar' → noise"
```

Custom rules are checked before the default flowchart, so they take priority.

## Safety

The skill follows strict safety rules:

- **Never sends email.** Only creates drafts.
- **Never deletes or archives.** Only reads.
- **Never modifies existing messages.**
- When unsure, escalates to "needs a decision" rather than auto-drafting.
- If you ask it to send a draft, it will confirm the specific draft and recipient first.

## What this does NOT do

This skill is a single instrument. It triages one inbox, one time, then stops. Here's what it deliberately does not do:

- **No memory across runs.** It doesn't remember what it triaged last time, what you corrected, or what rules you wish it had learned. Every run starts fresh.
- **No scheduling or background running.** It doesn't run on its own. You invoke it, it runs, it's done. There is no cron, no polling, no "check my inbox every morning."
- **No calendar, tasks, or other integrations.** It reads Gmail and writes Gmail drafts. It doesn't check your calendar for conflicts, create tasks, update a CRM, or talk to any other tool.
- **No cross-skill coordination.** It doesn't hand off work to other skills or receive instructions from them. It's self-contained.
- **No learning or adaptation.** It doesn't get better over time. If you want different categorization rules, you edit them in SKILL.md yourself.

The gap between "I triaged my inbox once" and "my inbox is handled" is orchestration — sequencing runs, remembering context between them, integrating with other tools, and running without being asked. Orchestration is a system, not a single skill. This skill does the single-pass triage well. Closing that gap requires building around it, not inside it.

## License

MIT
