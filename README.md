# Job/Project — Cold Outreach Skills — All Agents

**AI cold email outreach skill for Claude, Muse, Codex, Cursor, Gemini CLI and every AI agent** — a complete B2B lead generation and outbound prospecting system in one `SKILL.md`: find companies with buying signals, research them, find the decision maker, verify the email address, and write personalized cold emails that get replies.

> One Markdown file that turns your AI agent into a disciplined outbound sales rep — for freelancers, agencies, consultants and founders who want clients, jobs and projects through cold email, without spam, guesswork or burned domains.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Skill: SKILL.md](https://img.shields.io/badge/Skill-SKILL.md-blue.svg)](SKILL.md)
[![Works with](https://img.shields.io/badge/Works%20with-Claude%20%7C%20Muse%20%7C%20Codex%20%7C%20Cursor-purple.svg)](#install)

---

## What is this?

This is an **agent skill** (a plain `SKILL.md` any AI agent can read and follow) that runs your **cold outreach** end to end:

1. **Lead generation with buying signals** — not directory dumps. Every prospect is on the list for a stated reason: hiring for an adjacent role, already spending on your channel, outsourcing your kind of work, a recent funding/client/launch trigger.
2. **Company research & profiling** — the agent reads the prospect's own website (homepage, team, careers, recent projects) and extracts the concrete facts that make an email specific.
3. **Decision-maker finder** — emails go to the named founder, managing director or head of department found on the company's own pages, not to a generic `info@` inbox (that is only the fallback).
4. **Email verification before sending** — the agent learns the company's own email pattern from addresses it publishes, builds one candidate, and verifies deliverability (Reoon / ZeroBounce / Hunter). **Guessed addresses are never sent to.** Bounce rate above ~3% stops the campaign until the list is fixed.
5. **Personalized cold email copywriting** — 25–45 word first emails built on 2026 cold email data: one real observation, one connection, one easy question, an offer CTA instead of a meeting ask, plain text, at most one link, and 1–2 sentence bump follow-ups.
6. **A strict pre-send gate** — every draft is checked before it leaves: verified address, true claims, word cap, link cap, no fake "Re:", no duplicates, no opted-out contacts.

The methodology is distilled from the open-source [Sellbird](https://github.com/ethanplusai/sellbird) outreach platform and battle-tested on a real 92-recipient freelance client-acquisition campaign.

## Who is it for?

- **Freelancers** who want jobs and projects from cold email instead of job boards
- **Agencies & consultants** doing B2B client acquisition and outbound sales
- **Founders & indie hackers** running their own lead generation
- **AI SDR / sales automation** builders who want a human-grade outreach playbook their agent can follow

## Install

**Claude Code / Muse skills folder:**

```bash
mkdir -p ~/.claude/skills/cold-outreach
cp SKILL.md ~/.claude/skills/cold-outreach/SKILL.md
```

**Claude.ai:** upload `SKILL.md` under Settings → Capabilities → Skills.

**Codex, Cursor, Gemini CLI, Windsurf, Muse, any other agent:** just give the agent the file — the entire cold outreach workflow (prospecting, enrichment, email verification, copywriting, follow-ups, reply handling rules) is self-contained Markdown.

## Setup (2 minutes, once)

Open [SKILL.md](SKILL.md) and fill in the **Setup** block: your name, what you sell, one proof point with a number, your portfolio link, and your ideal customer profile (ICP). Every draft the agent writes uses those values.

## What this skill refuses to do

- Send to guessed or unverified email addresses
- Invent claims about a prospect's business
- Quote prices or make commitments in replies without a human
- Keep emailing anyone who opts out — any wording counts, permanently
- Blast big lists — small, sharp, signal-based segments reply at ~5.8% vs ~2.1% for 1,000+ blasts

## Keywords

cold email · cold outreach · B2B lead generation · AI cold email · outbound prospecting · email verification · decision maker finder · personalized cold email · sales automation · AI SDR · lead generation for freelancers · client acquisition · cold email copywriting · email deliverability · Claude skill · agent skills · SKILL.md · Claude Code · Codex · outbound sales

## Credits

Methodology adapted from [Sellbird](https://github.com/ethanplusai/sellbird) by ethanplusai (AGPL-3.0) — an open-source outreach platform with excellent docs on signals, email verification and deliverability. This skill is an independent distillation in original words, not a fork of their code.

## License

MIT — see [LICENSE](LICENSE). Use it, adapt it, share it.
