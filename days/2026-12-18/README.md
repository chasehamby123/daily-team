# 2026-12-18: repayment first

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-18: Blacksmith · Packaging designer · Private credit fund manager · Entropy" width="100%">

**Task:** Objection sorter: the buyer ticks the doubts they have and gets a plain answer and one question to ask any provider for each.

**Constraint:** Lowercase only.

**Season:** 2026-10-07

**Decision:** the page lets a private credit fund manager tick the doubts they hold about outside diligence help, ordered downside and collateral first, and returns for each a one-line drawable answer, the point at which that doubt turns true, and one...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Blacksmith. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Blacksmith: what it holds**\
ask a child what tongs are for. "so you don't burn your hand." that's the bar for every answer.\
each doubt gets one sentence a kid could repeat: what this part of the deal is for.\
first i want one word nailed down. "ready." nobody types it on this page until it means one thing.\
the result card has to travel. the fund manager forwards it to the associate, the associate forwards it to the borrower.\
that's how it reaches people: one card, passed hand to hand like a tool down the bench.

**2 · Packaging designer: the 11pm tick box**\
design for the associate at 11pm with a data room missing half its files and an ic memo due at 8.\
twelve doubts, one tick each, no login, no scrolling past the fold to start.\
every answer stays under 40 words. every provider question has a copy button.\
if they have to retype it into an email, we lost a point.\
print view fits on one a4 sheet. i'll count clicks: three to get the answer, no more.

**3 · Private credit fund manager: repayment first**\
the brief is wrong. my doubt isn't about the provider. it's that borrowers show up with forty pdfs and no way to repay.\
so the list starts with downside: what happens if cash stops, what's the collateral worth in a fire sale, who's senior.\
upside goes last or not at all.\
every answer needs a drawing i can redo on a napkin: cash in, debt service, what we sell.\
if a box can't be drawn, it doesn't go on the page.\
i've had three vendors this year explain "ai diligence" to me. none of them asked how the loan gets repaid.

**4 · Entropy: what rots first**\
everything here holds on signing day. i do my work at month four.\
monthly reporting stops. the receivables age. the appraisal goes stale. the key person leaves.\
each answer gets a mark: when this doubt turns true if nobody watches it. week one, month three, month nine.\
sort by the clock and the page shows the reader their decay before it happens.\
decide the order now. i have other things to wear down after lunch.

### Clash

**1 · Blacksmith:** fund manager, define "ready." i'm not putting it on a button until it means one thing.

**3 · Private credit fund manager:** blacksmith, ready means i can draw it on one card: cash in, debt service, what we sell if it stops. and skip the child's voice on my page. i've been talked to like i'm nine by two vendors already.

**4 · Entropy:** fund manager, your card holds on day one. by month four the borrower stops sending monthlies. sort the doubts by when they rot, not by downside first.

**3 · Private credit fund manager:** entropy, no. collateral first or i close the tab. your clock goes inside each answer, not in the order.

**2 · Packaging designer:** score that fund manager 1, entropy 0 on order. entropy, your clock still wins a slot: one "breaks at" tag per answer, inside the 40 words. no new column.

**1 · Blacksmith:** packaging designer, i want the shortcut beside it. same diligence work, two ways to pay: a flat $60k a deal, or the provider takes 40 bps at close and nothing if the deal dies. both on the result card.

**3 · Private credit fund manager:** blacksmith, here's the bad case. ten deals at $20m, four die after diligence. flat fee is $600k, and $240k of it is sunk. at 40 bps it's $80k on each of six closes, $480k, $0 sunk. halve the volume to five deals with two dead: flat is $300k with $120k sunk, success fee is $240k with nothing sunk. if a deal slips six months, the provider waits for its money and i don't.

**4 · Entropy:** blacksmith, the saving is earlier than that. an ai reads the data room on day two for $4k a deal and flags the missing repayment path. two of the four dead deals die at week one, not week nine. flat-fee sunk cost drops from $240k to $120k for $40k of screening.

**2 · Packaging designer:** entropy, and a named credit analyst signs every flag, with the name printed on the card. fund manager 2, entropy 1.

**4 · Entropy:** packaging designer, keep score of month four instead. downside-first puts the appraisal at the top. the appraisal is the first thing to go stale. the order is wrong, and it will show.

### Decision

the page lets a private credit fund manager tick the doubts they hold about outside diligence help, ordered downside and collateral first, and returns for each a one-line drawable answer, the point at which that doubt turns true, and one question to put to any provider, with a flat-fee and success-fee comparison that includes the dead-deal case.

Concept: repayment first

- blacksmith: "ready" is defined once at the top, as a repayment path drawn on one card. the result card is built to forward.
- packaging designer: 12 tick boxes, answers capped at 40 words, a copy button on each provider question, an a4 print view, three clicks to the result.
- private credit fund manager: the order runs downside, collateral, seniority, repayment, then upside. each answer carries a three-box sketch: cash in, debt service, what we sell. no child's-voice copy.
- entropy: every answer carries a "breaks at" tag (week 1, month 3, month 9), and the ai day-two screen appears as a line in the cost comparison.
- entropy lost on ordering because the buyer leaves if collateral is not first. the objection about the stale appraisal stays open, and the appraisal answer will say "breaks at month 3" in bold.
- Bad case: ten $20m deals with four dead after diligence give a flat fee of $600k with $240k sunk, against a 40 bps success fee of $480k with $0 sunk. five deals with two dead give $300k and $120k sunk, against $240k and $0. a $4k ai screen per deal cuts flat-fee sunk cost to $120k. a six-month slip moves the provider's payment and not the fund's. the page holds at both volumes.

### Build notes

1. write the 12 doubts in lowercase, in this order: downside, collateral, seniority, repayment, reporting, key person, appraisal, covenants, data room gaps, ai accuracy, who signs, upside. give each one answer of 40 words or fewer, one "breaks at" tag, one copyable provider question, and an inline svg with three boxes for cash in, debt service and what we sell.
2. put two qualifying fields above the result: typical loan size, and number of deals stalled in diligence for more than 60 days. feed both into the cost card, which shows flat fee and 40 bps success fee side by side, the sunk cost if 40% of deals die, and the same figures at half volume.
3. add the ai screen line at $4k a deal, with the analyst's name and sign-off date printed under it. build a print stylesheet that fits the ticked answers and the cost card on one a4 page, with no capital letters anywhere in the file.

**Guest:** Entropy (archetype; personified force). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-18
Season: 2026-10-07

1. Blacksmith
   Method: Ask a child to explain what it is for.
   Stance: Plans how it reaches people.
   Temperament: Will not go on until a word is defined.
2. Packaging designer
   Method: Design for the most frustrated possible user first.
   Stance: Guards execution quality.
   Temperament: Keeps score of every point won and lost.
3. Private credit fund manager (buyer; outerhaven) [buyer] [new]
   Method: Pain: Sees borrowers who are not ready for diligence. Walks when: Nobody has thought about how the loan gets repaid. Opens up when: The downside and collateral come first and the upside second.
   Stance: Questions the brief.
   Temperament: Will not accept a plan they cannot draw.
4. Entropy (archetype; personified force) [guest]
   Method: Find what breaks first as it wears down.
   Stance: Pushes for a less expected result.
   Temperament: Wants everything decided before lunch.

Constraint: Lowercase only.
Task: Objection sorter: the buyer ticks the doubts they have and gets a plain answer and one question to ask any provider for each.
```

Provider: claude. Model: claude-opus-5-5.
