# Brain lint (weekly)

A weekly check that finds what's stale, unverified, unsourced, clashing or leaked. The agent reports and proposes fixes. It changes nothing until you approve each fix.

Every brain rots. One builder audited his 540-page agent-maintained wiki: every link worked, and 43% of the pages he sampled still had something wrong (see `failures.md`). Working links don't mean correct facts. Lint catches what it can; the trap test catches the rest.

Plan about ten minutes a week to read the report and approve fixes. Pick a fixed day.

---

## The prompt

If you have the Brain lint playbook:

> "Run the Brain lint playbook."

If you don't:

> "Read START HERE first. Then check the whole brain and report. In Notion, read through saved views, not SQL. Change nothing.
> 1. **Stale:** entries past their Review by date that are not Superseded.
> 2. **Unverified:** Unverified entries older than 30 days.
> 3. **Unsourced:** entries with no Source, no Source link or no Source date.
> 4. **Clashes:** two Current entries that say different things about the same thing.
> 5. **Broken chains:** Superseded entries with nothing pointing to them; Current versions whose Supersedes points to a Current entry.
> 6. **Overdue:** Open commitments past their due date.
> 7. **Stuck work:** drafts in Draft for more than 14 days; Session Log rows left Open for more than 7 days.
> 8. **Structure drift:** any field option, tag, folder or note type that isn't in the design.
> 9. **Leaks:** any text that looks like a price, fee, rate, discount, payment term, password, key, token, bank or tax number; any name of a person at a client.
> 10. **New confirmations:** entries set to Confirmed in the last 7 days, so the owner can check each one was confirmed by a person.
> Give counts per check, then the three findings most likely to cause a wrong answer today. Propose one fix per finding. Then stop and wait."

## After the report

- Approve fixes one at a time: "Fix 2 and 5. Leave the rest."
- A leak is always fixed the same day. Remove the text yourself if the agent can't.
- Stale entries: check each against its source. Either update it (a new entry that supersedes the old one, with a new Source date) or confirm it's still true and move its Review by date.
- Then: "Add a Session Log row for this check."

## Things lint can't catch

- **A fact that's wrong but fresh and sourced.** Run the trap test.
- **"Checked recently" isn't "correct now."** Sources change without telling you. Before a fact goes into anything a client sees, check it against its source (see `failures.md`, Taktile and Mastra).
- **An update appended at the bottom of a page** that leaves the first sentence wrong. Rewrite, don't append.

## Make it a routine

Once the prompt works, save it as a playbook (a skill). Then either run it by hand on your fixed day, or schedule it with your agent's scheduling feature, so the report is waiting for you. A scheduled run should only report. Approving fixes stays with a person.
