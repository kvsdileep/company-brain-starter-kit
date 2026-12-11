# Company Brain Starter Kit

A kit for building a company brain: one shared place that people and AI agents read from and write to, so every agent gives the same, sourced answer.

You don't read this kit end to end. You give it to your agent. The agent interviews you, recommends a setup, and builds the brain with you, one approved step at a time.

---

## What a company brain is

Think of a restaurant. It runs on four things:

| Layer | In a restaurant | In a company brain |
|---|---|---|
| **Knowledge** | The pantry and the logbook. What's in stock. Table 4 is allergic to nuts. | Clients, projects, versions, decisions, facts, meetings. Each with a source and a date. |
| **Expertise** | The recipes. | Playbooks and skills: how you do repeat work. |
| **Norms** | The house rules. Never serve chicken left out for two hours. | Rules that must never be broken: what never gets written down, what agents may never do. |
| **Harness** | The order rail, the shift handover, the whiteboard everyone reads first. | A front door page every agent reads first, a session log, saved views, locks in each agent's settings, and a weekly check. |

A recipe doesn't know the rice ran out yesterday. **The skill holds the how. The brain holds what's true now.** You need both.

## The rule

**No source, no entry. No entry, no answer.**

Every entry has a source, a date, a status and an owner. When a fact changes, the new entry supersedes the old one, and the old one stays as history. Agents write entries as Unverified; only a person confirms them. When the brain has nothing on a question, the right answer is "I don't know", plus the source that would answer it.

A confident wrong answer is worse than no answer.

---

## How to use this kit

1. **Get the kit onto your machine.** Clone it or download the ZIP.
   ```bash
   git clone https://github.com/kvsdileep/company-brain-starter-kit.git
   ```
2. **Open it in your agent.** Claude Code, Codex, Cursor, or any agent that reads `AGENTS.md`.
   ```bash
   cd company-brain-starter-kit
   claude
   ```
3. **Say:**
   > "Read AGENTS.md and help me build my company brain."
4. **Answer the interview.** Nine questions, about 20 minutes. Then hand over three pieces of work you've delivered.
5. **Approve each step.** The agent proposes a path, a tool and a design. Nothing is built until you say yes, and it asks again before every write.

The agent keeps its progress in a `brain-design.md` file in the folder you choose for your brain. If you stop halfway, start a new session, point the agent at that file, and it picks up where it stopped.

**Want to see the result first?** Read the worked example in `examples/fernhill-training/`. It's a made-up training firm taken through the whole process.

---

## The three paths

The kit covers three paths. Your agent recommends one after the interview.

| Path | For | Usually built in | Start at |
|---|---|---|---|
| **Individual** | One person: a solo founder, consultant, freelancer | Local files or Obsidian | Level 1: a router file and a few folders |
| **Small team** | 2 to about 15 people who share clients and decisions | Notion (a database brain) | Level 1 to 2: a front door page and five to eight databases |
| **Big team** | Several departments, or a company that won't move tools | One unit's brain first, then hub and spoke | One department's brain, built like a small team's |

Full details, research patterns and trade-offs: `paths/`.

## The three tool setups

| Setup | What it is | Best when |
|---|---|---|
| `setups/notion/` | A database brain in Notion, connected over Notion's MCP server | A team, people who don't use a terminal, more than one agent |
| `setups/obsidian/` | A markdown vault with a map file, frontmatter on every note, and a log | One person who likes plain files and wants to see links |
| `setups/local-files/` | A plain folder in git with a router file, context, a decisions log and an inbox | One technical person, or a small technical team on git |

Each setup has step-by-step prompts you can paste into Claude Code (or any agent) to design and build it.

---

## What's in the kit

```
AGENTS.md                  Instructions for the agent (read first)
CLAUDE.md                  Points Claude Code to AGENTS.md
interview/
  questions.md             The nine questions, what each builds, and the 3 samples step
  brain-design.template.md The progress file the agent keeps for your build
paths/
  README.md                How to choose a path, a tool and a level
  individual.md
  small-team.md
  big-team.md
setups/
  notion/                  Database brain in Notion
  obsidian/                Vault brain in Obsidian
  local-files/             Plain folder + git
prompts/                   Copy-paste prompts for daily use
harness/                   Make every agent use the brain, every time
failures.md                What broke in other people's brains, and the rule each one gave us
examples/fernhill-training/ A worked example (made-up company)
```

---

## Before you start

- **Check your company's AI policy** before you connect a work account to any agent. Anything an agent reads goes to its model provider.
- **Agents see what you see.** When you connect an agent to Notion or a drive, it can reach everything your account can reach. Keep the brain on one page or in one folder, and tell the agent to stay inside it.
- **Start small.** One delivered client or project, then the trap test, then more. Teams that import everything on day one spend weeks cleaning up.
- **Upkeep is the real work.** Plan about ten minutes a week for the lint report and for approving drafts. A brain nobody checks goes stale within a few months.

## Where the ideas come from

This kit borrows from many people who built brains in public and wrote down what broke. Every story in `failures.md` has its source link. The setups draw on Andrej Karpathy's LLM wiki pattern, Nate Herk's five levels, the GTMnow context-vs-record split, and the open-source company brain templates listed in `paths/README.md`. Where a source sells a product or was sponsored, the kit says so.

## License

MIT. See `LICENSE`.
