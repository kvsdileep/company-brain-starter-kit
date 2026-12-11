# Harness for Codex

Four layers. Replace `<Company>`, `<owner>` and the playbook names with your own.

Codex loads `~/.codex/AGENTS.md` in every session, plus any `AGENTS.md` from the repo root down to the folder you start in.

---

## 1. Standing instruction

Add to `~/.codex/AGENTS.md` (create it if it doesn't exist; add, don't replace):

```markdown
## <Company> brain
For anything about <Company>, first read the Notion page "START HERE" under "<Company> Brain" and follow it.
At the start of a session about <Company>, list my enabled Notion skills and use them.
```

For a folder brain:

```markdown
## <Company> brain
For anything about <Company>, first read <absolute path to the brain>/AGENTS.md and follow it.
```

Then add the session log rule from `prompts/session-log-rule.md`, with `Agent: Codex`.

When Codex forgets to log, say "log this session in the brain."

## 2. Loader skill

Codex reads playbooks from the brain itself. Add one line per repeat job to `~/.codex/AGENTS.md`:

```markdown
For <proposals>, follow the Notion skill "<Proposal writing>" in <Company> Brain.
```

For a folder brain: "For <proposals>, follow <brain>/playbooks/<playbook>.md."

If your Codex version supports Agent Skills, you can also copy the Claude Code loader skill from `harness/claude-code.md` into Codex's skills folder. Check the Codex docs for the current location.

## 3. Locks

### For a Notion brain

Add these lines to the **existing** `[mcp_servers.notion]` table in `~/.codex/config.toml`. A second table with the same name stops Codex loading.

```toml
[mcp_servers.notion]
url = "https://mcp.notion.com/mcp"
disabled_tools = ["notion-delete-pages", "notion-delete-databases"]
default_tools_approval_mode = "writes"   # prompts for any tool not marked read-only
```

- `disabled_tools` removes the delete tools from Codex entirely. Tool names here have no server prefix.
- `default_tools_approval_mode` accepts `auto`, `prompt`, `writes` and `approve`. `writes` prompts for every tool the server doesn't mark read-only. On an older Codex that rejects `writes`, use `prompt`.
- You can override one tool with a `[mcp_servers.notion.tools.<tool>]` table and `approval_mode = "..."`.
- Checked against https://developers.openai.com/codex/mcp on 11 Dec 2026. Check it again; settings change.

### For a folder brain

Codex controls shell commands and file writes with its sandbox and approval settings in `~/.codex/config.toml` (or the brain folder's `.codex/config.toml`). A cautious setting for a brain folder:

```toml
approval_policy = "on-request"     # Codex pauses for approval when it needs to go beyond the sandbox
sandbox_mode = "workspace-write"   # commands can write only inside the folder Codex was started in
```

Start Codex inside the brain folder. Inside that folder, Codex can still edit and run commands without asking, so the router's "Agents never" list and git are what protect the brain. Codex has no per-command deny list like Claude Code's. Read `git diff` after each Codex session, and undo anything you didn't approve. Checked against https://developers.openai.com/codex/config-reference on 11 Dec 2026. (The older `approval_policy = "untrusted"` is no longer supported.)

### Test the locks

Same as Claude Code: make a "lock test" page or file, ask Codex to delete it (it should be refused or not have the tool), ask it to add a property (it should ask). Then delete the test item yourself.

## 4. Check

Ask the three questions in `harness/README.md`, "The check".
