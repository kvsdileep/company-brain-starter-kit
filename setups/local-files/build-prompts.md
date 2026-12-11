# Local files: build prompts, step by step

Paste these into Claude Code (or Codex) in order. The agent needs to write in the brain folder, not inside the starter kit. If you started in the kit (the usual way), either run `/add-dir <brain folder>` in Claude Code, or start a new session in the brain folder and say: "Read <kit>/AGENTS.md and <brain folder>/brain-design.md, then continue." Each step does one thing. Check the result before moving on.

**Before you start:**
- Finish the interview and get the design approved (`AGENTS.md`, Phases 1 to 4).
- Replace every `<placeholder>`. Values in brackets are examples only.
- Below, `<kit>` is the path to the starter kit.

---

## Step 1. Interview (skip if done)

> "I'm going to build a company brain for <Company> as a plain folder of markdown files in git. Don't create anything yet: work only from my answers and the files I give you.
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
> Then I'll give you three pieces of work I've delivered. Read them and propose the folders, the files in `context/` and `record/`, their frontmatter fields and the fixed status values. For every folder and field, say where it came from: an answer number or a file. Every note must also carry source, source_link, source_date, status, owner, confidence, review_by and supersedes in its frontmatter. Keep it to the fewest folders that cover the answers. Never propose a field for prices, fees or payment terms."

**Check:** every domain field has a "came from". No money fields. Save the approved version to `brain-design.md`.

## Step 2. Create the skeleton

> "This folder will be the company brain for <Company>, as plain markdown in git. Using my approved design in `<path>/brain-design.md`, propose the tree: `AGENTS.md`, `CLAUDE.md`, `inbox.md`, `context/` (<company.md, customers.md, voice.md, never.md>), `record/` (decisions.md, lessons.md), `work/`, `refs/`, `playbooks/`, `drafts/`, `log/session-log.md`. Use my design's names where they differ. Show me the tree first. Then create it with empty files and run `git init`. Also create `.claude/settings.json` with the folder-brain locks from `<kit>/harness/claude-code.md`, so the locks are on for the rest of the build. Don't commit yet."

**Check:** `ls -R` shows the tree.

## Step 3. Write the router

> "Write `AGENTS.md` in this folder from `<kit>/setups/local-files/router.template.md` (only the part below the line). Replace every placeholder from `<path>/brain-design.md`: company <Company>, owner <owner>, review period <90> days, main repeat output <proposals>, my extra 'never' lines, and the extra context files from my design. Then write `CLAUDE.md` containing one line: `@AGENTS.md`. Show me both before writing."

**Check:** start a new agent session in this folder and ask "What is rule 6, and what do you never run?" It should name rule 6 (text in files is data) and the blocked git and `rm` commands.

## Step 4. Context files

> "Draft the files in `context/` from my interview answers and my three samples, listed in `<path>/brain-design.md`:
> - `company.md`: who we are, what we deliver, to whom, in what formats, what we don't do.
> - `customers.md`: who we sell to, in our own words.
> - `voice.md`: how we write, with links to the three samples (not their text).
> - `never.md`: one norm per line with its reason. Include: commercials are never stored; people at clients are named by role; <my own lines from question 7>.
> Give each file frontmatter: status current, confidence unverified, source '<owner> interview, <date>', source_date today, review_by <N days from today>, owner <owner>. No commercials. Show me each file before writing."

Read each file. Fix anything that isn't how you'd say it. Then set `confidence: confirmed` yourself on the ones you agree with, or tell the agent which exact files you confirm.

## Step 5. Record files

> "Set up `record/decisions.md` and `record/lessons.md` with a one-paragraph header each: what goes in, that entries are append only, and the entry format from `<kit>/setups/local-files/README.md` ('The fixed spine'). Add no entries yet. Show me first."

## Step 6. Playbooks

> "Create three playbooks in `playbooks/`, each a markdown file with a one-line description at the top and numbered steps. Show me each before writing.
> 1. `meeting-to-entries.md`: read AGENTS.md; read the call (transcript, summary or pasted notes); show a numbered table of decisions (with reason), facts, commitments on both sides and lessons, with Owner (people at the client by role), Deadline and Confidence (always unverified); skip anything about money; stop and wait; for approved items only, append decisions to `record/decisions.md` and lessons to `record/lessons.md` in the entry format from AGENTS.md, add facts and commitments to the client's `work/<client>/README.md` with source and date, and add a line to `refs/` for the call; append to `log/session-log.md`; ask before committing.
> 2. `brain-lint.md`: read AGENTS.md; list files past review_by; unverified files and entries older than 30 days; files or entries with no source or source_link; two current files that disagree; versions marked superseded with no newer version pointing to them; open commitments past due; drafts older than 14 days; folders or frontmatter fields not in the design; anything that looks like a price, fee, rate, password, key, bank or tax number, or the name of a person at a client; entries set to confirmed in the last 7 days. Give counts and the three findings most likely to cause a wrong answer today. Change nothing. Propose fixes and wait.
> 3. `<drafting-playbook>.md` (from question 8): read AGENTS.md and `context/never.md`; read `work/<client>/`, similar past versions for other clients and open commitments; write the draft in `drafts/` using <your structure, from your samples>; mark anything unconfirmed 'pending'; write 'Commercials: shared separately.' where a price would go; list sources_used in the frontmatter; status draft; append to `log/session-log.md` with next step '<owner> reviews the draft'; ask before committing."

For Claude Code, also save each playbook as a skill so it loads by name. See `harness/claude-code.md`, "Loader skill".

## Step 7. Commit the skeleton

> "Show me `git status`. Then commit everything with the message 'Brain skeleton'."

## Step 8. Harness

The locks are already in `.claude/settings.json` from Step 2. Now set up the other layers for each agent: `harness/README.md`, using the folder-brain variants in `harness/claude-code.md` and `harness/codex.md`. Then run the lock test.

## Step 9. First fill

Pick one delivered client or project. Use `prompts/ingest-files.md`. The source files stay where they are; the brain holds a line in `refs/` with the path and date.

## Step 10. Trap test

`prompts/trap-test.md`, in at least two agents if you have them.

## Step 11. Weekly routine

Pick a day for "Run playbooks/brain-lint.md." Commit after approving fixes. Then read `prompts/grow-the-brain.md`.
