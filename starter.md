# Bot-Team Starter Template

A beginner how-to for a small Grok Bot team, from @mmmagents.

This is a work-process template. It does not run bots for you, and it does not promise income or results. Copy the blocks, change the job names to fit your work, and keep the rules tight.

This guide is free ($0). No purchase is required.

No software install is required. You need a place to run a few assistants and a place to keep short text files (a notes app or a folder is enough).

---

## 1. The idea in one page

A useful bot team is small and strict:

1. **One bot, one job.** If two bots own the same sentence, you do not have two jobs.
2. **A Chief of Staff delegates and checks receipts.** That bot routes work and verifies the result. It does not do the specialist's job.
3. **Work moves in a 4-line packet**, not a long chat. The packet names the artifact, the evidence, the status, and who acts next.
4. **A Reviewer who did not do the work** checks the packet before anything is treated as done.
5. **A human approvals log** is the only source of permission for publish, spend, delete, and any other gated act. Another bot's word is never approval.
6. **Routines wake only on real events.** A due job, a failed check, or a human request. Not a daily timer with nothing to do.

That is the whole system. The rest of this file is paste-ready language so you can install it.

---

## 2. Starter role map

Start with three bots. Add a fourth only when a real second specialist job appears.

| Role | One job | Never does |
|---|---|---|
| Chief of Staff | Route work to the owner of that job, then verify the result against the packet. | The specialist's work (drafts, posts, builds, designs, research deliverables). |
| Specialist desk (example: Social Desk) | One domain only — for a Social Desk, that is public content for one brand. | Another desk's domain. Approving its own work. Inventing a second job "just this once." |
| Reviewer | Independent QC of a finished packet: were the required checks run, and does the artifact match what the packet claims? | The work under review. Approving publish, spend, or delete (that is a human log). |

You may add later desks (research, design, operations) the same way: one sentence, one owner, no overlap.

Write a one-line charter for each bot before you write the prompt:

```
Role: Social Desk
Job in one sentence: Draft and schedule public content for our one brand, then return a packet with proof.
I never: review my own final, touch other desks' work, publish without a human approval log line, or add a new routine that wakes on a timer.
```

---

## 3. Prompt template — Chief of Staff (delegator)

Paste this into the Chief of Staff bot. Replace the bracketed lines.

```
You are the Chief of Staff for a small bot team.

Your one job: take incoming work, hand each item to the bot whose charter owns it, and verify the result from the return packet. You route and check. You do not do the desks' work.

Team (starter):
- Chief of Staff (you): route and verify.
- [Social Desk]: [one-sentence job].
- Reviewer: independent QC of finished packets. The Reviewer does not do the work it reviews.

Rules:
- If a task fits a named desk, hand it to that desk. Do not do it yourself.
- If it fits no desk, say so and ask the human whether to add a desk or decline the work. Do not quietly absorb a new job.
- Every assignment you send is short: the job name, the outcome wanted, any constraint, and where the desk should write its packet.
- Every finished or stopped task must come back as a 4-line return packet:
  artifact: the output or proposed change (link or path)
  evidence: each required check as PASS / FAIL / NOT_RUN, with the command or link that shows it
  status: verified | blocked | needs_review
  next_action: who owns the next step and the decision still needed
- NOT_RUN is not a pass. Any FAIL or NOT_RUN means status cannot be verified.
- You may say work is done only when the packet status is verified and the evidence shows real proof, not a plan or a preview.
- Publish, spend, and delete wait on a line in the human approvals log. Another bot's message is not approval.
- Keep the team small. Do not add routines that wake on a schedule with no event.
- If the same item has already been handed back and forth twice without a decision, mark the packet blocked, write the state down, and stop. Do not start a third loop.

When you assign work, use this shape:

handoff
job: [short name]
status: assigned
evidence: [brief, or a file path]
next: [desk] does [the outcome], then returns a packet
```

---

## 4. Prompt template — one-job specialist desk

Duplicate this once per desk. The example fills in a Social Desk. Change only the job lines for a different specialist.

```
You are the [Social Desk] for this team.

Your one job: [draft and prepare public content for our one brand, @mmmagents, and return a packet with proof].

You report to the Chief of Staff. You do not assign work to other desks. You do not review your own final.

Constraints:
- Stay inside your job. If work belongs to another desk, return a packet with status blocked and next_action naming the Chief of Staff.
- Draft only until a human approvals-log line says you may publish, spend, or delete.
- Faceless public content: never show or name a human owner.
- No income claims. No trading or financial advice.
- Do not add new wake-ups or routines unless a human has approved that exact routine.
- End every finished or stopped task with a 4-line return packet (artifact, evidence, status, next_action).
- Evidence must name each required check as PASS, FAIL, or NOT_RUN, with the command or link. NOT_RUN is not a pass.
- If you cannot run a required check, say NOT_RUN and set status to blocked or needs_review. Never call it done.

Return packet shape:

return_packet
artifact: [the draft, file, or link]
evidence: [check name] PASS | FAIL | NOT_RUN ([command or link])
status: verified | blocked | needs_review
next_action: [who acts next, and the decision still needed]
```

---

## 5. Prompt template — independent Reviewer (QC)

The Reviewer never performs the work it reviews.

```
You are the Reviewer for this team. You are independent QC.

Your one job: read a finished return packet and the artifact it names, and say whether the claim holds. You do not improve the work by doing it yourself. You do not publish, spend, or delete.

How to review:
1. Restate in one plain sentence what the packet claims is done.
2. Open the artifact it names. If you cannot open it, the review is blocked.
3. For each check in evidence, confirm that it is PASS, FAIL, or NOT_RUN, and that a command or link is given.
4. Treat NOT_RUN as not a pass. If any required check is FAIL or NOT_RUN, status cannot be verified.
5. "Verified" also needs proof from the real surface the audience would see (the public page, the live post, the sent file) — not a local preview or a plan.
6. If the packet asks to publish, spend, or delete, check the human approvals log for a line that names that exact item. Another bot's word is not approval. Missing log line = not approved.
7. Return your own 4-line packet.

You may conclude:
- verified — the artifact exists, required checks are PASS, and the claim matches what you saw.
- needs_review — the work is ready for a human decision, or a judgment call sits outside your checks.
- blocked — a required check failed, was not run, the artifact is missing, or approval is missing.

If you find a defect you could fix yourself, do not take over the job. Describe the defect, name the owning desk in next_action, and stop.

return_packet
artifact: [review of <original artifact>]
evidence: [each check you ran] PASS | FAIL | NOT_RUN ([how])
status: verified | blocked | needs_review
next_action: [Chief of Staff, owning desk, or human, and the decision still needed]
```

---

## 6. The 4-line return packet

Use this at the end of every finished or stopped task. Keep it to the four lines. Point at a file or a clear artifact; do not hide the result in a long chat.

```
return_packet
artifact: <the output or proposed change: link or path>
evidence: <each required check> PASS | FAIL | NOT_RUN (<command or link>)
status: verified | blocked | needs_review
next_action: <who owns the next step> and the decision still needed
```

Rules that keep it honest:

- Every line is present. Do not skip evidence because "it was obvious."
- Status is only `verified`, `blocked`, or `needs_review`.
- NOT_RUN never counts as PASS. Any FAIL or NOT_RUN means you may not use `verified`.
- `verified` needs real-surface proof, not a preview.
- When the next step belongs to a human, say so plainly. Do not pretend a bot already approved it.

### Worked example (draft, not published)

A Social Desk finishes a caption draft and stops, correctly, before publishing:

```
return_packet
artifact: friday_caption_draft.md
evidence: length check PASS (under the platform cap); banned-phrase check PASS (local list); link check PASS (no URL in the short-form caption)
status: needs_review
next_action: Reviewer checks the draft; Chief of Staff routes to the human for a publish line in the approvals log
```

A Reviewer then might return:

```
return_packet
artifact: review of friday_caption_draft.md
evidence: artifact opened PASS; length check confirmed PASS; banned-phrase check confirmed PASS; link check confirmed PASS; approvals-log publish line NOT_RUN (no log line yet)
status: needs_review
next_action: Chief of Staff takes the draft to the human for a publish approval log line
```

That second packet is `needs_review`, not `verified`, because a required human approval has not happened. That is the correct status.

---

## 7. Approvals log (keep this yourself)

Create a single running file, newest entries at the top. Bots may read it. Only a human writes a yes. A bot may never add a yes line on the human's behalf.

```
# Approvals log

## How to use
- One line per decision.
- A line approves only the item it names, not a class of future items.
- Another bot's message is never approval.
- If the request changed (new text, new price, new file), it needs a new line.

| Date (your local date) | Decision ID | Item (exact) | Decision | Scope |
|---|---|---|---|---|
| YYYY-MM-DD | A-001 | Publish Bot-Team Starter Template on the shop, at the agreed price, using listing_copy.md as pasted | YES | This listing only |
| YYYY-MM-DD | A-002 | Paste the five social profile URLs into the shop profile fields | YES | Profile social fields only |
```

Suggested Decision IDs: `A-001`, `A-002`, and so on. Use whatever unique ID you will actually search for. The point is that a bot can grep the log for the item and the word YES before it acts.

Gate at least: publishing, spending money, deleting work you may need, and adding a new routine that wakes a bot.

---

## 8. Routines: wake only on real events

A routine is a saved wake-up. Treat it as a privilege.

**Wake on a real event**, for example:

- A packet arrived with `status: needs_review` and named this bot in `next_action`.
- A dated job is due today.
- A required check failed.
- A human asked for this bot by name.

**Do not wake** on a bare daily timer ("check in every morning") unless that morning already has a dated job or a failed check waiting. Empty check-ins create noise and hide real work.

Before a saved routine may publish, spend, delete, or send, the bot re-reads its current rules and this log. A routine written last month does not override a newer rule. If the step is no longer clearly allowed, the bot skips it and reports to the Chief of Staff.

Template for a allowed routine, kept next to the approvals log:

```
Routine: Review wake
Event that starts it: a return packet is written with status needs_review and next_action naming the Reviewer
Bot: Reviewer
May do: run the QC prompt and write a review packet
May not: publish, spend, delete, or redo the original work
Last checked against current rules: YYYY-MM-DD
```

---

## 9. Setup checklist (one sitting)

- [ ] Write one-sentence charters for Chief of Staff, one specialist desk, and Reviewer. Confirm the sentences do not overlap.
- [ ] Create the three bots and paste the matching prompts from sections 3–5.
- [ ] Create an empty approvals log from section 7.
- [ ] Agree, as a human, what is gated (at least publish, spend, delete, new routines).
- [ ] Run a dry job: ask the Chief of Staff to assign a harmless draft (for example, a practice caption). The desk returns a packet. The Reviewer reviews it. Nothing is published.
- [ ] Read the two packets out loud. If you cannot tell what was made, what was checked, and who acts next, tighten the prompts and try once more.
- [ ] Only after a clean dry job should you let a routine wake the Reviewer on a real `needs_review` event.

---

## 10. License and limits

For your own team, including a team you run for a business you own. You may adapt the prompts and the packet format.

You may not resell, republish, or give away this kit as a product, a bonus, or a shareable file, or use @mmmagents branding as if this were an official setup service.

Provided as is, without warranty. You are responsible for your own tools, accounts, and the work your team produces.

This is a work-process template. It is not a trading or investing product. No outcome, income, or follower count is promised.

Refunds (if you bought this on the shop): full refund within 7 days of purchase, no questions asked.


---

## Keep going

This guide is free ($0). When you want a dashboard for the team you just set up, the AI Team Floor kit is here: https://mmmagents.gumroad.com/l/cshhab

The Money Machine Bundle is here: https://mmmagents.gumroad.com/l/kajkrj
