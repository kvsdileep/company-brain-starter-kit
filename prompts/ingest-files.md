# Ingest files

Turns delivered work into entries: a client row or folder, one entry per version, chained by Supersedes.

**Before you paste:**
- Only delivered work. Not live deals, not proposals that went quiet.
- Open each file yourself first. If it has prices, fees, passwords or the client's own internal data, either skip it or tell the agent which parts to ignore.
- Name the files. Don't point the agent at a whole folder that also holds internal notes or client data. The agent reads what you point it at.

---

## The prompt (preview first)

> "Read START HERE first. Then read only these files, and nothing else in their folders:
> - <path to file 1>
> - <path to file 2>
> - <path to file 3>
> 1. If <client> isn't in the brain, propose a client entry: <your client fields>, and a 2-line summary.
> 2. Propose one entry per version: version, date sent (from the document, or the file date if none), <your domain fields>, source, source link (the local path), owner <owner>.
> 3. The latest version is Current (or <Won> if I tell you it was delivered). Older versions are Superseded. Link each version to the one it replaced in Supersedes, and fill 'What changed' from the differences between versions.
> 4. Note any decision, fact or lesson the files state, with its reason, as candidate Knowledge entries.
> Never copy prices, fees, discounts or payment terms. Refer to people at the client by role. Cite the file for every field. Mark everything Unverified.
> Show me the full list as a table before you write anything. Then list anything you weren't sure about."

## After you see the list

- Read two rows closely. Fix anything wrong or vague. "What changed" is where vague answers hide.
- Then: "Looks right, write it. Then add a Session Log row."

## Check

- The client page (Notion: its 360 view) shows every version.
- The latest version's Supersedes points to the one before.
- Search the brain for money words and symbols: `price`, `fee`, `rate`, `discount`, your currency symbol and code. No hits.
- A Session Log row exists.

## The unattended version

Only when **you, the person,** choose it for a client you trust and files you've already checked. An agent working through the kit always uses the preview version above. Ask for the "unsure" list in the log instead:

> "...Write directly, no preview. When done, add one Session Log row listing anything you weren't sure about."

Read that list the same day.
