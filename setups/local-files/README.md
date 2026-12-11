# Setup: a plain folder brain in git

The brain is a folder of markdown files under git. No app, no plugin, no subscription. One router file (`AGENTS.md`, with `CLAUDE.md` pointing to it) tells every agent where things are. Git keeps the full history, so nothing is ever really lost and any agent edit can be undone.

Best for: the individual path, and small technical teams who already use git. Past about 5 people it needs splitting into areas. See `paths/README.md`.

---

## What you'll end up with

```
<company>-brain/
├── AGENTS.md                 (the router: rules, where things live, which folder for which job)
├── CLAUDE.md                 (one line: "@AGENTS.md", so Claude Code loads the same router)
├── context/                  (what's true now; overwrite with a new date when it changes)
│   ├── company.md            (who we are, what we deliver, to whom, what we don't do)
│   ├── customers.md          (who we sell to, in our words)
│   ├── voice.md              (how we write; three samples we're proud of, linked)
│   └── never.md              (norms: what must never happen)
├── record/                   (what we learned; append only, dated, never deleted)
│   ├── decisions.md          (one entry per decision, with reason and "revisit if")
│   └── lessons.md            (what worked, what didn't, and why)
├── work/<client>/            (one folder per client or project)
│   ├── README.md             (summary, stage, links)
│   └── v1.md, v2.md, v3.md   (one file per version, with supersedes in frontmatter)
├── refs/                     (receipts: links and dates; the source files themselves stay where they are)
├── playbooks/                (one file per repeat job; can double as agent skills)
├── drafts/                   (agent work waiting for approval)
├── inbox.md                  (unsorted; never a source of truth)
└── log/session-log.md        (append only: what each agent did, next step)
```

Your interview renames and trims this.

## Context vs record

The idea comes from the GTMnow newsletter ("Build Your AI Second Brain for GTM Teams", https://thegtmnewsletter.substack.com/p/ai-second-brain-gtm-teams):

- **`context/` is what's true now.** When a fact changes, rewrite the sentence and update `source_date`. Git keeps the old version.
- **`record/` is what we learned.** Append only. Dated. Never edited, never deleted. A reversal is a new entry that names the one it reverses.
- **On a clash, flag it and keep both.** The agent says which entry is newer and asks.
- **Don't rank the record by recency.** An old lesson isn't a worse lesson. A context question wants the latest answer; a record question wants all the evidence.

## The fixed spine

Files in `context/` and `work/` carry frontmatter:

```yaml
---
status: current            # current, superseded (versions: draft, sent, current, superseded, won, lost)
confidence: unverified     # agents write unverified; a person sets confirmed
source: "<file name, call name, or 'Person, date'>"
source_link: "<path or URL>"
source_date: 2026-11-04
review_by: 2027-02-02      # source_date plus your answer to interview question 6
owner: "<name or role>"
supersedes: "work/<client>/v2.md"   # versions only
---
```

Fixed lists. Use only these values:
- `status` on context files: current, superseded. On versions in `work/`: draft, sent, current, superseded, won, lost (rename to match your interview answers, then keep the list fixed).
- `confidence`: unverified, confirmed.

Entries in `record/decisions.md` use a block per entry instead:

```markdown
## 2026-11-04: <short title>
- Decision: <one plain line>
- Reason: <why>
- Source: <call, file or person> (<link>), <source date>
- Owner: <name or role>
- Confidence: unverified
- Revisit if: <what would make us change this>
- Supersedes: <date and title of the entry this reverses, or "none">
```

## Why git

- Every change has a date, an author and a message.
- `git log -p <file>` shows how a fact changed over time.
- `git revert` undoes an agent's bad edit in one command.
- Cloud agents can work on the same repo and commit like any collaborator. One team (Veho, https://tech.shipveho.com/posts/i-built-a-second-brain-and-you-should-too) runs scheduled routines that commit to the brain through the day.

Push to a **private** remote if you push at all. The brain holds company knowledge.

## Before you build

1. Pick the folder. Outside the starter kit.
2. Make sure git is installed: `git --version`.
3. Anything the agent reads goes to its model provider. Keep confidential client files out of the brain unless your agreements allow it.

## Build it

Follow `build-prompts.md` step by step. `router.template.md` is the text for the brain's `AGENTS.md`. Then set up the harness: `harness/README.md`.
