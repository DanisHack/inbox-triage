# Sample Inbox — Test Fixture

This file shows a realistic set of inbox messages and the expected triage output.
Use it to verify the skill is categorizing correctly.

## Input: 10 sample threads

### Thread 1
- **From:** alice@partner.co
- **Subject:** Partnership proposal — revenue share terms
- **Body:** Hi, following up on our call. We'd like to propose a 70/30 split on the first year with a renegotiation clause at 12 months. Can you review the attached terms and let me know your thoughts by Friday?

### Thread 2
- **From:** bob@vendor.com
- **Subject:** Re: Invoice #4821 — confirming receipt
- **Body:** Got it, thanks. Payment will process in net-30 as usual. Let me know if you need the receipt sooner.

### Thread 3
- **From:** notifications@github.com
- **Subject:** [repo] New issue: Fix typo in README
- **Body:** User xyz opened a new issue on your-repo/project. "There's a typo in the installation section."

### Thread 4
- **From:** sarah@team.co
- **Subject:** Should we hire the contractor?
- **Body:** I interviewed the backend contractor we discussed. Strong technical skills, available immediately, but asking 20% above budget. Want to proceed or keep looking?

### Thread 5
- **From:** calendar@google.com
- **Subject:** Reminder: Team standup tomorrow at 9am
- **Body:** This is a reminder for your event "Team standup" on Tuesday at 9:00 AM.

### Thread 6
- **From:** deals@saasproduct.io
- **Subject:** Last chance! 50% off annual plans
- **Body:** Don't miss our biggest sale of the year. Upgrade to Pro and save 50% — offer ends midnight.

### Thread 7
- **From:** jen@client.com
- **Subject:** Re: Project timeline
- **Body:** Thanks for the update. The new timeline works for us. Can you confirm you'll have the first deliverable by the 15th?

### Thread 8
- **From:** no-reply@stripe.com
- **Subject:** Your June payout has been initiated
- **Body:** A payout of $12,340.00 has been initiated to your bank account ending in 4521. Expected arrival: 2 business days.

### Thread 9
- **From:** mark@investor.vc
- **Subject:** Board deck review
- **Body:** Got the Q2 deck. Two things: (1) the burn rate chart needs the runway projection added, and (2) can we move the customer acquisition slide before the financials? Let me know if you want to walk through it before the board meeting.

### Thread 10
- **From:** outreach@randomstartup.xyz
- **Subject:** Quick intro — would love to connect
- **Body:** Hi there! I'm the founder of RandomStartup. I came across your profile and think there's a lot of synergy between our companies. Would love to hop on a quick 15-min call this week.

---

## Expected Output

```
## Inbox Triage

**10 new threads reviewed** | last 24 hours

### Needs You (3 items)
- **Partnership proposal — revenue share terms** — alice@partner.co wants your review of 70/30 revenue split terms by Friday.
- **Should we hire the contractor?** — sarah@team.co asking whether to proceed with a backend contractor who's 20% over budget.
- **Board deck review** — mark@investor.vc requesting two changes to Q2 deck before board meeting.

### Drafted Replies (2 items)
- **Re: Invoice #4821 — confirming receipt** — Acknowledged, no action needed on your end. *(draft saved, not sent)*
- **Re: Project timeline** — Confirmed the 15th deliverable date. *(draft saved, not sent)*

### FYI (3 items)
- **[repo] New issue: Fix typo in README** — Minor typo report on GitHub, non-urgent.
- **Reminder: Team standup tomorrow at 9am** — Calendar reminder, no action needed.
- **Your June payout has been initiated** — Stripe payout of $12,340 arriving in 2 days.

### Noise (2 items)
Skipped 2 messages (promotional offer, unsolicited cold outreach).
```

Drafts are saved in Gmail but nothing has been sent. Review them before sending.
