# 2026-12-21: The Rework Card

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-21: Textile designer · Comic artist · Revenue cycle manager · Penelope" width="100%">

**Task:** Benchmark checker: the buyer's own figures sit next to typical ranges they can edit, with each gap marked ahead, level, or behind.

**Constraint:** Three-column grid only.

**Season:** 2026-10-07

**Decision:** The page lists the buyer's denials by reason code and rework hours in column one, editable typical ranges with named sources in column two, and an ahead, level, or behind mark with the monthly hours gap in column three, filtered by one p...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Textile designer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Textile designer: The Swatch Card**\
One card, three columns, cut like a swatch sample.\
Left is your figure, middle is the typical range, right is the mark.\
I showed the bare card to a billing lead at ten percent done. It had one row, denial rate, and no styling.\
She read that row before anything else, so it stays first.\
Six rows, one file, two days to build. Anything past that costs a week.

**2 · Comic artist: Three Panels Across**\
Each row reads left to right like a strip: what you have, what others have, what it costs you.\
I talked to a biller who hates benchmarks.\
Her words: every average she's seen came from somebody else's payer mix.\
So the range is editable or it's useless.\
Cut to six rows. No charts. No intro paragraph.

**3 · Revenue cycle manager: The Rework Ledger**\
Start where my team already counts: denials by reason code, hours logged against each.\
Auth missing, eligibility, medical necessity, coding, timely filing.\
My figure, your range, then the gap in hours a month. Use hours, not a percent.\
Bold part: carry that gap forward six months so my CFO sees the cost pile up.\
If it treats every payer the same, I'm gone.

**4 · Penelope: The Unpicked Range**\
A range that arrives already filled in from a report came too easily.\
Let each one sit marked as draft until the person sets it against their own payers.\
Undo the default. Make them pick it again, row by row.\
The user is a manager whose staff spends days on prior authorisations.\
She needs the page to admit what it does not know about her payers.

### Clash

**2 · Comic artist:** Textile designer, twenty rows is a spreadsheet nobody reads. Cut it. Six. The biller said every benchmark she's seen came from someone else's payer mix.

**1 · Textile designer:** Six is fine. The first row stays denial rate. I showed it at ten percent and that's the row she read first.

**3 · Revenue cycle manager:** I'll bet you a month of my appeals queue I close the tab at that row. Denial rate is the number my CFO waves at me. Start at reason codes and the rework hours I log against each one.

**4 · Penelope:** Revenue cycle manager, look at the ranges beside your codes. Who set them? I would keep each one marked draft until you test it against your own payers.

**3 · Revenue cycle manager:** Draft on every row means I'm doing your homework. Wager: prefill them, name the source, let me overwrite, and I forward it to two directors by Friday. Leave them blank and nobody gets past row two.

**2 · Comic artist:** Payer is the biller's whole complaint. One payer selector above the grid, same three columns, no fourth. Done.

**1 · Textile designer:** The selector costs a day. I'll take it. Reason codes go first, I give that. Bad case: 12,000 claims a month, auth denials at 4.0 percent against a 1.5 to 2.5 range, 0.5 rework hours each. That's 240 hours against 150, so 90 hours a month, $2,880 at $32 loaded. Halve volume and it's 45 hours, $1,440 a month, still behind for every month it runs.

**2 · Comic artist:** Share line. A flat $4,000 a month to work the queue, or 15 percent of what's recovered. At $40,000 recovered the share is $6,000. Halve volume and it's $3,000, under the flat fee. Same inputs, both shown.

**4 · Penelope:** Let the machine read the remittance codes and denial letters and sort them by reason. Triage drops from 10 minutes to 2. But your coding lead signs every appeal, and the ranges still ship marked draft.

**3 · Revenue cycle manager:** I'll take the triage. On the draft flag my wager stands, and the first week of forwards settles it.

### Decision

The page lists the buyer's denials by reason code and rework hours in column one, editable typical ranges with named sources in column two, and an ahead, level, or behind mark with the monthly hours gap in column three, filtered by one payer selector.

Concept: The Rework Card

Textile designer: the three-column card, six rows, and the hours-and-dollars gap carried over six months.
Comic artist: the six-row limit, the payer selector above the grid, and the flat-fee versus 15 percent share comparison on the same inputs.
Revenue cycle manager: reason codes as the first rows, rework hours as the unit, and the six-month cost line for the CFO.
Penelope: a source and year printed under every range, and a coding lead sign-off line on any appeal drafted from machine triage.
Textile designer lost denial rate as the first row because the buyer tracks reason codes, not the headline rate. Penelope lost the draft flag on every range because the buyer's forwarding test outranks it, and that argument stays open until the first week of forwards.
Bad case: at half volume the auth gap is 45 hours and $1,440 a month, $8,640 over six months. The 15 percent share costs $3,000 against a $4,000 flat fee. Triage at 2 minutes instead of 10 saves 32 hours a month on 240 auth denials, including those whose appeals fail. The page holds.

### Build notes

1. Build a 3-column CSS grid with six rows: auth missing, eligibility, medical necessity, coding, timely filing, rework hours per denial. Each middle cell holds two number inputs with a source and year line beneath. Column three computes the mark and the hours gap.
2. Ask two questions above the grid: monthly claim volume, and months the denial rate has run above range. Use them to fill a six-month cost line and the flat-fee versus share comparison, each with a half-volume row.
3. Add a payer dropdown that swaps the default ranges per payer. Add a triage note showing minutes saved at 10 versus 2 per denial, with a fixed line naming the coding lead as the person who signs off appeals.

**Guest:** Penelope (myth; Greek myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-21
Season: 2026-10-07

1. Textile designer
   Method: Show it to someone at 10 percent done.
   Stance: Checks cost and time.
   Temperament: Defends the first idea in the room.
2. Comic artist
   Method: Interview someone who dislikes the category.
   Stance: Cuts scope.
   Temperament: Impatient; cuts people off mid-sentence.
3. Revenue cycle manager (buyer; voxxy) [buyer] [new]
   Method: Pain: Staff time drains into prior authorisations and denials. Walks when: It ignores how payers behave in practice. Opens up when: It starts from the denial reasons and rework hours they already track.
   Stance: Adds one bold element.
   Temperament: Turns every disagreement into a wager.
4. Penelope (myth; Greek myth) [guest]
   Method: Undo what is not ready and buy time to get it right.
   Stance: Speaks for the user.
   Temperament: Distrusts anything that came too easily.

Constraint: Three-column grid only.
Task: Benchmark checker: the buyer's own figures sit next to typical ranges they can edit, with each gap marked ahead, level, or behind.
```

Provider: claude. Model: claude-opus-5-5.
