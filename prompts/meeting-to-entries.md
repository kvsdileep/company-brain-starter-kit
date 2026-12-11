# Meeting to entries

Turns one call into reviewed entries: decisions with reasons, facts, commitments on both sides, lessons. The agent shows a list and waits. Nothing is written until you approve it.

Why the wait: one team's agent turned every mention in a meeting into a task and created 1,042 of them. Another turned a promise heard in a meeting into a task. See `failures.md`.

**Sources that work:** a meeting-notes tool over MCP (for example Granola, Fireflies or Zoom), or a transcript or summary you paste in. If you paste, remove anything about money first.

**Chat threads work too.** Decisions made in a WhatsApp, Slack or Teams thread can go through the same prompt. Export or copy only the thread that matters, remove phone numbers, and replace names with roles before you paste it. Use the thread's date and a link (or "exported chat, <date>") as the source.

---

## The prompt

> "Read START HERE first. Then use the 'Meeting to entries' playbook on <the meeting: its name and date in my notes tool, or 'the transcript below'>. The client is <client>. Name the meeting entry '<Client>: <topic>'.
> Show me a numbered table first, with these columns: Item, Type (Decision, Fact, Commitment, Lesson), Side (ours or theirs), Owner (people at the client by role), Deadline, Confidence (always Unverified), Notes. For each decision, put the reason in Notes.
> Skip small talk and anything about prices, fees, discounts or payment terms.
> Then stop and wait for me."

If you don't have the playbook yet, add the playbook's steps to the prompt (see `setups/notion/build-prompts.md`, Step 7a).

## After you see the table

- Ask yourself, for each commitment: is this a real promise with an owner, or just something said? Drop the rest.
- Change Confidence only for items you personally confirm.
- Then: "Approve 1, 2, 4 and 6. Write them. Commitments go in as Open with their deadline. Then add a Session Log row with the next step."

## Check

- One meeting entry, linked to the client and the recording.
- One Knowledge entry per approved item, each with Source = the meeting and Source link = the call link.
- Commitments show in the Open commitments view (or list).
- People at the client appear by role.
- A Session Log row with a next step.

## Commitments heard in a call

A commitment heard in a call is not a task. It goes in as Open and Unverified, and the next step is to put it to the owner as a question: "On the 4 Nov call you said you'd share the data sample. Is that still the plan?" Not sent by the agent. Asked by a person.
