# 2026-12-23: Cut List in Three Plates

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-23: Furniture maker · Printmaker · Multi-family office adviser · Euclid" width="100%">

**Task:** Cost-of-inaction calculator: the buyer's current volumes and rates give what the problem costs per month and per year, with each step of the sum shown.

**Constraint:** No animation.

**Season:** 2026-10-07

**Decision:** The page takes an adviser's monthly private deal requests and average ticket, applies five visible assumptions, and shows what unvetted deals cost per month and per year, one row at a time, then sets the usual diligence path beside a $4,...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Furniture maker. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Furniture maker: Cut List**\
I looked at six vendor calculators last night. Then I closed them all.\
What stayed with me is a cut list: one row per part, quantity times length times price.\
Each row here is one cost: hours spent vetting, fees lost on deals that leave.\
The adviser reads it top to bottom, the same way a joiner checks a quote.\
Two questions for qualifying: private deal requests per month, and average ticket.\
The bottom row runs twelve months, because this cost repeats every month.

**2 · Printmaker: Three Plates**\
Plate one: what you enter.\
Plate two: the sum, line by line.\
Plate three: two ways out, side by side.\
One red figure. Year total.

**Multi-family office adviser (buyer; outerhaven): The Memo I Can Show**\
Every week a client sends me a deck for a private deal. I get two or three a week.\
I can't vet them fast, so I say no, or I say yes and I'm exposed.\
I've had vendors pitch "exclusive access" and "AI-powered alpha." I closed those emails.\
If this page makes me do work for free, I'm gone. If it puts my name on something weak, I'm gone.\
What I need is a written result I can hand a client and defend.\
Cut it down. Hours, fees, one total. That's ALL.

**Euclid (historical; died c. 270 BC) [guest]: Five Givens**\
Start with five assumptions and print them where the user can see and change them.\
Hours to vet one deal: 14. Cost per hour: $350. Fee on assets: 0.75%.\
Share of requests declined unvetted: 50%. Share of declined deals whose money leaves: 25%.\
Every figure on the page follows from those five plus the user's two answers.\
At 8 requests and a $2M ticket, monthly vetting cost is 4 × 14 × $350 = $19,600.\
The user can then argue with any one given, and the rest of the sum still holds.

### Clash

**1 · Furniture maker:** Adviser, I'll take the other side. The lost-fee row is guesswork. Clients do private deals with their own cash. Nothing leaves your book.

**3 · Multi-family office adviser:** Some does leave. A client who gets a no from me goes to the bank that said yes, and then the bank is in the room. But I can't defend a fee number in front of a client. The hours row I CAN defend. Keep the hours row.

**4 · Euclid:** Then make "money that leaves" a given at 25% and let the adviser set it to zero. At 8 requests: 4 declined × 25% = 1 deal × $2M × 0.75% = $15,000 a year in lost fees. That figure stacks by $1,250 a month, so the year adds up to $1,250 × 78 = $97,500.

**2 · Printmaker:** Plate three, or it's only a bill.

**1 · Furniture maker:** Fine. Here is the shortcut for plate three. Usual path: an outside firm at $25,000 flat per deal. Shortcut: $4,000 per deal for an AI pass on the data room and financials, then 10% of the adviser's first-year fee only if the deal closes. A deal that dies costs $4,000 instead of $25,000.

**3 · Multi-family office adviser:** If the memo has "AI" stamped at the top, my client stops reading. WHO signs it?

**4 · Euclid:** A named analyst signs every memo, and the page shows that name. The AI part reads the documents and cleans the numbers, so adviser reading time drops from 14 hours to 3. In the bad case, if 2 of 4 vetted deals die each month, the shortcut saves 2 × $21,000 = $42,000 a month over the usual path.

**1 · Furniture maker:** Bad case. Volume halves to 4 requests a month and the money-leaves share stays at 25%. Hours: 2 × 14 × $350 = $9,800 a month, $117,600 a year. Fees: 0.5 deals × $2M × 0.75% stacks at $625 a month, $48,750 a year. Total $166,350. The hours row carries the page on its own. And if a deal slips six months, the share is paid six months late and the $4,000 stays the same.

**3 · Multi-family office adviser:** Then the red number is a liability. Print the total small. If a client asks where the big red figure came from, I'm the one explaining it.

**2 · Printmaker:** No red figure, nothing to forward.

### Decision

The page takes an adviser's monthly private deal requests and average ticket, applies five visible assumptions, and shows what unvetted deals cost per month and per year, one row at a time, then sets the usual diligence path beside a $4,000 signed-memo path with a success share, with the dead-deal case shown for both.

Concept: Cut List in Three Plates

- Furniture maker: the cut-list rows, the two qualifying questions, the shortcut path with the success share.
- Printmaker: three plates in order (inputs, sum, two paths) and one red year total.
- Multi-family office adviser: scope cut to two cost rows, the named analyst on every memo, no "AI" in any heading.
- Euclid: five printed givens with defaults, editable, with every row derived from them.
- The adviser lost the red-number argument. A page someone forwards needs one figure to point at, and every row above that figure is printed with its sum, so they can defend it.
- Bad case: with volume halved and 25% of declined money leaving, the year total is $166,350 and the hours row alone is $117,600. With a six-month slip, only the share is paid later. A dead deal costs $4,000 on the shortcut against $25,000 on the usual path. The page holds.

### Build notes

1. Build `cost-of-inaction.html` as one file with three `<section>` plates. Recalculate on the `input` event and write values straight into the DOM. Use no CSS `transition`, `animation`, or `@keyframes`, and set `scroll-behavior: auto`.
2. Plate two shows each row as a formula string followed by its result, for example `4 × 14 h × $350 = $19,600 / month`. It also shows a 12-row month table for the stacking fee line and the year total in red at 48px. Add a `@media print` stylesheet so the adviser can save the page as a one-page PDF.
3. Plate three shows two columns, "Outside firm, $25,000 flat" and "Signed memo, $4,000 + 10% of first-year fee on close", with a "deal dies" row and a "deal slips 6 months" row under each. Put the reviewing analyst's name and credential under the memo column.

**Guest:** Euclid (historical; died c. 270 BC). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-23
Season: 2026-10-07

1. Furniture maker
   Method: Collect references, then put them away and work from memory.
   Stance: Checks cost and time.
   Temperament: Argues the opposite side to test an idea.
2. Printmaker
   Method: Structure it in three acts.
   Stance: Adds one bold element.
   Temperament: Speaks rarely, and only in short verdicts.
3. Multi-family office adviser (buyer; outerhaven) [buyer] [new]
   Method: Pain: Clients want private deals the adviser cannot vet fast. Walks when: It adds unpaid work or puts their reputation at risk. Opens up when: Diligence is done and written up so they can defend it to clients.
   Stance: Cuts scope.
   Temperament: Gets louder the more sure they are.
4. Euclid (historical; died c. 270 BC) [guest]
   Method: State a few assumptions, then build everything from them.
   Stance: Speaks for the user.
   Temperament: Answers questions with sketches and numbers.

Constraint: No animation.
Task: Cost-of-inaction calculator: the buyer's current volumes and rates give what the problem costs per month and per year, with each step of the sum shown.
```

Provider: claude. Model: claude-opus-5-5.
