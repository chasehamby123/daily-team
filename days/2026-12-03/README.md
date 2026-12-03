# 2026-12-03: Two Plates

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-03: Chef · Locksmith · Real estate developer · The Null" width="100%">

**Task:** Seat comparer: the same work done for a fee or for a share gives cash now against value later, with the bad case for each and the point where the share wins.

**Constraint:** Meaning never depends on color alone.

**Season:** 2026-10-07

**Decision:** The page takes a developer's equity gap and closing date and puts the fee seat and the share seat side by side in dollars: cash paid now against profit given later, the dead-deal and slip cases for each, and the profit figure where the s...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Chef. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Chef: Two Plates**\
One table. Two columns. Fee on the left, share on the right.\
Same inputs feed both, so you taste the same ingredients twice.\
I write the steps for a stranger: enter the gap, enter the date, read across.\
If I can't follow my own card in ninety seconds, I cut a row.\
Labels on every column. Solid border for fee, dashed border for share. No color doing the talking.\
Bottom line: the profit figure where the share stops being cheaper.

**2 · Locksmith: Bad Case First**\
Picture the developer at 11 p.m. The lender wants proof of equity by Friday.\
They don't want the base case. They've been sold the base case before.\
So the first thing they touch is a toggle: "Deal slips 6 months."\
Flip it and both columns rewrite.\
The one bold piece: a dead-deal row. What you paid if nothing closes.\
That row is where the fee seat shows its teeth.

**3 · Real estate developer: Stack and Clock**\
I need $12M of equity on a $40M build and the window closes in March.\
Show me the stack. Senior debt, my equity, the gap. Dollar figures.\
Then show me the date. Fee due at close, retainer due now.\
Don't call it "partnership." The last guy said partnership and meant 30% of my promote.\
Put the share as a percent of profit, written out, with what it costs me in dollars.\
If I can't forward this to my CFO without explaining it, I'm out.

**4 · The Null: Show Me the Zero**\
Every number starts at zero.\
It moves only when its source is named.\
Exit value is a guess. Mark it so.

### Clash

**2 · Locksmith:** Chef, the frustrated user reads your base row first, sees $8M profit, and stops trusting the page. Open on the slip.

**1 · Chef:** No. A stranger reading my card needs to see the dish done right before the burnt one. Base row on top, bad case right under it, same table.

**3 · Real estate developer:** I'll give you the row order, Chef. I won't give you a profit number floating alone. Senior debt $28M, my equity $0 so far, gap $12M. Then the fee.

**4 · The Null:** Developer. Exit value $48M is a guess. Label it.

**3 · Real estate developer:** Label it, fine. Hide it and I can't see where the share wins, and that's the only reason I'd open this.

**1 · Chef:** Two questions then: equity gap and the date the window closes. Everything else is a default the user can edit. That's also how we know who's worth a call.

**2 · Locksmith:** Agreed. One addition: an upload box. AI reads the pro forma and fills the stack in about 4 minutes. An analyst takes 6 hours at $150, so $900. On a dead deal that's $900 nobody spent. A named lawyer still signs the term sheet.

**4 · The Null:** $150 an hour. Source it, or it's zero.

**3 · Real estate developer:** Bad case. Slip 6 months, rate goes from 7% to 9% on the $28M debt, exit drops 10%. Exit goes to $43.2M, extra carry $1.26M, profit falls from $8M to $1.94M. Share at 5% costs me $97k. Fee at 2% is still $240k, and if the deal dies I've lost the $60k retainer. Share holds.

**1 · Chef:** Then the slip toggle sits under the table, Locksmith. It doesn't go on top.

### Decision

The page takes a developer's equity gap and closing date and puts the fee seat and the share seat side by side in dollars: cash paid now against profit given later, the dead-deal and slip cases for each, and the profit figure where the share stops costing less.

Concept: Two Plates

- Chef: one two-column table, two required inputs, solid and dashed borders plus text labels for fee and share.
- Locksmith: slip toggle, dead-deal row, pro forma upload with AI fill and a line showing hours and dollars saved.
- Real estate developer: capital stack in dollars above the table, retainer and fee dates on a timeline, share written as "5% of profit = $X."
- The Null: every default carries a source tag, and exit value carries a "guess" label until the user edits it.
- Locksmith lost on placement. The base row stays on top because the user needs a reference before the comparison means anything. The toggle sits directly under the table. Locksmith has not conceded this.
- Bad case: tested a 6-month slip, a rate move from 7% to 9%, and a 10% lower exit. Profit falls to $1.94M, share costs $97k against a $240k fee, and a dead deal costs $60k under the fee and $0 under the share. The share wins below $4.8M profit. Above it the share costs more, $400k against $240k at base, and the page states that cost next to the $240k of cash it keeps in hand before the window closes. The page holds.

### Build notes

1. Build `seat-comparer.html` with two required fields (equity gap, window close date) and editable defaults: $40M cost, $28M senior debt, $48M exit marked "guess", 2% fee with $60k retainer, 5% share. Mark each column with a text header and a border style: solid for fee, dashed for share.
2. Add the breakeven line as text under the table, "Share costs less below $4.8M profit," recalculated live. Add a dead-deal row and a slip toggle that adds 6 months of carry at the entered rate.
3. Add the pro forma upload with an AI parse that fills the stack. Show "Saved: 6 hrs, $900 (rate: entered by user)" and a fixed note that a named attorney reviews any term sheet. End with a "Talk through your stack" link, gated on gap above $5M or window under 120 days.

**Guest:** The Null (archetype; archetype). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-03
Season: 2026-10-07

1. Chef
   Method: Write the instructions for a stranger, then follow them exactly yourself.
   Stance: Cuts scope.
   Temperament: Defends the first idea in the room.
2. Locksmith
   Method: Design for the most frustrated possible user first.
   Stance: Adds one bold element.
   Temperament: Agrees fast, then quietly does it their own way.
3. Real estate developer (buyer; outerhaven) [buyer] [new]
   Method: Pain: Needs project capital before the window closes. Walks when: The numbers are vague or the timeline slips. Opens up when: The capital stack and timeline are laid out in plain numbers.
   Stance: Speaks for the user.
   Temperament: Concedes small points to win the big one.
4. The Null (archetype; archetype) [guest]
   Method: Assume the number means nothing until shown otherwise.
   Stance: Checks cost and time.
   Temperament: Speaks rarely, and only in short verdicts.

Constraint: Meaning never depends on color alone.
Task: Seat comparer: the same work done for a fee or for a share gives cash now against value later, with the bad case for each and the point where the share wins.
```

Provider: claude. Model: claude-opus-5-5.
