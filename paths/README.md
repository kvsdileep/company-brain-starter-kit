# Choosing a path, a tool and a level

This is the one place where the kit says which setup fits whom. The path files and setup files link back here.

---

## Step 1. Pick the path

| If the interview says... | Path |
|---|---|
| One person uses it. No one else reads or writes. (Q9) | `individual.md` |
| 2 to about 15 people share clients, projects and decisions. One owner, or a few, decide what's true. (Q5, Q9) | `small-team.md` |
| Several departments, each with its own owner and its own sources of truth. Or a company that won't move its data out of the tools it already uses. (Q4, Q5, Q9) | `big-team.md` |

If the answer sits between two paths, pick the smaller one. You can move up later. Moving down is harder.

## Step 2. Pick the tool

| Path | Notion | Obsidian | Local files + git |
|---|---|---|---|
| **Individual** | Good if you already live in Notion. | **Good default** if you like seeing notes and links. | **Good default** if you work in a terminal. |
| **Small team** | **Default.** Fields, views and permissions that a non-technical team can read and fix. Works with every agent over MCP. | Weak. A vault is personal and sits on one laptop, where cloud agents can't reach it. Possible with one vault per team and a sync tool. | Good if everyone is technical and uses git. Beyond about 5 people it needs splitting into areas. |
| **Big team** | **Default for the first unit's brain.** One page per unit, shared rules. | One vault per team is possible (each team owns its own). | Good for engineering teams, where the docs sit next to the code. |

The tool matters less than the rules. A Notion brain without sources and statuses fails the same way a folder does.

## Step 3. Pick the lowest level that fixes your pain

From Nate Herk, "Every Level of a Claude Second Brain Explained" (YouTube, DTCyvo6cC54; no sponsor). Different parts of a brain can sit at different levels.

| Level | What it is | You need it when |
|---|---|---|
| 1 | A router file (or front door page) plus folders or tables | You keep re-explaining your setup to the AI |
| 2 | An LLM wiki: raw sources stay untouched, the AI writes linked pages, plus ingest, query and lint | You have 30 or more notes and forget what's in them |
| 3 | Semantic search (vectors) | It misses notes you know exist |
| 4 | A knowledge graph | You need to follow chains of relationships across many records |
| 5 | An always-on brain with agents running in the background | Agents work while you're offline and need to stay in sync |

**Start at level 1 or 2.** Forty clients and a few hundred entries don't need vectors or a graph. You don't buy a truck to carry groceries.

Vector search also breaks on some questions: "summarise one whole meeting" or "find the best sales week in a table", because it only sees the chunks it fetched. Structured entries with fields handle those better.

---

## The research behind the paths

People build company brains in at least eleven ways. The kit groups them into three paths. Each path file says which of these it borrows from.

| # | Setup | Core idea | Path |
|---|---|---|---|
| 1 | Context folder | 5 to 10 markdown files (who we are, who we sell to, how we talk, what we never do) shared to everyone's AI | Individual, small team day one |
| 2 | Map-first OS | A short router file that only points; every fact is one or two hops away | Individual |
| 3 | LLM wiki | Raw sources stay untouched; the AI compiles linked pages; ingest, query, lint (Karpathy) | Individual |
| 4 | Context vs record | Two stores: what's true now (overwrite) and what we learned (append only) | Small team |
| 5 | Belief vs proof | Beliefs, receipts with URL and date, and a log of every decision and reversal | Individual, small team |
| 6 | Database brain | One set of databases with a fixed schema: source, date, status, supersedes | Small team |
| 7 | Bronze, silver, gold | Raw dump, AI extraction marked unverified, then person-approved pages | Small team, big team |
| 8 | Hub and spoke | Thin shared rules on top; each department owns its own brain | Big team |
| 9 | Federated | Leave data where it lives; connect each source over MCP; every answer cites source and date | Big team |
| 10 | Context layer plus agents | One operational database plus single-job agents that log every run | Big team (later) |
| 11 | Repo plus graph | A git repo as the brain, with a search or graph layer when it grows | Technical teams |

### Open-source templates worth reading

If you want to see how others laid out a brain, these are public. Read them for ideas. Don't copy a folder structure wholesale; the interview decides yours.

- **Castaldo-Solutions/company-brain-template:** every fact file has `verified_on` and `review_every`; a validator flags stale files still marked current. https://github.com/Castaldo-Solutions/company-brain-template
- **mondayrunner/company-brain:** an empty brain plus an interview order to fill it ("paste 3 texts you're proud of"). https://github.com/mondayrunner/company-brain
- **DINAKAR-S/company-ai-os:** an `/onboard` interview that builds your instance; `mistakes.md` read at the start of every session. https://github.com/DINAKAR-S/company-ai-os
- **marcogalluccio/company-brain-os:** for 2 to 5 people on git; says plainly that beyond 5 it needs splitting. https://github.com/marcogalluccio/company-brain-os
- **mariomile/company-brain-template:** a decision log with context, options, consequences, when to revisit and who disagreed. https://github.com/mariomile/company-brain-template
- **dmoka/brain-template:** `taste.md` (never, prefer, tie-breakers), `sources/` never edited, and capture, triage, lint and ask skills. https://github.com/dmoka/brain-template
- **garrytan/gbrain:** cited memory over markdown, shared across several agents. https://github.com/garrytan/gbrain
- **Andrej Karpathy, LLM wiki gist:** ingest, query, lint; raw stays raw. https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

Collected Nov and Dec 2026. Repos change; read the current README before you borrow from one.
