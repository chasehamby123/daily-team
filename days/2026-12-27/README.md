# 2026-12-27: The Drydown List

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-27: Perfumer · Beekeeper · Accounting firm partner · Sisyphus" width="100%">

**Task:** Document checklist: the buyer's stage gives a list of documents to prepare before a deal or rollout, grouped and ticked off in the browser.

**Constraint:** Every result appears in a full sentence as well as a number.

**Season:** 2026-10-07

**Decision:** The page is a four-group checklist of 12 rollout documents for reconciliation automation, stored only in the browser, that turns two counts into released senior hours, a pilot start date, and a printable sign-off sheet.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Perfumer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Perfumer: The Drydown List**\
I wrote the help text first. "Tick a box. Nothing is sent anywhere. Use counts, not client names."\
Three lines of reassurance means the bottle leaks. So I fix the bottle.\
The page asks for two numbers only: entities reconciled each month, and senior hours per entity. There is no name field anywhere.\
Four groups, from top note to base: client consent, source data, sign-off, staff.\
The result settles like a blotter strip after an hour: "Your seniors get back 180 hours a month."

**2 · Beekeeper: One Full Frame**\
Build every group rough before any group gets pretty. Twelve documents, four groups, all on one screen, plain boxes.\
Each document gets a time. A data processing agreement takes two weeks with the client's lawyer. A bank feed authority takes three days.\
The page gives a date: "At this pace your pilot starts on 7 March, 10 weeks from today."\
Then the cost. The setup fee sits next to the share path, with the same inputs.\
You light the smoker before you lift the lid. That is the order.

**Accounting firm partner (buyer; voxxy): The Released Hours Sheet**\
Sketch it. Left column, documents. Right column, hours.\
40 entities, 6 senior hours each, is 240 hours a month at review rates.\
Move 180 of those to advisory at $220 and that is $39,600 a month.\
My one bold element: the last box is my signature, and the page prints a one-page cover sheet for the audit file.\
If it asks for a client name, I close it. The last vendor wanted our bank logins in a shared spreadsheet.

**4 · Sisyphus: The Lighter Stone**\
The list gets done once. The reconciliation comes back every month, every month, every month.\
So each document must say which monthly step it takes off my back.\
A chart of accounts mapping means you stop re-coding the same forty suppliers at every close.\
An exception log template means you stop rebuilding it from memory each time.\
I stand with the first thing said in this room. Counts, no names.

### Clash

**2 · Beekeeper:** Perfumer, your four groups bury the data processing agreement in "client consent," and it is the slowest item by ten days. Put a duration on every single line or the date means nothing.

**1 · Perfumer:** Agreed, Beekeeper. Each group header carries its longest item and one date.

**3 · Accounting firm partner:** Beekeeper, your share path. I sketch it as 15% of advisory billed from the freed hours. My first question: who checks that 15%? A vendor reading my billing records is the audit risk that makes me close the tab.

**2 · Beekeeper:** Then it never touches your billing. It is 15% of the hours figure on this page, times your own rate, capped at $48,000. Against the $18,000 fee, the share earns more for us and costs you nothing if the rollout stalls. That is the trade, and I will say it loud.

**4 · Sisyphus:** Beekeeper, the heaviest stone is the mapping. Let the AI draft the chart of accounts mapping from twelve months of ledgers and pre-match the bank lines. That cuts senior review from 6 hours to 1.5 per entity, and a named senior signs each mapping.

**2 · Beekeeper:** Bad case. Volume halves to 20 entities. AI match rate falls from 85% to 60%, so review rises to 3 hours. The rollout slips six months. That leaves 60 hours saved a month, worth $13,200. On the fee path, $18,000 sits dead for six months and pays back 1.4 months after go-live. On the share path, it is $1,980 a month, zero during the slip, and it reaches the cap in about 24 months. Both paths hold. They are smaller, and they still hold.

**3 · Accounting firm partner:** 60 hours is a third of one senior. I would forward that to my managing partner with the number in the subject line.

**4 · Sisyphus:** Perfumer, do not cut the monthly line under each document. Without it the list is a chore done once and forgotten.

**1 · Perfumer:** Kept, Sisyphus. Eight words at most per line.

**3 · Accounting firm partner:** Beekeeper, the share path still bothers me. I won't forward a page that prints a vendor's percentage next to my advisory fees, cap or no cap.

### Decision

The page is a four-group checklist of 12 rollout documents for reconciliation automation, stored only in the browser, that turns two counts into released senior hours, a pilot start date, and a printable sign-off sheet.

Concept: The Drydown List

- Perfumer: two inputs, no name fields, four groups, and one date per group header in place of reassurance text.
- Beekeeper: a duration on every document, the pilot date in a full sentence, and the fee and share paths shown side by side with the bad case for each.
- Accounting firm partner: the hours column, the $220 advisory rate as an editable default, and a partner signature line that prints a one-page audit-file cover sheet.
- Sisyphus: one line under each document naming the monthly step it removes, and the AI mapping step with a named senior reviewer.
- Lost: Beekeeper lost the per-line dates, because one date per group reads in 3 seconds and twelve dates do not. The share path stays on the page at Beekeeper's insistence. The partner's objection to it is not settled.
- Bad case: The team tested volume halving to 20 entities, the match rate falling to 60%, and a six-month slip. Under all three the page reports 60 hours and $13,200 a month, so both paths hold at the smaller figure.

### Build notes

1. Store ticks and the two counts in `localStorage` under one key. Ship no `fetch` or form submit. Put one line in the footer: "This page makes 0 network requests."
2. Render each result as a sentence with its number, for example: "Your seniors get back 180 hours a month, worth $39,600." Recompute the bad-case sentence next to it on every input change.
3. Add a `@media print` stylesheet that prints the cover sheet. It shows the ticked documents, their dates, the hours figure, the AI mapping reviewer's name field, and the partner signature line, all on one A4 page.

**Guest:** Sisyphus (myth; Greek myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-27
Season: 2026-10-07

1. Perfumer
   Method: Write the help text, then change the design until the help text is not needed.
   Stance: Cuts scope.
   Temperament: Agrees fast, then quietly does it their own way.
2. Beekeeper
   Method: Finish one complete rough pass before polishing any single part.
   Stance: Checks cost and time.
   Temperament: Gets louder the more sure they are.
3. Accounting firm partner (buyer; voxxy) [buyer] [new]
   Method: Pain: Senior staff stuck on manual reconciliations. Walks when: It creates audit risk or handles client data carelessly. Opens up when: It frees senior hours for advisory work clients pay more for.
   Stance: Adds one bold element.
   Temperament: Answers questions with sketches and numbers.
4. Sisyphus (myth; Greek myth) [guest]
   Method: Make the task that will repeat lighter.
   Stance: Speaks for the user.
   Temperament: Defends the first idea in the room.

Constraint: Every result appears in a full sentence as well as a number.
Task: Document checklist: the buyer's stage gives a list of documents to prepare before a deal or rollout, grouped and ticked off in the browser.
```

Provider: claude. Model: claude-opus-5-5.
