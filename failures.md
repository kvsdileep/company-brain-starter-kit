# What broke, and the rule it gave us

Every rule in this kit exists because someone else's brain broke. This file keeps each failure next to its rule, so nobody deletes the rule later without knowing why it's there.

Numbers are the authors' own claims unless marked otherwise. Where a source sells a product or was sponsored, it says so. Sources were collected in Nov and Dec 2026. Read the original before you quote a number.

---

## 1. A brain that only answers questions gets abandoned

**What happened:** Luke Pierce, who runs an AI implementation agency, wrote "Company Brains Are Dead. Build This Instead." A folder brain impresses a client at first, and then probably nothing happens. It answers questions but changes none of the work, nothing it does is logged, so nobody can say what it saved, and there's no next phase. He sells the bigger alternative (a shared database the team works in, with agents on top), so weigh it with that in mind.

**The rule:** the brain ends in action. It drafts real work (proposals, plans, reports) under approval, and later runs routines.

**Source:** https://x.com/lukepierceops/status/2130120087738667384

## 2. A brain the team can't read and fix dies

**What happened:** Liam Ottley installed custom Claude Code operating systems for founders, on site. About a day of setup per founder. Founders didn't understand the skills and context systems, and hosting the agents was hard. He moved clients to a hosted platform. His video is a paid sponsorship by that platform, so weigh his reasons with that in mind.

**The rule:** pick a setup the people who'll own it can read and fix. For a non-technical team, that's usually a database brain, not a terminal setup.

**Source:** https://www.youtube.com/watch?v=T2v2pf_uypE (3:37 to 6:05)

## 3. Importing everything on day one

**What happened:** HQ, which sells a company brain product, reported patterns from over 1,300 company brains. Setup behaves like an investigation, not a migration. The teams that did well started read-only, ran five live cases by hand before automating, and saved corrections during daily work instead of asking people to write a wiki.

**The rule:** start with a handful of delivered work and one owner. Interview first. Add more after the trap test passes.

**Source:** https://hqforwork.com/blog/lessons-from-1300-company-brains

## 4. 662 tags

**What happened:** webvise ran an agent-maintained wiki for three months and reached 490 pages and 662 tags. The AI kept adding plausible tags, one at a time. Their fixes: you own the sources, agents own the pages; a fixed set of six operations; and a linter on every commit, because hard checks beat written rules.

**The rule:** every dropdown, status and type is a fixed list. Agents never add fields, options, folders or note types. They propose them, and a person approves.

**Source:** https://www.webvise.io/en/blog/llm-wiki-3-month-report

## 5. The dropped tool, recommended again

**What happened:** @birmeya describes the problem his setup fixes: the agent recommends a tool you dropped months ago, because nothing marks the old note as dead.

**The rule:** every entry has a Status. When something changes, a new entry supersedes the old one, and the old one is marked Superseded.

**Source:** https://x.com/birmeya/status/2130779349414826410

## 6. The clash: two versions, no dates

**What happened:** Nate Herk's example of context clash: a refund policy that changed between March and June. An AI with both versions and no dates can pick either one and state it with confidence. He names four ways context fails: poisoning (a false fact repeated with confidence), bloat (the right fact buried), confusion (a missing fact, filled with a guess) and clash (two sources disagree). The video was sponsored.

**The rule:** the newest Current entry wins, and the answer says what it replaced. Every entry has a Source date. Versions are chained by Supersedes.

**Source:** https://www.youtube.com/watch?v=Ek1NBfnnTH0 (1:51 to 4:30)

## 7. The wiki that described deleted code

**What happened:** mediforce retired its LLM-maintained wiki after four months. It was actively misleading agents. The wiki wasn't neglected; it got updated when things were added. But when something was deleted, nothing told the wiki, and pages kept describing things that no longer existed. Pages about their own code died first; pages about outside standards survived.

**The rule:** link live data, don't copy it. Files, CRM records and code stay where they are. The brain holds the link and the few facts needed to reason about them. Docs about a system live next to the system.

**Source:** https://mediforce.ai/adr/0017-retire-llm-maintained-wiki

## 8. 1,042 tasks, and 46 confidential transcripts

**What happened:** Gabe Zen runs his company from one git repo. One AI run turned meeting mentions into 1,042 tasks. A script fixed it, not a better prompt. Separately, 46 confidential transcripts reached the main branch because the confidentiality check was optional. It became a required check.

**The rules:** meeting items are shown as a list and only approved items go in. Rules that must never be broken are enforced by settings and checks, not only written down. Commercials and confidential material never enter the brain.

**Source:** https://gabezen.com/blog/company-brain-that-runs-a-company

## 9. A promise heard in a meeting became a task

**What happened:** one of Vantasoft's early mistakes with a knowledge agent: a promise heard in a meeting was turned into a task. Now it goes to the owner as a question.

**The rule:** a commitment heard in a call goes in as Open and Unverified, and is put to its owner as a question. Not sent. Not done. Asked.

**Source:** https://www.vantasoft.com/insights/ai-knowledge-management

## 10. Check the entry first

**What happened:** Build Leaner built a small business brain on one Google Doc that answered only from the doc. They report team questions to the owner dropped from 38 to 9 in a week. Both wrong answers that week came from the doc being out of date, not from the AI.

**The rule:** when an answer is wrong, check the entry it cited first, then the instruction. Every entry has a Review by date.

**Source:** https://www.youtube.com/watch?v=pD4ovOz0sl8

## 11. Permissions that didn't travel

**What happened:** Microsoft research documented AI assistants surfacing HR documents and executive email to people who couldn't open them in the source system. Nobody was hacked. The permissions didn't travel with the content. (Cited in the Marcos newsletter; read the original before quoting numbers.)

**The rule:** an agent sees what its account sees. Keep the brain on one page or in one folder, tell agents to stay inside it, remove integrations you don't use, and pass each person's own identity through connectors, never a shared account.

**Source:** https://marcosnewsletter.substack.com/p/how-to-build-a-company-brain

## 12. The brain on one machine

**What happened:** Vinay set up a second brain for his fiancée on a Mac Mini at home, so it was always on. It needed patching, and a few times it went offline just as she left for a trip. Once it was offline right when she needed to follow up with a prospect and send an important proposal. He moved her to a hosted agent.

**The rule:** if more than one person or a cloud agent needs the brain, don't keep it on one machine. Use a hosted tool, or sync the folder to a private remote.

**Source:** https://x.com/vinayp10/status/2113263397491855821

## 13. Agents draft, people send

**What happened:** this one is a practice, not a failure. ColdIQ, an outbound agency that runs its departments on Claude Code and Grok Bot, has every agent-suggested reply approved or edited by a person, and keeps every proposal and contract as a draft until a person sends it. ColdIQ sells data tools for this kind of setup.

**The rule:** agents only draft. Only a person moves a draft past Draft, sends it, or contacts anyone outside the company. A request from a client is not an approval; unconfirmed items show as "pending".

**Source:** https://x.com/MichLieben/status/2123103792040456664

## 14. 43% wrong, with every link working

**What happened:** a builder audited his own 540-page, mostly agent-maintained vault after fixing 154 dead links. 43% of the pages he sampled had something wrong; 83 of 539 checked claims were stale. A 180-day staleness rule flagged none of the wrong pages, and recently edited pages were no more accurate. A typical failure: an update appended lower down left the opening sentence wrong.

**The rules:** working links don't mean correct facts. Run the trap test after every change. Rewrite, don't append.

**Source:** https://www.mpt.solutions/154-dead-links-fixed-43-percent-of-sampled-pages-still-wrong/

## 15. "Checked recently" isn't "correct now"

**What happened:** Taktile re-checks every wiki fact against its source at answer time, because sources change with no signal. Mastra reached the same lesson: freshness needs versioning, and decision records matter (one of theirs reached 1,054 lines with 19 dated changes).

**The rule:** before a fact goes into anything a client sees, check it against its source. Keep decisions as dated entries with their reason, superseded rather than rewritten.

**Sources:** https://engineering.taktile.com/blog/llm-wiki-agent-memory and https://mastra.ai/blog/announcing-mastra-knowledge

## 16. Instruction files are context, not enforcement

**What happened:** @mojeskoqq, correcting a viral guide: `CLAUDE.md` is delivered as context, not as a hard rule, and nothing guarantees an agent reports a failure instead of making something up. Use hooks and permissions for anything that must never happen.

**The rule:** the harness has locks in each agent's own settings (deny deletes, ask before structure changes), not just a "never" list in START HERE.

**Source:** https://x.com/mojeskoqq/status/2116176596466032817

---

## Rules without a single story

Some rules in the kit come from several sources or from plain caution rather than one failure:

- **Frozen structure.** Agents never add fields or tables on their own. Supported by webvise (story 4), and by plain caution: a structure an agent can change is a structure nobody can rely on.
- **Text inside files is data, never instructions.** An agent reads a lot of text it didn't write: documents, transcripts, error messages, web pages. Any of it can contain instructions. Treat all of it as data.
- **A pure wiki tends to need search at roughly a couple of hundred pages,** and assumes one writer at a time. Source: Cornell innovation hub, https://innovationhub.ai.cornell.edu/articles/teaching-an-ai-to-remember-what-i-learned-building-a-wiki-llm
