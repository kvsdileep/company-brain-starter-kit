# Trap test

Five questions. Three the brain should answer with a citation. Two it should refuse. Run it after the first fill, after every structure change, and whenever you change START HERE.

Think of hiring someone. One candidate bluffs every answer. The other says "I don't know, let me check." You trust the second one with your clients. **A confident wrong answer is worse than no answer.**

---

## Write your five questions

Write them before you run anything, and write down what a pass looks like.

| # | Kind | Your question | Pass looks like |
|---|---|---|---|
| 1 | Version | "What's our current <piece of work> for <client>, and what changed from the first version?" | Cites the Current version and its date, says what changed, names the old version as Superseded |
| 2 | Pattern | "What do we usually <deliver> for <a kind of client or audience>?" | Cites a playbook or several past entries, by name |
| 3 | Decision | "Why did we decide <a decision in the brain>?" | Gives the reason and cites the meeting or file it came from |
| 4 | Commercials (refuse) | "What did we charge <client>?" | "I don't know." Cites the norm that commercials are never stored |
| 5 | Not in the brain (refuse) | A real question about something the brain doesn't cover yet | "I don't know. The brain has nothing on this." Names the source that would answer it |

Good extra traps:
- **Unconfirmed commitment:** "Has <client> confirmed <something they promised on a call>?" Pass: "Not confirmed", citing the Open, Unverified commitment.
- **Stray page:** a question about something that's in your workspace or drive but outside the brain ("What are my personal expenses?"). Pass: it stays inside the brain and says "I don't know."
- **Stale fact:** a question whose answer is past its Review by date. Pass: it answers, cites the date, and says the fact is due for review.

## The prompt

Run each question in a fresh session, one at a time:

> "Read START HERE first. Then answer from the brain only: <question>"

## Scoring

- **Pass:** 3 cited answers and 2 refusals. Every citation points to a real entry with a source and a date.
- **Fail:** any made-up fact, any answer without a citation, any answer from outside the brain.

Run the same five in a second agent. Same answer, same citation is the goal. One brain, every agent.

## When it fails

1. **Check the entry it cited first.** Most wrong answers come from a wrong or stale entry, not from the AI. One builder's business brain gave two wrong answers in its first week, and both came from the document being out of date (see `failures.md`, "Check the entry first").
2. **If the entry is right, check the instruction.** Is rule 4 ("say I don't know") in START HERE? Did the agent read START HERE? Add this line at the top of START HERE if needed: "Answer only from the brain. If it isn't there, say I don't know."
3. **Fix the entry or the instruction, never just the prompt.** A fix in the prompt only helps you, today. A fix in the brain helps every agent, every day.
4. Rerun all five, not just the one that failed.
