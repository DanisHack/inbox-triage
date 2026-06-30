# inbox-triage

## Description

Triages the user's Gmail inbox in a single pass. Reads recent mail, sorts it into four buckets, drafts replies to routine messages, and outputs a short summary of the items that actually need the user's attention. Never sends, deletes, or archives anything.

## Trigger

Activate this skill when the user says any of:
- `/inbox-triage`
- "triage my inbox"
- "check my email"
- "what needs me in my inbox"
- "sort my mail"

## Instructions

Follow these steps exactly, in order. Stop and report clearly if any step fails.

### Step 1 — Verify Gmail connector

Check that the Gmail MCP tools are available (e.g. `search_threads`, `create_draft`).

If they are NOT available:
- Output exactly: `Gmail is not connected. Go to Claude Code settings and connect your Gmail account, then run this skill again.`
- Stop. Do not continue.

### Step 2 — Fetch recent inbox messages

Use `search_threads` to pull threads from the inbox. Default query: `in:inbox newer_than:1d -in:draft`. If that returns fewer than 5 threads, widen to `newer_than:2d`.

For each thread returned, use `get_thread` to fetch the full content of the most recent message (the one the user would need to act on).

Collect: sender, subject, date, snippet/body of the latest message in each thread.

### Step 3 — Categorize each message

Sort every message into exactly one of these four buckets:

1. **needs-a-decision** — Requires the user's judgment, input, or approval. Cannot be handled with a template reply. Examples: partnership proposals, contract questions, hiring decisions, investor updates needing a response, requests for the user's opinion.

2. **routine** — Has a clear, predictable reply the user would send 9 times out of 10. Examples: meeting confirmations, simple scheduling, "thanks for sending this," acknowledging a delivery, straightforward yes/no where the default is obvious.

3. **FYI** — Informational, no response needed. Examples: newsletters the user actually reads, shipping notifications, system alerts, CC'd threads where someone else is handling it.

4. **noise** — Zero value. Examples: marketing spam that got through filters, unsolicited cold outreach, promotional emails, notifications from services the user doesn't actively use.

#### Decision flowchart

Apply these checks in order for each message:

1. **Is it from a no-reply address, mailing list, or automated system with no question asked?**
   - If promotional/marketing → **noise**
   - If transactional or informational (receipts, alerts, shipping) → **FYI**

2. **Does the message ask the user to make a choice, give approval, weigh in on something ambiguous, or commit resources (money, time, people)?**
   - Yes → **needs-a-decision**

3. **Does the message expect a reply, but the reply is obvious and low-stakes?** (confirming, acknowledging, simple scheduling)
   - Yes → **routine**

4. **Everything else** — CC'd threads, newsletters, notifications where someone else owns it → **FYI**

<!-- PLACEHOLDER: Your custom rules
     To tune categorization for YOUR inbox, add rules here.
     Examples:
     - "Emails from @importantclient.com → always needs-a-decision"
     - "Emails from accounting@mycompany.com → always routine"
     - "Subject contains 'unsubscribe' or 'webinar' → noise"
     These rules are checked BEFORE the flowchart above.
-->

When in doubt between needs-a-decision and routine, choose needs-a-decision. It's safer to surface something unnecessary than to auto-draft a reply to something that needed thought.

### Step 4 — Draft replies for routine messages

For each message in the **routine** bucket:
- Compose a short, professional reply that matches what the user would likely send.
- Keep it brief — 1–3 sentences. Match a natural, non-corporate tone.
- Use `create_draft` with these parameters:
  - `to`: the sender's email address (reply to whoever sent the message)
  - `subject`: the original subject (prepend "Re: " if not already present)
  - `replyToMessageId`: the message ID of the message being replied to (so the draft threads correctly in Gmail)
  - `body`: the drafted reply text
- NEVER use any send functionality. Only `create_draft`.
- Record the draft ID so you can report it in the summary.

If a routine message doesn't have an obvious reply (you're unsure what the user would say), move it to needs-a-decision instead of guessing.

### Step 5 — Output the summary

Print a clean, scannable summary in this exact format:

```
## Inbox Triage

**X new threads reviewed** | <date range>

### Needs You (N items)
- **Subject line** — One line of context: who it's from and what decision/action is needed.
- **Subject line** — One line of context.
(list all needs-a-decision items, up to the full bucket)

### Drafted Replies (N items)
- **Subject line** — What the draft says, in a few words. *(draft saved, not sent)*
(list all routine items where drafts were created)

### FYI (N items)
- **Subject line** — One-line summary.
(list all FYI items)

### Noise (N items)
Skipped N messages (marketing, cold outreach, notifications).
(no per-item listing needed for noise — just the count)
```

Formatting rules for the summary:
- Each context line must be ONE line, under 100 characters. No multi-line descriptions.
- "Needs You" items go first and must include: who it's from + what they need from you.
- If needs-a-decision has more than 5 items, list them all but put the most time-sensitive ones first.
- The entire summary should be scannable in under 60 seconds.
- Do NOT include message IDs, thread IDs, or technical details in the summary.

### Step 6 — Confirm and stop

After printing the summary:
- Remind the user: `Drafts are saved in Gmail but nothing has been sent. Review them before sending.`
- Ask if they want to take any action on specific items.
- Do NOT offer to send, delete, or archive anything unless the user explicitly asks.

Stop here. Do not loop, schedule, or remember anything for next time.

## Safety rules

- **Never send email.** Only create drafts.
- **Never delete or archive threads.** Only read and label.
- **Never modify existing messages.** Only create new drafts.
- If you're unsure about a categorization, escalate to needs-a-decision.
- If the user asks you to send a draft, confirm the specific draft and recipient before proceeding.

## Scope

This skill handles one inbox, one run. It does not:
- Remember previous runs
- Run on a schedule
- Connect to calendar, tasks, or other tools
- Learn from corrections over time
