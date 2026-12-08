# 2026-12-09: Three Panels

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-09: Comic artist · Museum curator · Private equity principal · Archivist from 2300" width="100%">

**Task:** Scenario comparer: three versions of a plan with the buyer's own numbers give a side-by-side table of outcomes.

**Constraint:** Prints clearly on a black-and-white printer.

**Season:** 2026-10-07

**Decision:** The page takes a teaser's reported EBITDA, its add-backs, and the asking multiple, and prints one black-and-white sheet comparing three columns: as presented, defensible, and bad case.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Comic artist. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Comic artist: Three Panels**\
Act one: the teaser's own adjusted EBITDA, exactly as the banker drew it.\
Act two: the same number with each add-back peeled off, one caption per adjustment.\
Act three: the bad case. Add-backs fail, the deal slips, the price stays.\
Three columns side by side, read left to right like a strip.\
The one bold thing is a solid black bar under each column. Its length is the earnings.\
No colour needed. Black ink on white is what panels were made for.

**2 · Museum curator: The Wall Label**\
I sorted 40 teasers from the last two quarters before deciding anything.\
The genre convention is the footnote. Add-backs live there, small, unsigned.\
I break that one rule. Every add-back becomes its own row with a label: what it is, who calculated it, what proof was shown.\
Everything else stays conventional: three columns, totals at the bottom.\
I cut the upside case. The seller already wrote one.

**Private equity principal (buyer; outerhaven): Clean or Walk**\
I screen about 300 teasers a year. Maybe 12 get a call.\
I type in the reported EBITDA and each add-back the teaser lists.\
The page shows me reported, defensible, and stripped, with a reason on every line.\
If it hides how it got a number, I treat it like a teaser that hides earnings.\
Two questions up front: teasers a month, typical deal size. Nothing else.

**4 · Archivist from 2300: The Ledger Sheet**\
Your files will not open in my century. Paper will.\
One sheet, plain ruled table, every number in figures with units written out.\
Under each column, the formula in words, so a stranger can redo it by hand.\
Cost check first: what does a screen cost now, in hours and fees, and what does this cut.\
I will wager on what survives the photocopier.

### Clash

**3 · Private equity principal:** Comic artist, your first panel is the banker's number. I have read 300 of those this year. If panel one looks like their deck, I am gone before panel two.

**1 · Comic artist:** Then panel one shows the banker's number with every add-back hanging off it as a caption, so you see the—

**2 · Museum curator:** Wait. Of my 40 teasers, 31 put add-backs in a footnote, 22 never named who calculated them, and 9 called the owner's salary non-recurring. So each add-back gets its own row with a source tag, and the upside column goes.

**4 · Archivist from 2300:** Curator, I wager the tags survive and any grey shading does not. Grey goes to mud on an office laser. On cost: AI reads the teaser and drafts the add-back rows in 4 minutes against 45 for an analyst. At 25 teasers a month that is 17 hours back.

**3 · Private equity principal:** Archivist, a draft that took 4 minutes is a draft I do not trust. Put a named reviewer and a date on every accepted add-back, or the 17 hours mean nothing to me.

**1 · Comic artist:** Fine, signature line. The bar stays. Solid black, no grey, it prints on anything. Curator, you cut the upside, so I take that space for—

**2 · Museum curator:** For the diligence fee, yes. Same inputs, two ways to pay. Usual: 350k quality-of-earnings report before LOI. Shortcut: 40k reviewed pre-screen now, full report only after exclusivity, paid as a success fee at close.

**3 · Private equity principal:** Run it on my numbers. Teaser says 6.0m adjusted EBITDA, 1.8m of it add-backs, at 8x. Half the add-backs fail: 5.1m, worth 40.8m against the 48.0m I would have paid. Overpay 7.2m. Deal slips six months and dies after LOI: usual path loses 350k, shortcut loses 40k. Both hold.

**4 · Archivist from 2300:** Principal, then my wager: within a year this gets forwarded as a photocopy of a photocopy. Without the formula row under each column, nobody can check your 7.2m. I bet the formulas are the first thing cut when space runs short.

**1 · Comic artist:** Then they go on the back. One sheet front, three panels, the bar. Formulas on the reverse side, and if the copier skips the back—

### Decision

The page takes a teaser's reported EBITDA, its add-backs, and the asking multiple, and prints one black-and-white sheet comparing three columns: as presented, defensible, and bad case. Under the table it shows a 12-month cost of screening and a usual-versus-shortcut diligence fee comparison.

Concept: Three Panels

- Comic artist: three columns read as acts, with a solid black bar under each sized to EBITDA.
- Museum curator: each add-back on its own row with a source tag, the upside column cut, and the fee comparison in the freed space.
- Private equity principal: the two opening questions, teasers per month and typical deal size, plus a named reviewer and date on every accepted add-back.
- Archivist from 2300: plain ruled table, units written out, formulas in words on the reverse side, and the 4-minute AI draft against the 45-minute analyst cost.
- Lost: the Archivist lost formulas on the front, because one-sheet readability for a screener outweighs it. The Archivist's wager that the back gets dropped in copying stays open, and the front carries a line reading "Formulas: reverse side."
- Bad case: half of 1.8m add-backs disallowed and a six-month slip to a dead deal. EBITDA falls 15 percent to 5.1m, overpay at 8x is 7.2m, and sunk fees are 350k usual against 40k shortcut. The page holds, and the bad-case bar prints 15 percent shorter.

### Build notes

1. Inputs: teasers per month, typical enterprise value, reported adjusted EBITDA, multiple, and up to 10 add-back rows. Each row has a description, amount, source, and an accept/half/reject toggle. Output a three-column table with totals, implied value, and overpay against the asking price. Below it, show annual analyst hours (teasers × 12 × 41 minutes saved) and the usual-versus-shortcut fee rows with the dead-deal loss for each.
2. Print CSS: pure black on white, 1pt rules, no fills except the solid black EBITDA bars drawn as bordered divs. Reject rows marked with "×" and struck through, half rows marked "½". A4 and Letter safe at 12mm margins. A page break puts the worded formulas on sheet two.
3. AI draft step: paste teaser text and get pre-filled add-back rows labelled "Draft, unreviewed" until a reviewer name and date are entered. Print the draft time next to the 45-minute manual baseline.

**Guest:** Archivist from 2300 (future; invented). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-09
Season: 2026-10-07

1. Comic artist
   Method: Structure it in three acts.
   Stance: Adds one bold element.
   Temperament: Impatient; cuts people off mid-sentence.
2. Museum curator
   Method: Take the conventions of a genre and break exactly one.
   Stance: Cuts scope.
   Temperament: Hoards evidence before saying anything.
3. Private equity principal (buyer; outerhaven) [buyer] [new]
   Method: Pain: Screens hundreds of teasers to find one worth a call. Walks when: The teaser hides the real earnings. Opens up when: Earnings are shown clean with every adjustment explained.
   Stance: Speaks for the user.
   Temperament: Distrusts anything that came too easily.
4. Archivist from 2300 (future; invented) [guest]
   Method: Keep it readable after the software that made it is gone.
   Stance: Checks cost and time.
   Temperament: Turns every disagreement into a wager.

Constraint: Prints clearly on a black-and-white printer.
Task: Scenario comparer: three versions of a plan with the buyer's own numbers give a side-by-side table of outcomes.
```

Provider: claude. Model: claude-opus-5-5.
