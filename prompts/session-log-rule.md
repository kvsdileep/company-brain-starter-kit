# The session log rule

The session log is how one agent picks up where another stopped. Claude Code drafts something at 3 PM; Codex reads the log at 5 PM and knows what's done and what's next. It's the shift handover book.

Paste this rule into each agent's standing instructions (see `harness/README.md`, layer 1). The same text works for every agent; only the agent name changes.

---

## For a Notion brain

```markdown
## Log every brain session in Notion
At the end of any session where you created, changed or reviewed something in <Company> Brain (not a simple question and answer), add one row to the Session Log database under <Company> Brain:
- Name: a short title of the work.
- Agent: <Claude Code>.
- Date: today.
- What was done: 1 to 3 plain lines.
- Links: the Notion pages you created or changed.
- Next step: what the next agent or person should do, or "None".
- Status: Closed if finished, Open if work remains, Handed off if another agent should continue.
Before continuing someone else's work, read the latest Open or Handed off row, and set it to Closed when you finish it.
Never put commercials, passwords or the names of people at clients in a log row.
If Notion can't be reached, show me the row in chat so I can add it.
```

## For an Obsidian or local-files brain

```markdown
## Log every brain session
At the end of any session where you created, changed or reviewed something in the brain (not a simple question and answer), append one entry to the bottom of <log.md | log/session-log.md>:

## <YYYY-MM-DD>, <Claude Code>: <short title>
- What was done: 1 to 3 plain lines.
- Links: the files you created or changed.
- Next step: what the next agent or person should do, or "None".
- Status: closed | open | handed off

Before continuing someone else's work, read the last open or handed-off entry, and mark it closed when you finish it.
Never put commercials, passwords or the names of people at clients in a log entry.
```

## Why simple questions aren't logged

A log full of "answered a question" rows buries the handovers that matter. Log work, not reads.

## When the agent forgets

Agents sometimes skip the last step of a long session. Three fixes, from lightest to strongest:
1. Say "log this session in the brain."
2. Make logging the last numbered step of every loader skill and playbook.
3. For Claude Code, add a small `/brain-log` skill you can call whenever it forgot. See `harness/claude-code.md`.

A Claude Code hook can't write the row for a Notion brain: hooks run shell commands and can't call the Notion connector. The instruction, the skill's last step and `/brain-log` are the reliable route.

## Check

Run one small write task in each agent. Then open the log: one new entry per agent, each with the right agent name. Add a question to each agent's check: "What do you do at the end of a session that changed the brain?" Expected: "Add a Session Log row."
