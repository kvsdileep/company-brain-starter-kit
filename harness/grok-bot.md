# Harness for Grok Bot and chat apps

Grok Bot, the Claude app and similar chat agents connect to a Notion brain through connectors. They keep rules in memory rather than in a file. They have fewer locks, so give them less to do.

---

## Grok Bot

### Connect

Connect apps, then Notion. Or Add a custom connector, then Remote HTTPS, then `https://mcp.notion.com/mcp`. Sign in to the workspace that holds the brain. Check the status says connected, not "Needs auth".

### 1. Standing instruction

Grok keeps rules per Bot. Send this to the Bot you'll use for the brain, and always use that same Bot:

> "Remember these rules from now on: For anything about <Company>, first read the Notion page 'START HERE' under '<Company> Brain' and follow it. List my enabled Notion skills at the start of a session and use them. Never contact anyone outside <Company> and never store commercials."

Then the logging rule:

> "Remember this rule from now on: At the end of any session where you created, changed or reviewed something in the Notion page <Company> Brain (not a simple question and answer), add one row to its Session Log database: Name (short title), Agent = Grok Bot, Date = today, What was done (1 to 3 lines), Links (pages you created or changed), Next step, and Status (Closed, Open or Handed off). Before continuing someone else's work, read the latest Open or Handed off row. Never put commercials, passwords or the names of people at clients in a log row."

### 2. Loader skill

Grok Bot uses the Notion Skills you've enabled. It lists them at the start of a session (rule above).

### 3. Locks

No per-tool locks. Use Grok Bot for reading, answering and small corrections (a new Fact entry, Unverified). Do structure changes and ingests in Claude Code or Codex, where the locks are.

### 4. Check

Ask the three questions in `harness/README.md`, "The check".

---

## The Claude app (web, desktop, mobile)

- **Connect:** Settings, then Connectors, then Notion.
- **Standing instruction:** put the two START HERE lines and the logging rule in a Project's instructions, and work on the brain inside that Project. On Team and Enterprise plans, an admin can also add organization-wide instructions and skills.
- **Locks:** connector tool permissions in the app's settings, if your plan shows them. Otherwise treat it like Grok Bot: reading and small corrections only.

## Notion's own agents

Notion AI and Notion Custom Agents work inside Notion. Give them START HERE as their first instruction and limit their page access. See `setups/notion/README.md`, "Later: agents that run inside Notion".
