# Path: individual

## Who it's for

One person who does the work and decides what's true. A solo founder, a consultant, a freelancer, a coach, an independent trainer. Nobody else writes to the brain. You may use more than one agent.

Signs from the interview: Q5 is "me", Q9 lists only you plus your agents.

## What it borrows from the research

| Pattern | What you take from it |
|---|---|
| Context folder (setup 1) | A handful of files every agent reads: who you are, what you deliver, to whom, how you write, what you never do. |
| Map-first OS (setup 2) | A short router file (`CLAUDE.md` or `AGENTS.md`) that only points to where things are. Every fact is one or two hops away. |
| LLM wiki (setup 3, Karpathy) | Raw sources stay untouched. The agent writes summary pages from them. Ingest, query, lint. |
| Belief vs proof (setup 5, @birmeya) | Each belief links to its receipt (a URL and a date). A log records every decision, its reason, and what would make you revisit it. |
| Context vs record (setup 4, GTMnow) | Facts that change get overwritten (with a new date). Decisions and lessons are append only. |

## Recommended tool

- **Local files + git** if you work in a terminal. Simple, portable, every agent reads it, and git keeps the history. See `setups/local-files/`.
- **Obsidian** if you like to see notes and links. The vault is still plain markdown, so every agent reads it. Obsidian is only the viewer. See `setups/obsidian/`.
- **Notion** if you already live in Notion and want fields and views. See `setups/notion/`.

## Recommended level

**Level 1**, moving to **level 2** when you pass about 30 notes and start forgetting what's in them.

- Level 1: a router file, a `context/` folder, a decisions log, a folder per client or project.
- Level 2: add a `wiki/` of agent-written summary pages and a `raw/` folder that's never edited.

Don't add vectors or a graph. One person's brain rarely needs them in the first year.

## What to build first

1. Router file (`AGENTS.md`, with `CLAUDE.md` pointing to it).
2. `context/company.md`: what you deliver, to whom, in what formats, what you don't do. Your interview answers are the first draft.
3. `context/never.md`: your norms (Q7).
4. A decisions log, append only, each entry with its reason.
5. One folder per delivered client or project, with one file per version.
6. A session log, so the next agent knows what the last one did.

## Trade-offs

| You get | You give up |
|---|---|
| No new tool, no subscription, full control | No views or filters unless you build them; you search with the agent |
| Plain files every agent can read, now and in five years | Cloud agents and phone apps can't reach a folder on your laptop unless you sync it |
| Git history for free | Git is a barrier if you ever hand the brain to a non-technical person |
| Fast to start: an hour | Easy to let slide, because nobody else notices when it goes stale |

## When to move to the small-team path

- A second person needs to read or write it.
- You want an agent to run on a schedule while your laptop is off.
- You find yourself wanting filters and views more than files.

At that point, the decisions log, norms and context files move over almost unchanged. They become Knowledge entries and a START HERE page.
