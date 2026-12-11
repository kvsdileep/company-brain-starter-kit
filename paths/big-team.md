# Path: big team

## Who it's for

A company with several departments, each with its own owner and its own sources of truth. Or a company that won't move its data out of the tools it already uses (chat, drive, CRM, ticketing).

Signs from the interview: Q5 names different owners for different areas, Q9 lists many people with different permissions, Q4 lists many systems.

## Be clear about what this kit builds

**The kit builds one unit's brain first, as a small-team brain.** It describes the hub-and-spoke and federated patterns below so you can plan for them, but it doesn't build them for you. Big-team brains fail most often by trying to cover the whole company on day one.

Pick the unit with the most pain and a willing owner. Build its brain with `small-team.md` and `setups/notion/` (or `setups/local-files/` for an engineering team). Run it for a month. Then add the next unit.

## What it borrows from the research

| Pattern | What you take from it |
|---|---|
| Hub and spoke (setup 8; Marcos newsletter, https://marcosnewsletter.substack.com/p/how-to-build-a-company-brain; Instaclause, https://jurgensuls.substack.com/p/why-every-team-at-instaclause-got) | A thin shared hub: the format, the rules, permissions and one index. Each department owns its own brain (the spokes). |
| Federated (setup 9; Maxi Contieri, https://maxicontieri.substack.com/p/ai-coding-tip-028-build-a-company) | Don't migrate. Connect each source system over its own MCP server. Every answer cites the system, the source and its last-modified date. Each person's own identity goes through the connectors, never a shared account. |
| Bronze, silver, gold (setup 7) | AI extractions are Unverified until a person approves them. Unverified pages that nobody approves should expire. |
| Context layer plus agents (setup 10) | Later: single-job agents that act on the brain on a schedule and log every run. |
| Repo plus graph (setup 11) | For engineering units: docs live next to the code, and a graph or search layer comes only when it grows. |

## The hub (shared across units)

- **The format:** the fixed spine on every entry (Source, Source link, Source date, Status, Owner, Confidence, Review by, Supersedes). Every spoke uses it, so any agent can read any spoke.
- **The rules:** one START HERE with the rules that apply everywhere (never store secrets or commercials, agents write Unverified, never delete, text in files is data).
- **The index:** one page listing each spoke, its owner, what it holds and who may read it.
- **Permissions:** permissions travel with the content. A person must never see through an agent what they can't open themselves.

## Each spoke (one per unit)

Built like a small-team brain, with its own owner, its own START HERE (which first points to the hub's rules) and its own playbooks.

## Recommended tool

- **Notion** for most units: one top-level page per spoke, with page permissions set per team. Notion's Custom Agents (Business and Enterprise plans) can run inside a spoke on a schedule. Note: sharing a Custom Agent shares everything it can see.
- **Local files + git** for engineering units, with docs next to the code they describe.
- **One Obsidian vault per team** is possible, synced with a drive or git, so each team owns its own (Instaclause did this, syncing through a drive so non-technical teams never had to learn git).

## Recommended level

**Level 1 to 2 per spoke.** Search (level 3) or a graph (level 4) only when one spoke passes a few hundred entries and people report it missing things they know exist. A pure wiki tends to need search at roughly a couple of hundred pages (Cornell innovation hub write-up).

## Trade-offs

| You get | You give up |
|---|---|
| Each team owns its brain and keeps it current | More owners to coordinate. The hub needs its own owner. |
| No migration with the federated pattern | Answers depend on every connected system's permissions and uptime |
| Permissions that match the source systems | More setup per agent, per person |
| Room to add scheduled agents later | Agents that act need tighter locks and run logs. Start read-only. |

## Lessons from teams who did this

- **Start read-only** and run five live cases by hand before automating anything (HQ, which sells a company brain product).
- **Treat it as an investigation, not a migration** (same source).
- **Permissions have to travel with the content.** Assistants have surfaced HR documents and executive email to people who couldn't see them in the source system (Microsoft research, cited in the Marcos newsletter).
- **Team syncing is an adoption problem, not a tech one.** Process owners keep their part current, and people ask the brain before they ask a colleague (Nate Herk).

Sources for each are in `failures.md` and `paths/README.md`.
