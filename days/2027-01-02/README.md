# 2027-01-02: The Rework Ledger

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2027-01-02: Playwright · Documentary director · Revenue cycle manager · Cassandra" width="100%">

**Task:** Scenario comparer: three versions of a plan with the buyer's own numbers give a side-by-side table of outcomes.

**Constraint:** Uses a single accent color.

**Season:** 2026-10-07

**Decision:** The page takes a revenue cycle manager's own monthly denial counts by reason, rework minutes, claim value, payer overturn rates and repeat rate, then shows three plans side by side over twelve months: appeal by hand, a flat-fee vendor, a...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Playwright. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Playwright: Three Rooms**\
Storyboard first. Frame one: she pastes last month's denial counts by reason.\
Frame two: three columns appear, one per plan. Frame three: she changes one number and watches which cells move.\
One state per frame. No frame gets two.\
I cut it to three denial reasons and three plans. Anything more is a second page.\
Before anyone argues, show me the table with real rows in it.

**2 · Documentary director: One Month, Filmed**\
I read three denial logs from mid-size groups before saying this.\
Denials ran 8 to 12 percent of claims. Rework ran 25 to 45 minutes each.\
The scope is one month of her own log. That fits one day of build and ten minutes of her reading.\
Cost columns: staff hours, vendor fee, days until cash lands.\
Every figure on the page traces back to a cell she typed.

**Revenue cycle manager (buyer; voxxy): The Rework Ledger**\
My sheet: CO-197 no auth, 410 a month. CO-16 missing info, 380. CO-50 medical necessity, 240.\
About 35 minutes each to rework. Start from that or I close the tab.\
Bold part: one row that turns hours into people. 600 hours is almost four staff doing nothing but fixing.\
And a payer column. My biggest commercial plan overturns CO-50 maybe one time in five. The Medicare Advantage plans sit on appeals for 45 days.\
No national averages.

**Cassandra (myth; Greek myth): The Same Denial Twice**\
I see next month's log. It holds the same 410 no-auth denials.\
Appeals bring the cash back. They do not stop the denial from coming back.\
A plan that only appeals is a plan to do this every month.\
The biller working the queue knows this. Nobody asks her.\
Put the repeat rate on the table. Put it in the first row.

### Clash

**1 · Playwright:** Cassandra, show me the repeat rate as a cell. If it is a column, I cut it. If it is one input, maybe.

**4 · Cassandra:** Playwright, one input. How many of this month's denials also came back last month. She already tracks it by reason.

**3 · Revenue cycle manager:** Playwright, she's right on no-auth. Of the 410, I'd bet 300 are repeats. CO-50 isn't. Those are clinical fights. So, three plans. One: my staff appeal by hand. Two: outsource at $9 per claim worked. Three: AI drafts the appeal, my lead biller signs it, and the vendor takes 8% of what gets overturned.

**2 · Documentary director:** Revenue cycle manager, I ran your numbers. 1,030 denials at 35 minutes is 601 hours. A 45% overturn rate at $420 a claim is $194,880. The flat fee is $9,270 in any month. The 8% share is $15,590. Bad case: overturns halve to 22.5% and the payer holds cash 45 days. Then you recover $97,440, the share drops to $7,795, and the flat fee stays at $9,270. Hours spent on appeals that lose: 466 by hand, 53 with AI drafts at 4 minutes of review each.

**3 · Revenue cycle manager:** Director, so in the bad month I pay less, and my people lose 53 hours instead of 466. That's the two minutes I'd give. I'd forward that row to my CFO.

**1 · Playwright:** Cassandra, your front-desk fix would be a fourth plan. The fourth plan is cut. The repeat rate applies from month two onward in all three columns.

**4 · Cassandra:** Then the table lies in a nicer font. In month twelve, the 300 no-auth repeats are still there in every column. Label the row "still denied." Put it in the result line. Put it where the biller reads it, where she cannot miss it.

**2 · Documentary director:** Cassandra, the label costs nothing and fits the day, so it goes in. The AI reads the remit codes and the payer letter, then drafts the appeal. The lead biller's name goes on every appeal as the signer. That also fits in one day.

**3 · Revenue cycle manager:** Cassandra, front-end auth checks come out of patient access's budget. I can't buy that from this page, and my CFO won't read a plan that isn't mine to run.

**4 · Cassandra:** Then the page sells you a better mop. I will say it louder in month twelve, when the floor is still wet.

### Decision

The page takes a revenue cycle manager's own monthly denial counts by reason, rework minutes, claim value, payer overturn rates and repeat rate, then shows three plans side by side over twelve months: appeal by hand, a flat-fee vendor, and AI-drafted appeals signed by a named biller with the vendor paid 8% of overturned cash, each plan with a bad-case column.

Concept: The Rework Ledger

- Playwright: three frames, one state each, three reasons and three plans, and a result line in twelve-month totals.
- Documentary director: one month of her log as the only input, with every output cell traced to an input cell and cash delay shown in days.
- Revenue cycle manager: her CO-197, CO-16 and CO-50 rows prefilled, the hours-to-staff row, payer overturn rates per reason, and the 8% share plan.
- Cassandra: the repeat-rate input applied from month two, and a "still denied" row in every column.
- Cassandra lost the fourth plan, front-end auth checks. That work sits in another department's budget, and the task allows three versions. Her repeat count stays visible as a row.
- Bad case: overturn rate halved from 45% to 22.5%, with a 45-day payer hold. The share plan costs $7,795 against the flat fee's $9,270. AI drafts cut hours spent on lost appeals from 466 to 53. The page holds, and the share plan stays on it.

### Build notes

1. Build `rework-ledger.html` with one input table of three editable rows (reason code, monthly count, rework minutes, overturn rate, repeat rate), plus claim value and a 160-hour staff month. It asks two qualifying questions: total monthly denials and "months at this denial level." The result line multiplies the monthly figures by that answer, up to 12.
2. Render the output as a 3-column by 7-row table: rework hours, staff equivalent, cash recovered, plan cost, hours lost on failed appeals, days to cash, still denied. Each column has a normal case and a bad-case sub-column. A toggle sets the overturn rate to half and adds a 45-day hold.
3. Use one accent color, #0F6B5C. It appears only on the plan 3 header, the bad-case toggle and the twelve-month result line. Everything else is grayscale. A fixed footer names the lead biller field as the required signer on every AI-drafted appeal.

**Guest:** Cassandra (myth; Greek myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2027-01-02
Season: 2026-10-07

1. Playwright
   Method: Storyboard every change of state.
   Stance: Cuts scope.
   Temperament: Asks for a demonstration before any opinion.
2. Documentary director
   Method: Scope the work to what fits in one day.
   Stance: Checks cost and time.
   Temperament: Hoards evidence before saying anything.
3. Revenue cycle manager (buyer; voxxy) [buyer] [new]
   Method: Pain: Staff time drains into prior authorisations and denials. Walks when: It ignores how payers behave in practice. Opens up when: It starts from the denial reasons and rework hours they already track.
   Stance: Adds one bold element.
   Temperament: Answers questions with sketches and numbers.
4. Cassandra (myth; Greek myth) [guest]
   Method: Name the failure nobody wants to hear.
   Stance: Speaks for the user.
   Temperament: Gets louder the more sure they are.

Constraint: Uses a single accent color.
Task: Scenario comparer: three versions of a plan with the buyer's own numbers give a side-by-side table of outcomes.
```

Provider: claude. Model: claude-opus-5-5.
