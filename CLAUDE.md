# Nutmeg – how to update

This repo publishes an encrypted, read-only copy of a workload tracker to GitHub Pages.
The plaintext data is never stored here. The master data lives in the owner's private
Claude artifact (file `data/tracker.json`); its link is in the owner's project instructions.

## Rebuild after a check-in
1. Read `data/tracker.json` from the private artifact. Then read the artifact's database collection `overrides` (one doc per project ID with any of `theme`, `rag`, `status`, `owner`, plus `at`): these are edits the owner made on the page. Apply them to tracker.json, add a dated update line noting the change, then delete those override docs. Then apply the agreed check-in changes.
2. Put the data at `<work>/data/tracker.json`, copy `tools/template.html` and `tools/build.py`
   to `<work>/src/`, and `keys/*` to `<work>/keys/`.
3. `python3 <work>/src/build.py <work>` writes `dist/private/index.html` (plain) and
   `dist/public/index.html` (encrypted with `keys/public.pem`; no password needed).
4. Republish the private artifact (page + `data/tracker.json`), then copy
   `dist/public/index.html` to `index.html` here, commit and push to `main`.
5. Check the public file contains no plaintext project names before pushing.

## Data shape (tracker.json)
- `meta.updated` – date of the last check-in. `meta.updatedAt` – ISO time (UTC) of this rebuild; set it at every update. The header shows it so the owner can tell whether she is on the latest version.
- `week` – `label`, `days[{date, loc, items[{text, kind}], note}]` (see Days panel), `priorities{must,should,iftime,ahead}[{text,pid,done}]` (`iftime` = optional work this week only; `ahead` = Looking ahead, its own section), `added[]` (new tasks mid-week), `ellis[]` + `ellisNote`, `george[]` (GW catch-up points), `esweekly[]` + `esNote` (Energy Services weekly, Mon 8:30), `waiting[]` (see Rules), `super6` (weekly reminder text). List items are `{text,pid,done}`.
- Copy for OneNote follows the owner's OneNote order: Tasks at start of the week, Ellis work this week, GW catch-up, ES Weekly, Super 6.
- `projects[]` – `id, theme` (strategy pillar: Net zero pathway | Fair transition | Data & innovation | Embed in decisions | Supply chain | Team & admin; `area` keeps the old grouping), `claudeProject, title, detail, status, rag, flag, owner, due, next, why, decision, updates[{date,at,status,text}]` (newest first). The Projects tab always lists the most recently updated project first (owner, 29 Dec 2026), so give each new update an `at` ISO time (UTC, starting with the same `date`) to order same-day updates. Bulk housekeeping such as retagging gets no update line, so it doesn't reorder the list.
- `okrs` – the current quarter's OKRs, shown on the OKRs tab: `quarter, label, sets[{owner, objectives[{n, text, krs[{n, text, pids[]}]}]}]`. `pids` are the projects that deliver each key result; those projects get an "OKR" label automatically, so don't put OKR in `flag`. Text in square brackets is a target the owner hasn't set: never fill it in. Replace the whole block each quarter (owner, 30 Dec 2026).
- `wins[]` – `date (YYYY-MM or YYYY-MM-DD), title, impact, evidence|null, who (Ella|Ellis|Team), pid`.

## Rules
- Claude may update RAG ratings based on the owner's updates. Always list every RAG change in the check-in summary so she can overrule it.
- Never tick tasks for the owner from guesswork: completions come from her Friday OneNote screenshot or what she says.
- Unticked OneNote items carry forward into next week's priorities.
- Every completed milestone is a candidate win: log impact. Wins without evidence show no label (owner's choice, 20 Nov 2026).
- Consolidate wins: one win per achievement. When a new win shares a project or theme with an existing one (e.g. a launch event and its press copy, a survey and its follow-on phase), update the existing win's title, impact, evidence and date rather than adding another.
- Waiting: `week.waiting[{text, who, since, pid}]` lists items where her part is done and she's waiting on someone else. At every update, move "waiting on…" items here (and out of priorities), remove ones that have landed, and flag any waiting 2+ weeks in the summary so she can chase. The page marks them "Chase?" after 14 days. Add `nochase: true` when she says an item is on the other party's time frame: the page then never marks it and it is not flagged in summaries (owner, 29 Dec 2026).

## Drafting next week's priorities (agreed 20 Nov 2026 after errors)
- Build them only from: unticked OneNote items, items the owner names, and hard deadlines that fall that week.
- Everything in OneNote's "New tasks (identified throughout the week)" section goes straight into this week's priorities (not `added`); she adds to it during the week and ticks items off there (owner, 23 Nov 2026).
- Carried-over items (hers or Ellis's) that aren't re-recorded on the new OneNote sheet are never dropped: keep them on the list marked "(carried over)" and ask her their status (owner, 23 Nov 2026).
- Anything on the Nutmeg list that isn't on her OneNote: ask her where it's at. Don't carry it silently and don't drop it silently.
- Look ahead: at every Monday plan and Friday draft, scan project due dates for the next 2–3 weeks and put them in `priorities.ahead` (the Looking ahead section, not under If time) so she sees them before they arrive.
- An item with a future deadline stays visible every week until it's done, however far away the deadline is: as a priority when it's that week's work, otherwise as "Looking ahead".
- A ticked OneNote item is done. Never turn it into a follow-up (e.g. "send by …") unless she says so.
- Leave out anything owned by or waiting on someone else (marketing, suppliers, Ellis). That goes in the project's `next` as "Waiting on …".
- Put work in the week it will actually be done; later work stays in the project's `next` (e.g. a 16 Dec workshop is planned the week before, not now).
- Meetings go on the days panel, not in priorities.
- Don't link projects or news unless she links them (e.g. the EDF acquisition is company news, not part of plug-in solar).
- Mark carried items "(carried over)". Label the week "(draft)" and show her the draft priorities in the reply; drop the label once she confirms or at the Monday plan.
- Project titles must say what the item is now (they show in "Coming up").

## Weekly rhythm
- Monday before 8:30: Monday plan – diary, deadlines, what's new. Output: tiered priorities, ES Weekly points, GW catch-up points, proposed asks for Ellis.
- Monday after the 10:00 Ellis catch-up: Ellis's rundown updates `week.ellis`.
- Any time: "for George …" adds to `week.george`; new projects get added. Ordinary new tasks stay in OneNote.
- Friday: OneNote screenshot + narrative + wins + next week's knowns. Output: updates, wins, carry-forwards, draft next week.

## Audiences (learned from the owner)
- George (GW catch-up): board member. Only very high-level items: strategic decisions, risks that need his weight, resourcing, major milestones. No operational detail (e.g. Football Rebooted data issues) and nothing he has already heard.
- Energy Services weekly (Mon 8:30, formerly "HS weekly"): George's department meeting (field services incl. metering and solar). Only critical, very high-level updates relevant that week – e.g. the strategy launch, events. Plug-in solar is always of interest, at headline level only.
- Days panel (owner, 31 Dec 2026; replaces the 7 Dec rule): show every meeting, weekly ones included, colour-coded by `kind`. `regular` (grey) = weekly meetings: ES weekly, start/end of week team meetings, George weekly catch-up, PR weekly. `extra` (green) = every other meeting: one-offs and fortnightly or monthly ones (EV bi-weekly, Energy Services monthly, external affairs catch-up, 1:1s). `task` (pale blue) = activities planned for that day (e.g. board report). `event` (dashed outline) = things happening that aren't meetings, and travel (e.g. EDF takes over, drive back). Set `loc` whenever she isn't at home (e.g. "Hutwood Court"); it shows under the date, never as an item. Leave out cancelled meetings.

## OneNote conventions (agreed 20 Nov 2026; key shown on the This week page)
- Tick = done. "→ next step" = progressed, not finished: log it as a project update with the new `next`.
- "W: who, what" = waiting on someone: add to `week.waiting` with who and the date.
- ⭐ or "WIN:" = a win, ideally with one number or quote as evidence. Consolidate with existing wins where it fits.
- Dates in dd/mm = new deadline or meeting: set the project `due` or the days panel.
- "NEW" = could become a project. Only create projects when she marks NEW or says so.
- Match every OneNote item to an existing project automatically and log it as a dated update on the Projects tab, without her having to flag it. Items that match nothing and aren't NEW stay in OneNote (ask if unclear).
- The internal and external strategy launches stay separate wins.

## Asking questions
- When the OneNote page has entries that don't match a known project or person, ask what they are before filing them. Ask about possible wins and closed-out items at every check-in.

## What counts as a win
- Significant achievements with external or senior visibility, or major deliveries: launches, awards, press coverage, big pieces of written work (e.g. the Business South / Daily Echo copy), programme completions.
- Not admin or bookings. Something booked becomes a win only when it is delivered (e.g. Madeline's final presentation).
- Big pieces of work often happen in other chats: check past conversations for wins and evidence.

## Context
- Social Spark is a social-housing solar initiative run by George and Caitlin – not a sustainability team project.
- Energy Services monthly is a big one: it's why she goes to Hutwood Court.

## Board report and newsletter
- The Briefs tab has Board report and Newsletter views for any month, built from that month's updates and wins, grouped by pillar. Pillar columns follow the monthly-sustainability-reporting skill.
- Before drafting the monthly board paper: check memory and past chats for anything this month not yet in Nutmeg, log it, then pre-fill the skill's input template from Nutmeg. After the board paper is approved, log anything new it contains back into Nutmeg.
- New projects must be given a pillar.
- Every project has a `claudeProject` field, and new projects must be tagged when they're created (owner, 29 Dec 2026). Use exactly one of: `EDF & strategy` | `SGG` | `NZTP & suppliers` | `Comms & engagement` | `People & partnerships` | `Plug-in solar / commercial` | `Nutmeg only`. Say which tag you chose in the summary; ask if none fits.
