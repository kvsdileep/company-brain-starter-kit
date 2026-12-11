# Path: small team

## Who it's for

2 to about 15 people who share clients, projects and decisions. One owner decides what's true, or a few owners each own an area. Several agents (Claude Code, Codex, Grok Bot, the Claude app) read the same brain. Not everyone uses a terminal.

Signs from the interview: Q5 names one or two people, Q9 lists teammates and more than one agent, Q4 says decisions happen on calls.

## What it borrows from the research

| Pattern | What you take from it |
|---|---|
| Database brain (setup 6) | The core. One set of databases with a fixed schema: source, source date, status, owner, supersedes. |
| Bronze, silver, gold (setup 7, Rohit Katiyar at GoTixi, https://rohitkatiyar.substack.com/p/the-blueprint-for-building-a-company) | One rule: **the AI proposes, a person approves.** Agents write Unverified; only a person confirms. |
| Context vs record (setup 4, GTMnow, https://thegtmnewsletter.substack.com/p/ai-second-brain-gtm-teams) | Facts update (a new entry supersedes the old one). Decisions are append only and keep their reason. |
| Map-first OS (setup 2) | A START HERE page every agent reads before anything else. |
| Federated (setup 9) | **Link live data, don't copy it.** Files, CRM and chat stay where they are. |

No single pattern wins. The core comes from one, and a rule from each of four others.

## Recommended tool

**Notion**, as a database brain. Reasons:
- A non-technical team can read it, fix it and add views without code.
- Fields, fixed dropdowns and relations make status and versions visible.
- Every major agent connects to it over Notion's MCP server, so they all get the same answer.
- Playbooks can be saved as Notion Skills, so every connected agent loads the same how-to.

**Local files + git** is the alternative if everyone on the team is technical. It works well up to about 5 people (the marcogalluccio template says the same), then needs splitting into areas.

**Obsidian** is a weak fit for a team. A vault is personal, sits on one laptop, and cloud agents can't reach it. If you must, use one vault per team and a sync tool, and read `big-team.md`.

See `setups/notion/`.

## Recommended level

**Level 1 to 2.** A START HERE page plus five to eight databases. No vectors, no graph. Forty clients and a few hundred entries are well within what saved views and search handle.

## What to build first

The usual shape. The interview renames and trims it.

| Table | One row per | Comes from |
|---|---|---|
| START HERE (a page) | n/a: the rules every agent reads first | Q7, Q9 |
| Clients (or Projects, Accounts) | client or project | Q1 |
| Engagements (or Versions, Deliverables) | version of a piece of work, linked by Supersedes | Q1, Q2, Q3 |
| Knowledge | fact, decision, norm, lesson, commitment | Q4, Q5, Q6, Q7 |
| Meetings | call, linked to its recording | Q4 |
| Playbooks | repeat job, saved as a skill | Q8 |
| Drafts | piece of agent work waiting for approval | Q8, Q9 |
| Session Log | agent working session | Q9 |

## Trade-offs

| You get | You give up |
|---|---|
| A brain the whole team can read and fix | Some lock-in to Notion. You can export everything, and skills follow an open format, but moving takes work. |
| Status, versions and owners visible in views | Upkeep: about ten minutes a week on the lint report, plus approving drafts. |
| The same answer from every connected agent | Agents connected to Notion see everything your account sees. The brain must live on one page, and the Scope rule in START HERE tells agents to stay inside it. |
| Starts on the Free plan (MCP, skills and memories all work there) | On Free, Notion meters SQL queries across the whole workspace. Agents should read through saved views, which aren't metered. Heavy daily use may need the Business plan. Check current plans before you decide. |

## When to move to the big-team path

- A second department wants its own brain with its own owner.
- Different people must not see each other's entries.
- The team won't move key data out of the tools it already uses.
