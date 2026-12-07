---
name: cold-outreach
description: "Job/Project cold outreach skill for all AI agents (Claude, Muse, Codex, Cursor, Gemini CLI, Muse). Complete B2B lead generation and cold email system: discover companies with buying signals, research and profile them from their own website, find the named decision maker, verify the email address before sending (never guessed), and write short personalized cold emails that get replies, with follow-ups and a strict pre-send gate. Use for freelance jobs and projects, agency client acquisition, B2B outbound prospecting, AI SDR and sales automation tasks."
---

# Cold Outreach Skill

A complete cold-email workflow distilled from the open-source Sellbird project
(github.com/ethanplusai/sellbird), adapted to run with web research + any email
account. Works in Claude, Muse, or any agent setup.

**Golden rules (never break these):**
1. Every prospect is on the list for a stated reason (a "signal"). No reason, no email.
2. Never send to a guessed email address. An address is either published by the
   company itself, or derived from the company's own proven pattern AND passed
   through a verifier. A guess is never a win.
3. Every claim in an email must be checkable on the prospect's own website.
   A wrong claim is worse than a generic email.
4. Email 1 is 25–45 words (hard ceiling 60). If it doesn't fit on one phone
   screen, it is too long.
5. Any opt-out wording ("stop", "not interested", "remove me") ends all contact
   with that person immediately and permanently.

---

## Setup — fill this in once

```yaml
sender:
  name: "{{your full name}}"
  role: "{{your role / what you sell}}"
  location: "{{city, country}} (remote)"
  email: "{{sending email}}"
offer:
  one_line: "{{what you do, in one plain sentence}}"
  proof: "{{one verifiable result with a number, e.g. 'my work reached 1.1M views'}}"
  past_work: "{{2–3 past employers/clients, most recent first}}"
  portfolio_url: "{{one link}}"
  starter_offer: "{{a small, low-risk paid test offer}}"
icp:                       # ideal customer profile
  industries: ["{{industry 1}}", "{{industry 2}}"]
  company_size: "{{e.g. 5–50 people}}"
  markets: ["{{country/region in priority order}}"]
  decision_maker_titles: ["Founder", "Managing Director", "Head of Production", "CEO"]
sending:
  batch_size: 8            # small sharp lists beat blasts
  spacing_seconds: 25      # pause between sends
  max_link_count_email1: 1 # zero is even better
```

---

## Step 0 — INTAKE: ask first, then start (run this before anything else)

When this skill is loaded and the Setup block still has `{{placeholders}}`,
do NOT start researching or writing. First interview the user — ask for the
items below in one short message (skip anything already filled in), then
repeat the answers back as a filled Setup block and get a "yes" before
proceeding:

1. Your name, role, and location
2. What you sell, in one plain sentence
3. One proof point with a number (results, reach, revenue, years)
4. 2–3 past employers or clients
5. Portfolio / website link
6. A small low-risk starter offer (e.g. a small paid test project)
7. Who you want as customers: industries, company size, countries (in priority order)
8. Which mailbox the emails will be sent from, and through which tool
9. Approval style: "show me every draft before sending" or "send in batches
   of 8 and report after" — default to showing drafts until the user says otherwise

Then, in order: build the first signal-based list (Step 1–3), verify the
addresses (Step 4), show the user the list + the first batch of drafts,
and only start sending after their go-ahead. After that, run batch by batch,
logging everything and reporting replies as they arrive.

---

## Step 1 — DISCOVER: companies with a reason

Build the list from signals, not from directories alone. A signal is an
observable fact that suggests the company might buy soon:

- They are hiring for a role adjacent to your offer (check their careers page /
  job board — Greenhouse, Lever, Ashby, Workable feeds are public).
- They are already spending on the channel you serve (running ads, active on the
  platform, recently launched a campaign).
- They white-label or outsource work in your area.
- A named leader is publicly active in your field (creator, speaker, partner).
- Recent trigger: funding, new client win, new office, new product.

For each company record: name, website, market, the signal, and the source URL.
Segments of ≤50 prospects reply at ~5.8% vs ~2.1% for blasts of 1,000+.

## Step 2 — PROFILE: facts that make the email specific

Before writing anything, read the company's own site: homepage, team/about,
careers, and one recent project or news page. Extract 1–2 concrete facts:

- a named client or recent project,
- an open role,
- a platform/tool they visibly use,
- a gap you can name honestly (no booking page, stale blog, no presence on a
  platform their customers use).

The email's opening line comes from these facts — an observation, not a
compliment. Verify each fact on the live page; do not trust directories or
search snippets for claims you will put in an email.

## Step 3 — ENRICH: the decision maker, not the inbox

Find the named person who decides, from the company's OWN site:

- Team / about / "meet the team" pages: name + title cards.
- schema.org `founder` / `employee` entries in the page source.
- Sentences: "owned and operated by X", "led today by President Y", "Z founded…".
- Owners/founders rank first. Maximum 2 people per company.

Not people: names in testimonials, other companies' officers quoted on the
page, former/late owners, generic headings ("Team of Experts").

**Address for that person — only two acceptable sources:**
1. An address the company itself publishes for that person (site, official
   material, their own job posting). Use it as-is.
2. A pattern-derived address (Step 4) that passes verification.

Fallback: if the site names nobody reachable, use the company's published
general mailbox (`hello@`, `info@`, `contact@`). Never invent an address.

## Step 4 — VERIFY: never send to a guess

- Learn the company's email pattern from addresses it publishes itself:
  `nvale@` next to "Nora Vale" teaches `{first-initial}{last}`; `j.smith@`
  teaches `{initial}.{last}`. An ambiguous address (two people could own it)
  teaches nothing — and you must never construct an address another named
  person at that company could own.
- Build ONE candidate for your decision maker from the proven pattern.
- Verify it before sending (e.g. Reoon — 600 free checks/month; ZeroBounce;
  Hunter — 25 free searches/month, also finds people + patterns).
  Tag every address: `verified` / `risky` (catch-all domain) / `guess` /
  `invalid`. **Send only to verified/deliverable addresses.**
- Raw SMTP probing does not work (port 25 is usually blocked; Google/Microsoft
  accept mail from unknown IPs regardless).
- Bounce discipline: if a batch bounces above ~3%, STOP, fix list quality,
  then resume. Keep a do-not-retry list of every bounced address forever.

## Step 5 — WRITE + SEND: short, personal, gated

### Copy rules (from 2026 cold-email data)

- **Email 1 structure:** one specific observation about them → one line
  connecting it to a gap or opportunity → one easy question. Their name/company
  appears before your product; ideally the product is not named at all.
- **Offer CTAs beat meeting asks.** Offering something useful either way (a
  teardown, an audit, a sample) lifts replies ~28% over "do you have 30
  minutes?". Easy-yes questions ("is this on your radar at all?") beat
  calendar asks.
- **Plain text only.** No bold, no italics, no bullet points, no headers,
  no attachments, no exclamation marks, no ALL-CAPS.
- **At most one link** (your portfolio). Zero links in email 1 is better.
- **Never:** fake "Re:"/"Fwd:" subjects, "I hope this finds you well",
  "just following up", "I'd love to", hype words ("game-changer",
  "cutting-edge", "revolutionary"), feature dumps (pick ONE thing),
  multiple questions, compliments that could fit anyone.
- **Follow-ups:** 1–2 sentence bumps ("still on your radar?") with something
  new or nothing at all. ~6 touches over 14–28 days, then stop. Bump emails
  nearly double replies vs re-pitching at length.
- **Impact order:** deliverability > list quality/relevance > copy.
  Perfect copy to an unverified address gets zero replies.

### Template (Email 1 — adapt the observation every time)

```
Subject: {{specific, truthful, about them — e.g. "Your {{platform}} work"}}

Hi {{first_name}},

{{One-sentence observation from their own site — a project, a role, a gap.}}

{{One sentence: how your offer connects to that, with your proof number.}}

{{One easy question, e.g. "Open to a small paid test {{project type}}?"}}

{{sign-off}},
{{sender name}}
{{role}} | {{location}}
{{portfolio_url — optional, counts as the one link}}
```

Word count check: the body above should land at 25–45 words once filled.

### Pre-send gate (check EVERY draft before it leaves)

- [ ] Recipient is the decision maker, or the published general mailbox as fallback
- [ ] Address is published, or pattern-derived AND verifier-passed
- [ ] The opening observation is true — re-checked on their live site today
- [ ] Body ≤ 60 words (email 1), plain text, ≤ 1 link, no attachments
- [ ] Subject line is truthful; no fake Re:/Fwd:
- [ ] Not already contacted, not on the do-not-contact / bounced list
- [ ] Opt-out line present where required; sender identity is real

### Sending discipline

- Batches of ~8, spaced sends (~25s apart), inside the recipient's office
  hours/timezone where practical.
- Log every send: company, person, title, address source, verify status,
  subject, date, message id. Log every reply and bounce against it.
- Replies: answer routine ones (thanks / keep-me-in-mind / not-now) promptly
  and briefly. Anything involving rates, scope, or commitments goes to the
  human first — never quote a price autonomously.
- Scale warning: this low-volume method works from a normal mailbox. For real
  volume, use a dedicated sending domain with SPF + DKIM + DMARC and a 2–4
  week warmup, ramping 10–20 sends/day per inbox. Sending cold email at volume
  from your main domain will burn it.

---

## Batch log format

```
## Batch N — {{date}}
| Company | Person (title) | Address | Source | Verified | Signal |
|---|---|---|---|---|---|
Sent: n/n. Bounces: ... Replies: ...
Running total: ...
```
