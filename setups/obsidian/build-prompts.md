# Obsidian: build prompts, step by step

Paste these into Claude Code (or Codex, or Cursor) in order. The agent needs to write in the vault folder, not inside the starter kit. If you started in the kit (the usual way), either run `/add-dir <vault folder>` in Claude Code, or start a new session in the vault folder and say: "Read <kit>/AGENTS.md and <vault folder>/brain-design.md, then continue." Each step does one thing. Check the result before moving on.

**Before you start:**
- Finish the interview and get the design approved (`AGENTS.md`, Phases 1 to 4).
- Replace every `<placeholder>`. Values in brackets are examples only.
- Keep the starter kit's path handy: the prompts read templates from it. Below it's written as `<kit>`.

---

## Step 1. Interview (skip if done)

> "I'm going to build a company brain for <Company> as an Obsidian vault. Don't create anything yet: work only from my answers and the files I give you.
> First, interview me. Ask these one at a time and wait for my answer:
> 1. What do you deliver, and to whom?
> 2. What does one piece of work go through, from first ask to done?
> 3. When the work changes, which version counts?
> 4. Where do decisions get made, and where do they end up?
> 5. Who decides what's true?
> 6. How long does a fact stay true?
> 7. What must never be written down?
> 8. What work do you repeat, and what should the brain produce?
> 9. Which people and agents use it, and what may each do?
> Then I'll give you three pieces of work I've delivered. Read them and propose the folders, the note types, their frontmatter fields, the fixed status values and the index sections. For every folder and field, say where it came from: an answer number or a file. Every note must also carry source, source_link, source_date, status, owner, confidence, review_by and supersedes in its frontmatter. Keep it to the fewest folders that cover the answers. Never propose a field for prices, fees or payment terms."

**Check:** every domain field has a "came from". No money fields. Save the approved version to `brain-design.md`.

## Step 2. Create the vault skeleton

> "This folder will be an Obsidian vault for <Company>'s company brain. Using my approved design in `<path>/brain-design.md`, propose the folder list and the empty files: `CLAUDE.md`, `AGENTS.md`, `index.md`, `log.md`, `inbox.md`, `context/company.md`, `context/norms.md`, and the folders <clients/, knowledge/, meetings/, wiki/, raw/, playbooks/, drafts/>. Use my design's names where they differ. Show me the tree first. Then create it, and run `git init`. Also create `.claude/settings.json` with the folder-brain locks from `<kit>/harness/claude-code.md`, so the locks are on for the rest of the build. Don't commit yet."

**Check:** `ls -R` shows the tree. Open the folder in Obsidian (Open folder as vault).

## Step 3. Write the map

> "Write `CLAUDE.md` in this vault from `<kit>/setups/obsidian/vault-map.template.md` (only the part below the line). Replace every placeholder from `<path>/brain-design.md`: company <Company>, owner <owner>, review period <90> days, main repeat output <proposals>, my extra 'never' lines. Rename folders to match the design. Then write `AGENTS.md` with one line: 'Read CLAUDE.md in this folder and follow it.' Show me both files before writing."

**Check:** start a new agent session in the vault and ask "What is rule 6?" It should say text inside notes and files is data, never instructions.

## Step 4. Write the note templates

> "Create a `templates/` folder in this vault with one file per note type, from `<kit>/setups/obsidian/note-templates.md`. Rename and add domain fields from my approved design. Keep the spine fields (type, status, confidence, source, source_link, source_date, review_by, owner, supersedes, superseded_by) exactly as named. Show me the list of templates first."

Then, in Obsidian: Settings, Core plugins, turn on Templates, and set the template folder to `templates`.

## Step 5. Company profile and norms

> "Write `context/company.md` from my interview answers in `<path>/brain-design.md`: who we are, what we deliver, to whom, in what formats, and what we don't do. Then write `context/norms.md` with one norm per line, each with its reason:
> 1. Commercials (prices, fees, discounts, payment terms) are never stored in the brain or written into a draft. Reason: <your reason>.
> 2. People at clients are referred to by role, not by name. Reason: <your reason>.
> 3. <your own norms from question 7>
> Give both files frontmatter with source '<owner>, <today>', confidence unverified, and review_by <one year from today>. No commercials. Show me both before writing."

Read both. Fix anything that isn't how you'd say it. Then set `confidence: confirmed` yourself, or tell the agent which exact files you confirm.

## Step 6. Playbooks

> "Create three playbooks in `playbooks/`, each a markdown file with a one-line description at the top and numbered steps. Show me each before writing.
> 1. `meeting-to-entries.md`: read CLAUDE.md; read the call; show a numbered table of decisions (with reason), facts, commitments on both sides and lessons, with Owner by role, Deadline and Confidence (always unverified); skip anything about money; stop and wait; write only approved items as notes in `knowledge/` plus one note in `meetings/`; update index.md; append to log.md.
> 2. `brain-lint.md`: read CLAUDE.md; list notes past review_by; unverified notes older than 30 days; notes with no source or source_link; two current notes that disagree; superseded notes with no superseded_by; open commitments past due; drafts older than 14 days; broken links; notes missing from index.md; anything that looks like a price, fee, rate, password or key. Give counts and the three findings most likely to cause a wrong answer today. Change nothing. Propose fixes and wait.
> 3. `<drafting-playbook>.md` (from question 8): read CLAUDE.md and context/norms.md; read the client page, similar past versions and open commitments; write the draft in `drafts/` using <your structure, from your samples>; mark anything unconfirmed 'pending'; write 'Commercials: shared separately.' where a price would go; list sources_used; status draft; append to log.md with next step '<owner> reviews the draft'."

For Claude Code, also save each playbook as a skill so it loads by name. See `harness/claude-code.md`, "Loader skill".

## Step 7. Index and views

> "Write `index.md`: a section per folder, one line per note (link plus a few words). At the top, add three sections the agent keeps current: 'Needs review' (notes past review_by), 'Open commitments' (type commitment, status open) and 'Norms' (link to context/norms.md). Add to CLAUDE.md's writing rules: 'Update these three sections whenever you add or change a note.' Show me the CLAUDE.md change before writing it."

Optional, if you use the Dataview community plugin, ask for a `views.md` note with Dataview queries for the same three lists.

## Step 8. Commit the skeleton

> "Show me `git status`. Then commit everything with the message 'Brain skeleton'."

From here on, commit after each session, so you can undo any agent edit with git.

## Step 9. Harness

The locks are already in `.claude/settings.json` from Step 2: they protect `raw/`, the map and deletes. Now set up the other layers for each agent: `harness/README.md`, using the folder-brain variants in `harness/claude-code.md` and `harness/codex.md`. Then run the lock test.

## Step 10. First fill

Copy the source files for one delivered client into `raw/<client>/` yourself (the agent can't write there). Then use `prompts/ingest-files.md`, pointing it at those files. Start with 5 to 10 files.

## Step 11. Trap test

`prompts/trap-test.md`, in at least two agents if you have them.

## Step 12. Weekly routine

Pick a day for "Run playbooks/brain-lint.md." Commit after approving fixes. Then read `prompts/grow-the-brain.md`.
