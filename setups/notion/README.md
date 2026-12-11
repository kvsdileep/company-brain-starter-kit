# Setup: a database brain in Notion

One Notion page holds the whole brain: a START HERE page that every agent reads first, and five to eight databases below it. Agents connect over Notion's MCP server, so Claude Code, Codex, Grok Bot and the Claude app all read the same entries and give the same answer.

Best for: the small-team path, and the first unit of the big-team path. See `paths/README.md`.

---

## What you'll end up with

```
<Company> Brain                     (one top-level page; everything lives under it)
├── START HERE                      (rules, "which table for which job", one guide per table)
├── Company profile                 (optional page: who we are, what we deliver, to whom, what we don't do)
├── Clients                         (one row per client or project; opening one shows its 360 view)
├── Engagements                     (one row per version of a piece of work, chained by Supersedes)
├── Knowledge                       (one fact per row: Decision, Fact, Norm, Lesson, Research, Preference, Commitment)
├── Meetings                        (one row per call, linked to the recording and to its entries)
├── Playbooks                       (Notion Skills: step-by-step repeat work)
├── Drafts                          (agent work waiting for a person's approval)
└── Session Log                     (what each agent did, and the next step)
```

The names above are the usual shape. Your interview renames and trims them. A school might have Students and Cohorts. An agency might have Accounts and Campaigns.

## The fixed spine

These fields go on Knowledge (and their equivalents on Engagements). They don't change from brain to brain.

| Field | Type | Why |
|---|---|---|
| Source | Text | Where the entry came from: "Call: onboarding review" or a file name |
| Source link | URL | So anyone can check the entry against its source |
| Source date | Date | When the source said it, not when it was entered |
| Status | Select: Current, Open, Done, Superseded | Which entry is live. Open and Done are for commitments. |
| Owner | Person | Who answers for it |
| Confidence | Select: Unverified, Confirmed | Agents write Unverified. Only a person sets Confirmed. |
| Review by | Date | Source date plus your answer to Q6. After it, the entry is a guess until checked. |
| Supersedes | Relation to the same database | The entry this one replaces. The old one stays, set to Superseded. |

## Saved views to create

Agents read through saved views. Views are never metered, on any plan.

| Database | View | Filter |
|---|---|---|
| Engagements | Current only | Status is Current or Won (or your equivalent) |
| Knowledge | Current only | Status is Current |
| Knowledge | Needs review | Review by is before today, and Status is not Superseded |
| Knowledge | Open commitments | Type is Commitment and Status is Open |
| Knowledge | Norms | Type is Norm and Status is Current |
| Drafts | Approval board | Board grouped by Status |
| Session Log | By agent | Grouped by Agent, newest first |
| Playbooks | Active | Status is Active |

---

## Before you build

1. **Decide where the brain lives.** Your own workspace, or a team workspace. Create one empty top-level page for it, by hand, named "<Company> Brain".
2. **Check who can see it.** In Notion, open Settings, then Connections, and remove integrations you no longer use. Agents connected to Notion can reach everything your account can reach.
3. **Check the plan.** As described in Notion's MCP FAQ when this kit was written (Dec 2026): MCP, Notion Skills and Notion memories work on the Free plan. On Free, SQL queries over databases are metered from one shared allowance for the whole workspace and every agent. Business makes them unlimited. Saved views are never metered, which is why START HERE tells agents to use them. Check the current FAQ before you decide: https://developers.notion.com/docs/get-started-with-mcp and https://www.notion.com/pricing

## Connect your agents

**Claude Code:**
```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp --scope user
```
Then run `/mcp` inside Claude Code, choose `notion`, and sign in. The server name `notion` becomes the tool prefix `mcp__notion__`, which the locks in `harness/claude-code.md` depend on.

**Codex:** add to `~/.codex/config.toml`:
```toml
[mcp_servers.notion]
url = "https://mcp.notion.com/mcp"
```
Then:
```bash
codex mcp login notion
```

**Grok Bot:** Connect apps, then Notion. Or Add a custom connector, then Remote HTTPS, then `https://mcp.notion.com/mcp`. Sign in to your workspace.

**The Claude app (web or desktop):** Settings, then Connectors, then add Notion.

Then set up the four harness layers for each agent: `harness/README.md`.

## About Notion's own setup guide

Notion publishes an official agent setup guide. Ask any connected agent to "set up Notion as my shared context" and it fetches it. It's good for **personal** context. For a company brain, scope it: by default it tells agents to use your whole workspace, which conflicts with the Scope rule in START HERE. Keep START HERE as the brain's own operating guide. Changelog: https://developers.notion.com/prompts/setup/changelog

## Build it

Follow `build-prompts.md` step by step. Each step is one prompt you paste into Claude Code (or any connected agent). Each prompt has `<placeholders>`: fill them from your approved design in `brain-design.md`, never from the examples.

`START-HERE.template.md` is the text for your START HERE page. The build prompts tell the agent to adapt it.

## Later: agents that run inside Notion

Notion Custom Agents (Business and Enterprise plans) live inside Notion and run on their own: on a schedule, when a page is added to a database, or when someone @mentions them. Add them only after the brain has passed the trap test and has a month of entries.

Every, a 25-person company, runs on four of them reading one set of databases: one for priorities, one that turns meetings into tasks (it posts a numbered list and people reply with the numbers to keep), one that interviews people for their quarterly goals, and one daily scorecard. Their advice: start with an interview, describe the outcome rather than the steps, and build the simplest system first. Source: Katie Parrott, "How We Run a 25-person Company on Four AI Agents", Every, 9 Apr 2026, https://every.to/source-code/how-we-run-a-25-person-company-on-four-ai-agents

Before you turn one on:
1. Give it access to the brain page only, view on everything and edit only on the one or two databases it writes to.
2. Sharing a Custom Agent shares everything it can see. Don't share it with people who shouldn't see the whole brain.
3. Its first instruction: "Read START HERE in <Company> Brain and follow it."
4. Add a "Notion agent" option to Session Log's Agent field yourself, by hand.
5. Run it once by hand and read its run log before giving it a trigger.
6. Start with one agent and watch the credits it uses for a week.

Help pages: https://www.notion.com/help/guides/build-your-first-custom-agent and https://www.notion.com/help/custom-agents-sharing-and-permissions
