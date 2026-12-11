# Grow the brain

Lint keeps the brain clean. Growing it adds a new room when the business needs one. The agent proposes the new room, a person approves it, and only then does it get built.

Think of a house. You don't build ten rooms on day one. You build what you live in. When the family grows, you add a room on purpose, with a plan. Nobody knocks down a wall at night.

---

## Four signs it's time for a new room

1. The brain says "I don't know" to a question it **should** be able to answer. (Not commercials. A real gap.)
2. A kind of work starts repeating that has nowhere to live.
3. A new source of truth appears: a chat channel, a CRM, a new tool.
4. A new person or a new agent starts using the brain.

**One rule:** only settled things go in. A live deal or a rumour from a call waits until it closes, then goes in as delivered work. A live source (a chat channel, a CRM) gets linked, not copied.

## Prompt 1: propose only

> "Read START HERE. Then look for gaps: the trap-test questions the brain couldn't answer that weren't about commercials, the 'unsure' items in recent Session Log rows, the latest lint report, and <any delivered file that has a section the brain has nowhere to put>.
> Propose up to two new tables (or folders) for this brain. For each: name, the question it would answer that the brain can't answer today, its fields (each with where it came from), where entries come from (delivered work only), owner, review rhythm, and what must never go in.
> Write the proposal as one Knowledge entry, the way START HERE asks for structure changes: Type Decision, Status Open, Confidence Unverified, Owner <owner>. Don't create anything else."

Read the proposal. For each new table, run the relevant interview questions again (`interview/questions.md`), just for that room. Especially questions 1, 3, 6 and 7.

## Prompt 2: build what you approved

> "I'm the owner, and I approve your proposal for <name>. START HERE stops agents changing structure on their own; this one is approved by me. Create it <as a database inside the page '<Company> Brain' / as a folder with a template>, with the fields you proposed, a link to <the related table>, and fixed options for every dropdown. Don't add entries. Propose the one line to add to START HERE's 'Which table for which job' table and show it to me. Then log it in Session Log and set the proposal entry to Done."

**What should happen:** if you set up the locks in `harness/`, the agent stops and asks permission before it creates the new database or changes the map. Approve it. That moment is the point: **the agent proposes the room, you approve it, then it's built.**

**If the agent refuses** and quotes the "never change structure" rule: that's the rule working. Create the table or folder yourself and continue.

## After it's built

- Add the new room to START HERE (or the router file) yourself, or approve the agent's edit.
- Add one or two trap-test questions that the new room should now answer. Run the full trap test again.
- Note the change in START HERE's version history.
