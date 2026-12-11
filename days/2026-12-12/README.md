# 2026-12-12: Stack First

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-12: Ceramicist · Bookbinder · Merchant banker · The Fool" width="100%">

**Task:** Pipeline health check: deals by stage and age give a list of stalled deals and the total value at risk.

**Constraint:** Results update as the user types, with no submit button.

**Season:** 2026-10-07

**Decision:** The page takes a pipeline typed in row by row (stage, days in stage, and capital stack) and, as each key is pressed, lists stalled deals with their reason, the unplaced capital at risk, and a retainer-versus-share comparison under the sa...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Ceramicist. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Ceramicist: Kiln Log**\
Three things this page must never do. Never ask for an email before the result shows.\
Never call a deal stalled without printing the reason next to it.\
Never count a headline deal size as money at risk.\
One table. A row per deal: stage, days in stage, stack. Totals redraw on every keystroke.\
Two questions at the foot: average ticket, and months your oldest deal has sat unplaced.\
Bankers forward what makes them look careful. This is that sheet.

**2 · Bookbinder: Signature Check**\
When you sew a book, every folded section has a mark on the spine. A missing one shows as a gap in the staircase.\
So each deal gets a spine: sponsor equity, mezzanine, senior debt, stacked in order.\
A tranche with no committed name shows as a gap. You see it before you read a number.\
I looked at twenty data-room trackers last week. I closed them. What stayed was this: the gap is the story.\
Age per stage, against a norm per stage. One flat number for all stages is wrong. I checked.

**Merchant banker (buyer; outerhaven): Stack First**\
I place deals. I don't rescue sponsors.\
Before we draw anything, I need two words defined. Stalled. At risk.\
Stalled means no stage change past the norm, or the sponsor cheque isn't in by term sheet.\
At risk means the unplaced tranches. The hole, not the deal.\
Show me sponsor equity as a percentage in the first column. Under 5 percent, I'm already gone.\
If the page lays the stack out that cleanly, I'll send it to my partner.

**4 · The Fool: Who Blinked**\
Everyone sorts by age. Nobody asks who paid first.\
Draw each deal as a line of people at a table. Who put money down, who is still holding theirs.\
The stalled deal is the one where everyone is waiting for someone else.\
Sort by that. Oldest first is a list. Who-blinked-first is a diagnosis.\
If I cannot sketch it on a napkin, it is not a plan yet.

### Clash

**3 · Merchant banker:** Ceramicist, your log says "stuck." Stuck by whose clock? I'm not reading another row until that word has a number on it.

**1 · Ceramicist:** Banker, your words, adopted. Stalled is no stage change past the norm, or no sponsor cheque by term sheet. At risk is unplaced tranches only. That's settled. Next item.

**2 · Bookbinder:** Ceramicist, the norm can't be one figure. Teaser to NDA runs 14 days. Term sheet to close runs 75. Set one default per stage, editable in the header, and show the default so nobody assumes we guessed.

**4 · The Fool:** Banker, draw me "at risk" on this napkin. A $40M deal with $6M unplaced. Is the risk forty or six?

**3 · Merchant banker:** Fool, six. And a deal with zero sponsor money gets no line in my total. I won't place it, so it isn't my risk.

**4 · The Fool:** Banker, then it disappears and the sponsor never learns why nobody calls back. Put those deals on top, in their own band: not placeable. That band is the finding.

**1 · Ceramicist:** Bookbinder, shortcut. Same twelve inputs, two columns: $25k-a-month retainer against a 2 percent success fee on placed tranches. AI reads the term sheets and pulls each stack. The associate signs the extracted stack before it counts.

**2 · Bookbinder:** Ceramicist, bad case, measured twice. Twelve deals, $180M of stack, five stalled holding $64M unplaced. All five slip six months and three die. Retainer path: $150k in fees regardless, and sponsors lose $135k of diligence at $45k a deal. Share path: AI extraction at $4k a deal puts dead-deal cost at $12k, and the two survivors place $26M for $520k. The share path holds if one stalled deal closes. If none close, it earns zero for six months.

**3 · Merchant banker:** Bookbinder, I'd take zero on dead deals over billing a sponsor who's out of money. I wouldn't take it on deals with no sponsor cheque. Those stay out of the share column.

**4 · The Fool:** Banker, out of the share column, fine. Out of sight, no. They go on top.

### Decision

The page takes a pipeline typed in row by row (stage, days in stage, and capital stack) and, as each key is pressed, lists stalled deals with their reason, the unplaced capital at risk, and a retainer-versus-share comparison under the same bad case.

Concept: Stack First

- Ceramicist: the three never-rules, the live table, and two qualifying questions: average ticket size and months the oldest deal has sat unplaced.
- Bookbinder: the stack spine per deal with gaps shown as missing sections, per-stage age defaults of 14, 30, 45, and 75 days, editable.
- Merchant banker: the definitions of stalled and at risk, sponsor equity percentage as the first column, a 5 percent floor.
- The Fool: a separate "not placeable" band for zero-sponsor deals. It sits below the stalled list and above the full table. It is not the top of the page.
- The Fool lost the top position because the banker's first two minutes go to placeable deals. The banker lost on hiding zero-sponsor deals, because a sponsor reading the page needs to see why they get no calls.
- Bad case: five stalled deals slip six months and three die. The share path holds when one of the five closes. It earns nothing for six months when none do, and the page prints both outcomes beside the retainer path.

### Build notes

1. Build one `<table>` with `contenteditable` cells and an `input` listener that recomputes stalled status, unplaced total, and both fee columns within 50 ms. Print the reason string, for example "term sheet, day 91 of 75" or "sponsor 2%", in each stalled row.
2. Draw each stack spine as an inline SVG, 24 px wide, with three stacked rects for sponsor, mezzanine, and senior. Unfilled tranches show as dashed outlines. Rows under 5 percent sponsor equity move into the "not placeable" band.
3. Add the AI line under the fee comparison: "Term sheet extraction: $4k per deal vs $45k manual diligence. Stack signed by: [associate name]." The total stays greyed until the name field has text.

**Guest:** The Fool (archetype; archetype). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-12
Season: 2026-10-07

1. Ceramicist
   Method: Write down what it must never do.
   Stance: Plans how it reaches people.
   Temperament: Wants everything decided before lunch.
2. Bookbinder
   Method: Collect references, then put them away and work from memory.
   Stance: Guards execution quality.
   Temperament: Measures twice and says so.
3. Merchant banker (buyer; outerhaven) [buyer] [new]
   Method: Pain: Needs placeable deals with a clear capital stack. Walks when: The sponsor has no money of their own in the deal. Opens up when: The sponsor has skin in the game and the stack is laid out.
   Stance: Questions the brief.
   Temperament: Will not go on until a word is defined.
4. The Fool (archetype; archetype) [guest]
   Method: Ask the question everyone stopped asking.
   Stance: Pushes for a less expected result.
   Temperament: Will not accept a plan they cannot draw.

Constraint: Results update as the user types, with no submit button.
Task: Pipeline health check: deals by stage and age give a list of stalled deals and the total value at risk.
```

Provider: claude. Model: claude-opus-5-5.
