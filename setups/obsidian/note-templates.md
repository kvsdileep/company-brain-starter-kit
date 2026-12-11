# Obsidian note templates

One template per note type. Copy them into a `templates/` folder in your vault if you use Obsidian's Templates core plugin, or let the agent use them as the pattern. Rename fields to match your approved design; keep the spine (source, source_link, source_date, status, owner, confidence, review_by, supersedes).

---

## Client (or project)

```markdown
---
type: client
stage: delivered          # your fixed list from interview question 2
owner: "<name or role>"
last_reviewed: 2026-12-01
<domain fields from your design>
---
# <Client name>

**Summary:** <one or two lines: who they are and what we did with them>

## Versions
- [[clients/<client>/<client>-v3]] (current)
- [[clients/<client>/<client>-v2]] (superseded)
- [[clients/<client>/<client>-v1]] (superseded)

## Knowledge
- [[knowledge/<note>]]

## Meetings
- [[meetings/<date>-<client>-<topic>]]
```

## Version (of a piece of work)

```markdown
---
type: version
client: "[[clients/<client>/<client>]]"
version: 3
date_sent: 2026-10-02
status: current           # draft, sent, current, superseded, won, lost
source: "<file name>"
source_link: "<path or URL; leave empty if the file holds commercials>"
source_date: 2026-10-02
owner: "<name or role>"
confidence: unverified
supersedes: "[[clients/<client>/<client>-v2]]"
superseded_by: ""
<domain fields: audience, format, length, ...>
---
# <Client>: <title> v3

**What changed from v2:** <what changed and why>

## Outline
<the structure, in a few lines>

Commercials: not stored in the brain.
```

## Knowledge entry (decision, fact, norm, lesson, research, preference, commitment)

```markdown
---
type: decision
status: current           # current, open (commitments), done, superseded
confidence: unverified
source: "<call name, file name, or 'Person, date'>"
source_link: "<URL or path into raw/>"
source_date: 2026-11-04
review_by: 2027-02-02
owner: "<name or role>"
due_date: ""              # commitments only
client: "[[clients/<client>/<client>]]"
supersedes: ""
superseded_by: ""
---
# <Short title>

<One plain line. This is the line agents quote.>

**Reason:** <decisions only: why we decided it>
```

## Meeting

```markdown
---
type: meeting
date: 2026-11-04
client: "[[clients/<client>/<client>]]"
call_link: "<link to the recording or notes>"
reviewed: false           # a person sets true
---
# <Client>: <topic>

**Summary:** <5 lines at most; people at the client by role; no commercials>

## Entries
- [[knowledge/<note>]]
```

## Wiki page (level 2)

```markdown
---
type: wiki
status: current
confidence: unverified    # a person promotes to confirmed
sources:
  - "[[raw/<file>]]"
source_date: 2026-11-04   # date of the newest source used
review_by: 2027-02-02
owner: "<name or role>"
---
# <Topic>

<A summary, rewritten (not appended) whenever a source changes. Every claim links to a source.>
```

## Draft

```markdown
---
type: draft
status: draft             # draft, in-review, approved, sent. Agents never move past draft.
client: "[[clients/<client>/<client>]]"
request: "<what was asked, and by whom>"
made_by: "<agent name>"
sources_used:
  - "[[knowledge/<note>]]"
  - "[[playbooks/<playbook>]]"
owner: "<name or role>"
---
# <Client>: <title> (draft)

<The draft. Anything not confirmed is marked "pending".>

Commercials: shared separately.
```

## Log entry (append to log.md)

```markdown
## 2026-12-11, Claude Code: <short title>
- What was done: <1 to 3 plain lines>
- Links: [[...]], [[...]]
- Next step: <what the next agent or person should do, or "None">
- Status: closed | open | handed off
```
