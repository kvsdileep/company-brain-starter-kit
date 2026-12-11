# 4. First fill: sample entries (made up)

One delivered client, Quarry Lane Logistics, ingested with `prompts/ingest-files.md`, plus one call processed with `prompts/meeting-to-entries.md`. The agent showed each list first; the founder approved it.

## Clients

| Name | Sector | Size band | Stage | Summary | Owner | Last reviewed |
|---|---|---|---|---|---|---|
| Quarry Lane Logistics | Logistics | 500 to 2,000 | Delivered | Regional logistics firm. First-time manager program for warehouse and dispatch team leads, delivered Oct 2026. | Founder | 2026-11-20 |

## Programs (the version chain)

| Name | Version | Date sent | Track | Format | Status | Supersedes | What changed |
|---|---|---|---|---|---|---|---|
| Quarry Lane: first-time managers v1 | 1 | 2026-08-12 | Manager | Two full days, in person | Superseded | (none) | First outline after discovery. |
| Quarry Lane: first-time managers v2 | 2 | 2026-08-26 | Manager | Three half days, in person | Superseded | v1 | Split into three half days, because leads can't leave a shift for a full day (discovery call). |
| Quarry Lane: first-time managers v3 | 3 | 2026-09-09 | Manager | Three half days, two weeks apart | Delivered | v2 | Added practice tasks between sessions, checked by each lead's own manager. Moved "hard conversations" before "huddles". |

Every row: Source = the outline file name, Source link = "none: the files include the fee page" (lint will flag this, and that's accepted), Owner = Founder, Confidence = Confirmed (set by the founder after review).

## Knowledge

| Name | Type | Summary | Source | Source date | Review by | Status | Confidence |
|---|---|---|---|---|---|---|---|
| Quarry Lane: half days, not full days | Decision | Sessions are half days because team leads can't leave a shift for a full day. | Call: Quarry Lane discovery | 2026-08-20 | 2027-02-16 | Current | Confirmed |
| Quarry Lane: managers check practice tasks | Decision | Each lead's own manager checks their between-session task. Reason: it gets managers involved and makes the task happen. | Quarry Lane outline v3 | 2026-09-09 | 2027-09-09 | Current | Confirmed |
| Quarry Lane: shift pattern | Fact | Warehouse runs three shifts; dispatch runs two. | Call: Quarry Lane discovery | 2026-08-20 | 2027-02-16 | Superseded | Unverified |
| Quarry Lane: shift pattern | Fact | Warehouse and dispatch both run three shifts since Oct 2026. Supersedes the 20 Aug entry. | Call: Quarry Lane follow-up | 2026-11-18 | 2027-05-17 | Current | Unverified |
| Role-plays need the client's own screens | Lesson | Role-plays on client systems fail unless we see screenshots of the real system first. | Mosswood follow-up report | 2026-10-30 | 2027-10-30 | Current | Confirmed |
| Quarry Lane: refresher for new leads | Commitment | Their operations lead said they'd confirm whether they want a refresher for new leads in Q1. Due 2026-12-15. Ask the owner, don't assume. | Call: Quarry Lane follow-up | 2026-11-18 | 2027-05-17 | Open | Unverified |
| Fees are never stored | Norm | Fees and day rates are never stored in the brain or written into a draft. | Founder, 2026-11-20 | 2026-11-20 | 2027-11-20 | Current | Confirmed |

## Meetings

| Name | Date | Client | Summary | Call link | Entries | Reviewed |
|---|---|---|---|---|---|---|
| Quarry Lane: six-week follow-up | 2026-11-18 | Quarry Lane Logistics | Operations lead reported all 18 leads finished both practice tasks. Dispatch moved to three shifts. Asked about a refresher for new leads; will confirm in Q1. | (link to the recording) | shift pattern (new), refresher commitment | Yes |

## Session Log

| Name | Agent | Date | What was done | Next step | Status |
|---|---|---|---|---|---|
| Quarry Lane ingest and follow-up call | Claude Code | 2026-11-20 | Added Quarry Lane, three program versions, two decisions, one fact (superseding the old one), one commitment and the follow-up meeting. | Founder asks the operations lead about the Q1 refresher before 15 Dec. | Open |

## What to notice

- The old shift-pattern fact is still there, marked Superseded. The new one says what it replaced.
- The commitment is Open and Unverified, and the next step is a question to ask, not a task to do.
- No fee appears anywhere, even though the outline files had a fee page. Source link is empty for that reason.
- People at the client appear by role ("operations lead").
