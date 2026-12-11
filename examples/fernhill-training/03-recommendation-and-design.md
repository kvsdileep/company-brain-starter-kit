# 3 and 4. Recommendation and design (made up)

## Recommendation

- **Path: small team.** Five people share clients, and one owner decides what's true (A5, A9).
- **Tool: Notion.** Two coordinators don't use a terminal and need to add meetings (A9). Claude Code and Codex both connect to Notion over MCP.
- **Level 1.** A START HERE page and a handful of databases. About 30 clients a year; no search layer needed.
- **Main trade-off:** some lock-in to Notion, and about ten minutes a week of upkeep.

The founder agreed.

## Approved design

Fixed spine on every Knowledge entry (and the version fields on Programs): Source, Source link, Source date, Status, Owner, Confidence, Review by, Supersedes.

### Clients

| Field | Type and options | Came from |
|---|---|---|
| Name | Title | A1 |
| Sector | Select: Hospitality, Healthcare, Logistics, Retail, Other | A1, samples 1 to 3 |
| Size band | Select: 200 to 500, 500 to 2,000 | A1 |
| Stage | Select: Request, Discovery, Outline sent, Confirmed, Delivered, Follow-up done, Gone quiet | A2 |
| Summary | Text | A1 |
| Owner | Person | A5 |
| Last reviewed | Date | A6 |

### Programs (one row per outline version)

| Field | Type and options | Came from |
|---|---|---|
| Name | Title: "Client: title vN" | A3 |
| Client | Relation to Clients | A1 |
| Version | Number | A3 |
| Date sent | Date | A3 |
| Track | Select: Manager, Service | A1, samples 1 and 2 |
| Audience | Text: roles and seniority | Samples 1 and 2 |
| Group size | Number | Samples 1 and 2 |
| Format | Text: sessions, length, in person or virtual | A1, samples 1 and 2 |
| Built from client material | Checkbox | Sample 2 |
| Status | Select: Draft, Sent, Current, Superseded, Delivered, Gone quiet | A2, A3 |
| What changed | Text | A3 |
| Supersedes | Relation to Programs | A3 |
| Owner | Person | A5 |
| Outline | Page body, ending "Commercials: not stored in the brain." | Samples 1 and 2 |

### Knowledge

| Field | Type and options | Came from |
|---|---|---|
| Type | Select: Decision, Fact, Norm, Lesson, Commitment | A4, A7, sample 3 |
| Summary | Text | Spine |
| Source, Source link, Source date | Text, URL, Date | Spine |
| Review by | Date: Source date plus 180 days (client facts) or 365 days (session designs) | A6 |
| Status | Select: Current, Open, Done, Superseded | Spine, A8 |
| Confidence | Select: Unverified, Confirmed | A5 |
| Owner | Person | A5 |
| Due date | Date (commitments) | A2 |
| Client, Program | Relations | A1 |
| Supersedes | Relation to Knowledge | Spine |

### Also

- **Meetings:** date, client, summary (people by role), call link, entries, reviewed. (A4; coordinators add these, A9.)
- **Playbooks:** "Meeting to entries", "Brain lint", "Program outline", "Follow-up report". (A8)
- **Drafts:** client, request, status (Draft, In review, Approved, Sent), made by, sources used, owner. (A8, A9)
- **Session Log:** agent, date, what was done, links, next step, status. (A9)

### Norms (from A7)

1. Fees and day rates are never stored or written into a draft.
2. No participant names, and no feedback about named individuals.
3. Nothing from a client's HR files.
4. People at clients are referred to by role.

### Suggested for later (not built now)

- A **Follow-ups** table (what landed, what didn't, next time), from sample 3. For now these go in Knowledge as Lessons.
