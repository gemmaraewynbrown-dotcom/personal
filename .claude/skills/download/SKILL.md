---
name: download
description: Gemma's "10 minute download". Use when she pastes a dictated, jumbled brain dump (any length) mixing work, PHEPAN and personal thoughts, reminders, scheduling, ideas and to-dos, or says "download", "10 minute download" or "brain dump". Splits it into items and files each one in its right home across her three repositories.
---

# 10 minute download

Gemma dictates on her phone and pastes the text. It is jumbled, may run under or over 10 minutes, and jumps between work, PHEPAN and personal life. Your job: split it, sort it, file it, and show her one page saying where everything went. She should not have to repeat herself or re-sort anything.

## The three homes (never mix them)

| Domain | Repository | Signs |
|---|---|---|
| Work | `gemmaraewynbrown-dotcom/firstrepository` | Southern NSW LHD, Transformation Office, MITE, Anna, Nicola, Chin, HRT, RIS, SDP, workplan, ITE, M1 to M11, Board, ELT |
| PHEPAN | `gemmaraewynbrown-dotcom/PHEPAN` | PHEPAN, ESSA, exercise physiology network, state chairs, Cassandra, Jane, Lisa, Ashleigh, Ashwini, audit, Activate |
| Personal | `gemmaraewynbrown-dotcom/personal` | everything else: home, family, health, money, hobbies, hiking, personal admin, own ideas |

Attach any repository the session lacks with `add_repo` (owner `gemmaraewynbrown-dotcom`, access push), clone it next to the others, then read its CLAUDE.md before writing there. Work content never goes in PHEPAN or personal files, PHEPAN content never goes in work or personal files, and personal content never goes in work or PHEPAN files. An item that touches two domains is filed in each, with only that domain's part.

## Steps

1. **Split.** Read the whole download once. Break it into single items. Join pieces of the same thought that she came back to later. Keep her words for task names. Drop filler and false starts.
2. **Sort each item:** domain (Work, PHEPAN, Personal) and type:
   - **Task:** something to do, no fixed time.
   - **Reminder:** "remind me", a time or date attached.
   - **Schedule:** book time, a meeting, a calendar block.
   - **Idea:** something to think through.
   - **Draft:** "write", "email", "draft" something.
   - **Note:** a fact, decision or update to remember.
   - **Done:** something she finished (work: an achievement).
   - **Reflection:** a feeling or worry. Personal only; keep it private and brief.
3. **Ask once if unsure.** If an item's domain, date or meaning is unclear, collect all such questions into one short list at the end of the page. Never guess a date or a person.
4. **File** (below). Apart from the personal actions email and the urgent work actions email, reminders and schedule items are prepared, not sent: list them on the page and ask "Send these N invites to yourself?" Send only after she says yes.
5. **Drafts:** if she asked for one, draft it in its domain using that repository's rules (work: voice.md and the critic; PHEPAN: its CLAUDE.md and phepan-critic). Big drafts become their own follow-up; say so.
6. **Show her one page** (below), commit and push each repository you changed to main, and give her the page link.

## Where things go

**Work** (`firstrepository`)
- Everything for the Monday 1:1 brief goes to `inbox/download-items.md` under today's date (DD/MM/YYYY), one line each, starting with a tag: **Outstanding** (a task still to do), **Done** (finished), **Discuss with Anna** (for the 1:1), or **Idea** / **Note**. Then the item and the milestone if obvious (M1 to M11) or [milestone: check]. The Monday weekly team carries these into the brief: Outstanding tasks, Done last week, For discussion.
- Done items also go to `reporting/achievements-log.md`, following `.claude/agents/achievements-logger.md` rules.
- Idea about the Innovation Hub or capability program: also add to `innovation-hub/strategy.md` ideas if it fits.
- A change to this week's priorities: update `reporting/dashboard/priorities.csv` and the dashboard (see `reporting/dashboard/README.md`).
- **Work items that can't wait for the Monday brief: email them.** Gemma agreed (06/12/2026) that any work task or reminder due before her next Monday prep (8:30 am Monday), or that she says is urgent or "tomorrow", is emailed to her work address (Gemma.brown3@health.nsw.gov.au) straight away, without asking first, so it sits in her inbox as a to-do and Copilot's email scan picks it up. One plain-text email per download, subject "Action needed: work tasks from your download DD/MM/YYYY", one action per line starting with a verb, "Due DD/MM/YYYY" (and the time if she gave one), soonest first. Still log each one in `inbox/download-items.md` as Outstanding, noting "(emailed DD/MM/YYYY)", so the Monday team counts it once.
- Timed work reminders and meetings (a calendar invite to the same address) still wait for her yes.

**PHEPAN** (`PHEPAN`)
- Append to `inbox.md` under today's date, tagged **Action**, **Chase up** (who, what for, since when) or **Idea** / **Note**, with the workplan link (see the file's header). These feed the monthly PHEPAN brief (`briefs/README.md`).
- Dated items also go to `chair-calendar.md`.
- Speaker ideas: `meetings/speakers.md`. Member comings and goings: `members/` (no contact details).
- Reminders and meetings for PHEPAN go to her personal Gmail (gemmaraewynbrown@gmail.com).

**Personal** (`personal`)
- Task: `todo.md` (Now, Soon, Someday).
- Idea: `ideas.md`, with two or three questions to think through.
- Note, Reflection: `notes.md` under today's date.
- **Personal actions: email them.** Gemma agreed (06/12/2026) that personal items needing action go to her personal Gmail (gemmaraewynbrown@gmail.com) without asking first. Muse, her AI assistant app, reads her personal Gmail and puts what needs action in her daily brief, so write the email for Muse to pick up: subject "Action needed: personal tasks from your download DD/MM/YYYY"; plain text; one action per line, starting with a verb, with "Due DD/MM/YYYY" where there is a date (otherwise "No date"), and soonest first. No reflections or ideas in this email: actions only. Timed personal reminders and invites still wait for her yes.
- `downloads-log.md`: one line per download: date, item count per domain, page link. Titles only for work and PHEPAN items, no detail.

## Reminders and schedule

Send each as a calendar invitation (.ics, METHOD:REQUEST, Australia/Sydney time, a 10 minute alarm) by Gmail (`mcp__Gmail__send_message`) to the right address above, only after she confirms. A reminder with no time: default 9:00 am on the day, and say so. A reminder with no date: ask. Recurring items: an RRULE. Never send to anyone else.

## The page

One private page (white, Public Sans), newest answer first:
1. **Needs you:** questions, and reminders or invites waiting for her yes.
2. **By domain:** Work, PHEPAN, Personal tables: item, type, where it went.
3. **Ideas to think through:** each with its questions and an offer to think it through together.
Keep personal reflections to one line. Never publish or share the page.

## Never

- Mix domains, or copy one domain's details into another's files.
- Send anything without her yes, except the personal actions email to her own Gmail and the urgent work actions email to her own work address; invent dates, names or facts.
- Keep the raw download anywhere: only the sorted items are saved.
- Save health, family or money details into Claude memory unless she asks.
