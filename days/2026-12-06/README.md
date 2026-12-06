# 2026-12-06: Ledger of Hands

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-06: Upholsterer · Calligrapher · Accounting firm partner · Time" width="100%">

**Task:** Self-audit checklist: a grouped checklist with notes per item gives a printable summary of gaps, saved in the browser.

**Constraint:** Usable with the keyboard alone.

**Season:** 2026-10-07

**Decision:** The page is a keyboard-only reconciliation self-audit, stored in the browser, that records who does each item, prints a one-page sheet of gaps and the senior hours they cost per month, and sets the fee path beside a capped share path, bo...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Upholsterer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Upholsterer: Bare Frame**\
Strip it to the frame. No server, no login, no fee to look.\
Five groups: bank, intercompany, payroll, AR/AP, review and sign-off. Eight items each at most.\
Each item gets three states, done, partial, not done, and one note line. Tab moves you. Arrow keys pick the state.\
Everything sits in localStorage. Nothing leaves the machine. The first screen says so in one line.\
The summary prints on one A4 sheet: gaps first, then hours. If it runs to a second sheet, it is overstuffed.\
Two questions only. How many client entities you reconcile a month. How many months a senior has carried it.

**2 · Calligrapher: The One Question**\
The brief becomes one question: whose hand is doing work a lighter hand could do.\
In the shop, the master spent mornings ruling guide lines. The apprentice could rule them. The master's hours belonged to the letters nobody else could make.\
So each item asks who does it now: partner, manager, senior, junior, software.\
The printout reads like a ledger of hands. A mark goes wherever a senior hand does junior work.\
Bottom line: the hours that could move to advisory, priced at the advisory rate.

**Accounting firm partner (buyer; voxxy): Hours Back**\
Three vendors this year told me to "automate the close." Two wanted our client files on their servers. Closed the tab on both.\
So, the brief. Is this checklist for me, or is it a funnel for you? It has to be mine first.\
It has to match how we document for peer review: who prepared, who reviewed, date, where the evidence sits.\
Show me my managers spend 40 hours a month matching bank lines, while advisory bills at 220 an hour. That one I'd forward.\
Score so far: one to the Upholsterer for local storage. Nobody has a point for audit trail yet.

**4 · Time: Ten Closes Out**\
Picture this firm ten closes from now. Ten years of closes. Matching is done before anyone opens the file.\
What is left is judgement: which exceptions matter, and whose name goes on them.\
So the checklist should age. Each item carries a tag: manual today, machine soon, human always.\
The printout gets two columns: this year's gaps, and the gaps that stay once matching is gone.\
The part nobody expects: the audit-trail items get heavier over time, not lighter.

### Clash

**1 · Upholsterer:** Calligrapher, you've said the least. Your hands column, Time's aging column, the Partner's preparer and reviewer fields. One row holds two of those, not three. Which one goes?

**2 · Calligrapher:** A binder I worked beside kept two columns: who stitched, who checked. He added a third, "who should have." Nobody ever filled it in. Time's column is that third one.

**4 · Time:** Then I'd defend it — no. I'm folding. Make "human always" a flag on the hands column, not its own column. The future shows up only in the summary.

**3 · Accounting firm partner:** Point to the Calligrapher. Now the AI part. If the page says software matches our bank lines, who signs? My name is on that file.

**1 · Upholsterer:** Partner, a named reviewer sits on every item. The page proposes AI matching for bank, intercompany, and AR/AP. Your manager reviews the exceptions and signs. The page counts it: 40 hours a month down to 8 hours of review.

**3 · Accounting firm partner:** And the shortcut. You'd rather take a share of saved hours than a setup fee. Show me the bad case or I'm gone.

**4 · Time:** Partner, here it is. Fee path: 12,000 up front. Share path: 25% of saved hours at a 95 cost rate. Base case saves 32 hours, so 760 a month. Volume halves: 16 hours saved, 380 a month, and the fee still costs the full 12,000. Match rate falls from 80% to 40%: review grows to 24 hours, 16 saved, same 380.

**3 · Accounting firm partner:** So in the good case I pay you forever. Month sixteen, the share passes the fee. Point to the fee. Cap it or I won't sign.

**2 · Calligrapher:** Cap it at the fee. Apprentices were paid by the piece until the pieces added up to the term. Then the indenture ended.

**4 · Time:** I've changed my mind once today. Again: no cap. In ten years matching costs nothing, and a share of saved hours shrinks toward zero by itself. A cap protects the wrong side.

### Decision

The page is a keyboard-only reconciliation self-audit, stored in the browser, that records who does each item, prints a one-page sheet of gaps and the senior hours they cost per month, and sets the fee path beside a capped share path, both run on the same inputs.

Concept: Ledger of Hands

- Upholsterer: five groups, three states per item, one note line, no server, localStorage only, one A4 printout, two qualifying questions.
- Calligrapher: the hands field on every item (partner, manager, senior, junior, software), and the summary line that prices moved hours at the advisory rate.
- Accounting firm partner: preparer, reviewer, date, and evidence-location fields per item, a named sign-off on every AI-matched item, and the cap.
- Time: the "human always" flag, and a summary column listing the gaps that remain once matching is done by software.
- Lost: Time lost the no-cap argument. The partner walks at an uncapped share, and Time's own forecast means the cap rarely binds. The Calligrapher lost the separate future column to a one-row limit.
- Bad case: volume halved and match rate at 40% both leave 16 hours saved a month, a 380 share, and 3,520 of advisory capacity at 220 an hour. The page holds. Below 10 entities a month, the page drops the share offer and presents the checklist alone.

### Build notes

1. Mark up each group as a `fieldset` with a `legend`. Make each item a native radio group plus a `select` for hands and a `textarea` for notes, so Tab, arrow keys, and Space cover every control. Add a visible focus ring and a skip link to the summary.
2. Save to the localStorage key `recon-audit-v1` on every change. Put this line above the first group: "Stored only in this browser. Nothing is sent." Add a "Clear all data" button that asks for confirmation.
3. Write a `@media print` sheet that hides inputs and prints gaps, owners, monthly senior hours times months carried, and the fee path against the 12,000-capped share path at base, half-volume, and 40%-match cases. Keep it to one A4 page.

**Guest:** Time (archetype; personified force). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-06
Season: 2026-10-07

1. Upholsterer
   Method: Set a budget of zero and see what still works.
   Stance: Guards execution quality.
   Temperament: Insists on hearing from the quietest person.
2. Calligrapher
   Method: Translate the brief into a question, then answer only the question.
   Stance: Plans how it reaches people.
   Temperament: Tells a story from the workshop instead of arguing.
3. Accounting firm partner (buyer; voxxy) [buyer] [new]
   Method: Pain: Senior staff stuck on manual reconciliations. Walks when: It creates audit risk or handles client data carelessly. Opens up when: It frees senior hours for advisory work clients pay more for.
   Stance: Questions the brief.
   Temperament: Keeps score of every point won and lost.
4. Time (archetype; personified force) [guest]
   Method: Show what this looks like in ten years.
   Stance: Pushes for a less expected result.
   Temperament: Changes their mind out loud, mid-argument.

Constraint: Usable with the keyboard alone.
Task: Self-audit checklist: a grouped checklist with notes per item gives a printable summary of gaps, saved in the browser.
```

Provider: claude. Model: claude-opus-5-5.
