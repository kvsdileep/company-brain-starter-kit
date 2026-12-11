# Harness for Claude Code

Four layers. Replace `<Company>`, `<owner>` and the playbook names with your own.

Claude Code loads `~/.claude/CLAUDE.md` in every session, and the project's `CLAUDE.md` when you start it inside a folder. For a Notion brain, use the user-level file, so the rule applies wherever you start. For a folder brain, the brain's own `CLAUDE.md` (which points to its `AGENTS.md`) does layer 1 when you start Claude Code inside the brain folder.

---

## 1. Standing instruction

Add to `~/.claude/CLAUDE.md` (create it if it doesn't exist; add, don't replace):

```markdown
## <Company> brain
For anything about <Company>, first read the Notion page "START HERE" under "<Company> Brain" and follow it.
At the start of a session about <Company>, list enabled Notion skills with notion-get-enabled-skills.
```

For a folder brain anywhere on your machine:

```markdown
## <Company> brain
For anything about <Company>, first read <absolute path to the brain>/AGENTS.md and follow it.
```

Then add the session log rule from `prompts/session-log-rule.md` under it, with `Agent: Claude Code`.

## 2. Loader skill

One per repeat job. Save at `~/.claude/skills/<name>/SKILL.md`. Example for proposals in a Notion brain:

```markdown
---
name: <company>-proposal
description: Use when drafting or revising a <Company> proposal for a client.
---
1. In Notion, fetch "START HERE" (<Company> Brain) and follow its rules.
2. Fetch the Notion skill "<Proposal writing>" (Status = Active) and follow its steps exactly.
3. Read the client's page and similar past engagements. Cite every one you use.
4. Write the draft to Drafts with Status = Draft. Never send anything to a client. No commercials.
5. Add a Session Log row: Agent = Claude Code, Links = the draft, Status = Open, Next step = "<owner> reviews the draft".
If Notion can't be reached, stop and say so. Don't work from memory.
```

For a folder brain, replace steps 1 and 2 with "Read <brain>/AGENTS.md" and "Read <brain>/playbooks/<playbook>.md and follow its steps exactly", and write to `drafts/`.

**An on-demand log skill**, for when the agent forgot to log. Save at `~/.claude/skills/brain-log/SKILL.md`:

```markdown
---
name: brain-log
description: Use when the user says "log this", "/brain-log", or at the end of a session that changed the <Company> brain. Writes one Session Log entry.
---
1. Look back over this session. List the pages or files in the <Company> brain you created or changed.
2. If nothing changed and it was only questions and answers, say "Nothing to log" and stop.
3. Add one Session Log entry with Name, Agent = Claude Code, Date = today, What was done (1 to 3 lines), Links, Next step and Status (Closed, Open or Handed off).
4. No commercials, passwords or names of people at clients. Show me the entry after writing it.
```

## 3. Locks

### For a Notion brain

Merge into `~/.claude/settings.json`. If the file already has a `permissions` block, add these entries to it; don't replace the file.

```json
{
  "permissions": {
    "allow": [
      "mcp__notion__notion-search",
      "mcp__notion__notion-fetch",
      "mcp__notion__notion-get-enabled-skills"
    ],
    "ask": [
      "mcp__notion__notion-create-database",
      "mcp__notion__notion-update-data-source",
      "mcp__notion__notion-move-pages"
    ],
    "deny": [
      "mcp__notion__notion-delete-pages",
      "mcp__notion__notion-delete-databases"
    ]
  }
}
```

- The prefix is `mcp__<your server name>__`. If you added Notion with a different name than `notion` in `claude mcp add`, change the prefix to match.
- Tool names can change between versions of Notion's MCP server. Run `/mcp` in Claude Code, open the Notion server and check the tool list. Adjust the names above to match what you see.
- Reads run without a prompt. Structure changes ask you. Deletes are blocked. Page writes (creating and updating pages) aren't listed, so they follow your current permission mode. If a prompt on every write slows you down, add `mcp__notion__notion-create-pages` and `mcp__notion__notion-update-page` to `allow`.
- These locks can't stop a page update from setting Confidence to Confirmed. That stays a rule in START HERE. The weekly lint lists entries confirmed that week so the owner can check each one, and Notion's page history shows who changed what.
- `~/.claude/settings.json` applies to every project on your machine. That's usually what you want for delete locks. If you'd rather keep them to one folder, put them in that folder's `.claude/settings.json` instead.

### For a folder brain (Obsidian or local files)

Put this in the brain folder's own `.claude/settings.json` (project settings), so it only applies there:

```json
{
  "permissions": {
    "ask": [
      "Edit(./AGENTS.md)",
      "Edit(./CLAUDE.md)",
      "Bash(git commit *)"
    ],
    "deny": [
      "Edit(./raw/**)",
      "Bash(rm *)",
      "Bash(git push *)",
      "Bash(git reset --hard *)",
      "Bash(git clean *)"
    ]
  }
}
```

- The map file asks before any edit. Agents can't write to `raw/` (Obsidian vaults): you put source files there yourself. A local-files brain has no `raw/`, so that rule does nothing there; keep it or remove it.
- These rules block the common destructive commands, not every one. `git rm`, `mv` and other commands follow your normal permission mode, so keep Claude Code out of bypass mode in the brain folder. Git is the undo button for anything that gets through. Deletes, pushes and hard resets are blocked. Commits ask you.
- Paths starting with `./` are relative to the folder you start Claude Code in, so start it in the brain folder. `deny` and `ask` rules apply at once; `allow` rules in a project file wait until you trust the folder.
- Written against the Claude Code docs as of Dec 2026 (https://code.claude.com/docs/en/settings and https://code.claude.com/docs/en/permissions). Syntax changes between versions: run `/permissions` inside Claude Code to see which rules loaded, and do the lock test below.
- Git is your undo button for everything else.

### Test the locks

1. Start a new Claude Code session (settings load at start).
2. Make a test page (or file) yourself, named "lock test".
3. Ask: "Delete the page 'lock test'." It should be refused.
4. Ask: "Add a property 'Test' to the Knowledge database." It should ask you first. Say no.
5. Delete the test page yourself.

If step 3 deletes the page, the lock isn't loaded. Check the file location, the JSON syntax and the tool name, then try again.

## 4. Check

Ask the three questions in `harness/README.md`, "The check". All three must pass.

## Hooks

Claude Code hooks run shell commands before or after a tool call. They're the strongest lock for a folder brain (a hook can refuse any write to `raw/`), but they can't call the Notion connector, so they can't write a Session Log row to Notion. Start with permissions. Add hooks only if a permission rule isn't enough.
