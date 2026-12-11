# Setup: a vault brain in Obsidian

The brain is a folder of markdown notes. Obsidian is the viewer: it shows the notes, their links and a graph. Your agent (Claude Code, Codex, Cursor) works on the folder directly. Every note carries frontmatter with its source, date, status, owner and what it supersedes.

Best for: the individual path. Possible for a team with one vault per team and a sync tool. See `paths/README.md`.

Obsidian is only a viewer. The brain is the folder, and any agent that reads markdown can use it.

---

## What you'll end up with

```
<company>-brain/                  (the vault)
├── CLAUDE.md                     (the map: rules, where things live, which folder for which job)
├── AGENTS.md                     (same map for Codex and other agents; or one line pointing to CLAUDE.md)
├── index.md                      (one line per note, by folder; the agent keeps it current)
├── log.md                        (append only: every session, decision and reversal, newest at the bottom)
├── context/
│   ├── company.md                (who we are, what we deliver, to whom, what we don't do)
│   └── norms.md                  (what must never happen; read before any draft)
├── clients/<client>/             (one folder per client or project)
│   ├── <client>.md               (the client page: summary, stage, links)
│   └── <client>-v1.md, -v2.md    (one note per version, chained by supersedes)
├── knowledge/                    (one fact, decision, lesson or commitment per note)
├── meetings/                     (one note per call: summary, link to recording, entries)
├── wiki/                         (agent-written summary pages, built from raw/; always Unverified until reviewed)
├── raw/                          (sources exactly as they arrived; never edited)
├── playbooks/                    (one skill per repeat job)
├── drafts/                       (agent work waiting for approval)
└── inbox.md                      (things to sort; nothing in here is trusted)
```

Your interview renames and trims this. A school might have `students/` and `cohorts/`.

## The frontmatter on every note

This is the fixed spine. Every note in `clients/`, `knowledge/`, `meetings/`, `wiki/` and `drafts/` has it.

```yaml
---
type: decision            # client, version, decision, fact, norm, lesson, research, preference, commitment, meeting, wiki, draft
status: current           # current, open, done, superseded (drafts: draft, in-review, approved, sent)
confidence: unverified    # unverified or confirmed. Agents write unverified. Only a person sets confirmed.
source: "Call: onboarding review"
source_link: "https://..."  # or a path into raw/
source_date: 2026-11-04
review_by: 2027-02-02     # source_date plus your answer to interview question 6
owner: "<name or role>"
supersedes: "[[knowledge/old-note-name]]"   # the note this one replaces; empty if none
superseded_by: ""         # filled in on the old note when a new one replaces it
client: "[[clients/<client>/<client>]]"
---
```

More templates, one per note type: `note-templates.md`.

## The wiki pattern (level 2)

From Andrej Karpathy's LLM wiki gist (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Three operations:

- **Ingest:** you put a source into `raw/` exactly as it arrived. The agent reads it and writes or updates pages in `wiki/` and entries in `knowledge/`, each pointing back to the raw file.
- **Query:** the agent answers from `wiki/` and `knowledge/`, citing notes and their sources. If nothing covers it, "I don't know".
- **Lint:** a weekly check for stale notes, broken links, missing sources, clashes and orphans.

Two rules the kit adds, because pure wikis broke without them (see `failures.md`):
1. **The agent proposes, a person approves.** Wiki pages and entries start `confidence: unverified`. A person promotes them.
2. **Rewrite, don't append.** When a page changes, fix the original sentence. An update appended at the bottom leaves the top of the page wrong.

Start the first ingest with 5 to 10 files. A big first ingest uses up usage limits and gives you a pile you can't review.

## Saved views

Obsidian has no database views by default. Two options:
- **Index files the agent keeps:** `index.md`, plus a "Needs review", "Open commitments" and "Norms" section at the top of it. Works with any agent and no plugins.
- **The Dataview community plugin**, if you're comfortable installing community plugins. A Dataview query in a note can list, for example, every note where `review_by` is before today. Agents still read the frontmatter directly, so the plugin is for you, not for them.

## For a team

A vault is personal and sits on one laptop. Cloud agents and phone apps can't reach it. If a team uses Obsidian:
- One vault per team, each with its own `CLAUDE.md` and owner.
- Sync with git, Obsidian Sync or a shared drive. Instaclause synced through a drive so non-technical teams never had to learn git.
- Read `paths/big-team.md` first. For most teams, `setups/notion/` is the better fit.

## Before you build

1. Install Obsidian (https://obsidian.md) if you want the viewer. The agent doesn't need it.
2. Pick the vault folder. Outside the starter kit. Not inside a folder that syncs somewhere you don't control.
3. Decide on git. Recommended: `git init` in the vault, so every change has history and you can undo an agent's edit.
4. Anything the agent reads goes to its model provider. Keep client confidential files out of `raw/` unless your agreements allow it.

## Build it

Follow `build-prompts.md` step by step. `vault-map.template.md` is the text for the vault's `CLAUDE.md`. Then set up the harness: `harness/README.md`.
