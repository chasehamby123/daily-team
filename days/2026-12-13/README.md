# 2026-12-13: One Red Bar, priced

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-13: Industrial designer · Choreographer · Family office CIO · Repair technician from 2140" width="100%">

**Task:** Leak finder: a funnel of stages with counts gives the stage that loses the most and what fixing half of that loss would be worth.

**Constraint:** Prints on one A4 page.

**Season:** 2026-10-07

**Decision:** The page takes a one-line mandate, four stage counts and a cost per stage, ranks the stages by money lost per year, and puts a red bar on the worst stage with the value of halving that loss.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Industrial designer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Industrial designer: One Red Bar**\
Here is the sentence first. The CIO types in the mandate and four stage counts, and the page names the stage that costs the most and what half of that cost is worth per year.\
I hold off on any layout until that sentence survives.\
The bold part is one red bar the full width of the A4 sheet, sitting on the stage that leaks.\
Everything else is grey type at 10 point.\
Who hasn't spoken yet. I want that person before we lock anything.

**2 · Choreographer: The Blank Box**\
I start with what goes wrong.\
A CIO fills this from memory at 7 a.m. Funded comes out bigger than diligence. The page should say "your counts rise between stages 3 and 4, check them" and leave the bar off.\
If a field is zero, the funnel stops there and says so plainly.\
The user is tired and has read too many decks. Every message is one line long.\
The empty page shows a worked example, already filled, so nobody faces a blank form.

**Family office CIO (buyer; outerhaven): Mandate First**\
Ha. Four hundred and twelve decks last year. We read thirty-eight. We funded two.\
Most of what lands here was blasted to fifty offices with my name pasted in.\
So the first line on the page is my mandate in one sentence. If it opens with "opportunities" I close the tab.\
Three stages. Received, fits, funded. Anything more and I'm doing data entry for someone's CRM.\
Show me what the misses cost. I already know they happen.

**4 · Repair technician from 2140: One-Tool Funnel**\
Every part on this page gets fixed with one tool: a pencil on the printout.\
Each stage gets a count and a cost per deal. Hours times rate, or the fee.\
Rank by money lost. Counts lie when the stages cost different amounts.\
I'll keep a tally of who wins what today.\
Cost in, cost out, and a time to payback in months. Nothing else.

### Clash

**3 · Family office CIO:** Industrial designer, a red bar on stage one. It's always stage one. I could have told you that for free, so ranked by count the page tells me nothing new.

**4 · Repair technician from 2140:** CIO is right. Price it. 374 rejected decks at 0.4 hours and $200 an hour is $29,920. Two diligences that died at $40,000 each is $80,000. Diligence leaks more. Score: buyer one, lead zero.

**2 · Choreographer:** Repair technician, then we need a cost field per stage, and a CIO going from memory leaves it blank. So blank means fall back to count. No, wait. Blank should take a default cost shown in grey, with "edit this" beside it. I came in arguing for count. I've changed my mind.

**1 · Industrial designer:** Repair technician, you've had one turn and you said "one tool." Which step does a machine take off the desk?

**4 · Repair technician from 2140:** The first read. A model checks each deck against the one-line mandate at about $0.30 a deck, so 412 decks cost $124. Before counsel bills $40,000, it reads the data room and flags the breaks it can find. The CIO's analyst signs off. Score: me two.

**3 · Family office CIO:** Choreographer, cut it to three stages. Five boxes means I'm filling a form.

**2 · Choreographer:** CIO, three stages hides diligence, and that's the stage the technician just priced at $80,000. Four stages. The page can't find a leak in a stage it never asks about.

**1 · Industrial designer:** CIO, two columns with the same inputs. A retainer screener costs $48,000 a year whether anything funds. Ours charges 0.5% of the cheque on funded deals only, so a $5M cheque costs $25,000.

**4 · Repair technician from 2140:** Industrial designer, bad case. Volume halves to 206 and diligence fees double to $80,000. The screening loss falls to $14,960. The diligence loss rises to $160,000, and half of that is $80,000. With zero funded, the retainer still costs $48,000 and the share costs $0. It holds. Score: lead one, buyer one, me two.

**3 · Family office CIO:** Choreographer, four stages, fine. The mandate line goes first or I'm gone. And I still say nobody fills in a cost field, default or not.

### Decision

The page takes a one-line mandate, four stage counts and a cost per stage, ranks the stages by money lost per year, and puts a red bar on the worst stage with the value of halving that loss.

Concept: One Red Bar, priced

- Industrial designer: the one-sentence result and the full-width red bar on the costliest stage.
- Choreographer: rising-count and zero-count messages, a pre-filled example on load, and grey default costs marked "edit this."
- Family office CIO: the mandate line at the top of the page, no deal-flow language, and two questions only: typical cheque size, and how many months the counts cover.
- Repair technician from 2140: ranking by dollars, a cost per deal per stage, AI first read at $0.30 a deck, AI data-room flags before counsel, analyst sign-off, and a printable layout corrected in pencil.
- Lost: the CIO lost three stages, because three would hide diligence, the $80,000 leak. The lead lost ranking by count, because count pointed at the cheaper stage. The cost-field dispute stays open. Defaults ship, and the CIO expects them to go unedited.
- Bad case: halved volume and doubled diligence fees were tested. The leak moves further into diligence and the half-fix rises to $80,000 a year. With zero deals funded, the share column costs $0 and the retainer costs $48,000. The page holds.

### Build notes

1. Fix the input order as mandate sentence, cheque size, months covered, then four rows (received, fits mandate, diligence, funded), each with a count and a grey default cost of $80, $80 and $40,000. Annualise using months covered.
2. Render the result as one A4 block: stages ranked by dollars lost, a full-width red bar on the top stage, and one line giving the half-fix value per year and the AI screening cost beside it. Below that, the retainer and 0.5% share columns sit side by side, each with a zero-funded line.
3. Write the validation messages before the layout: counts that rise between stages, a zero stage, and a missing mandate. Each message is one line, and the bar is withheld until the inputs pass. Test with print preview at A4 and 10-point type.

**Guest:** Repair technician from 2140 (future; invented). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-13
Season: 2026-10-07

1. Industrial designer
   Method: Reduce it to one sentence before making anything.
   Stance: Adds one bold element.
   Temperament: Insists on hearing from the quietest person.
2. Choreographer
   Method: Design the error and empty states first.
   Stance: Speaks for the user.
   Temperament: Changes their mind out loud, mid-argument.
3. Family office CIO (buyer; outerhaven) [buyer] [new]
   Method: Pain: Sees too many deals that miss the mandate. Walks when: It reads like a broker blast sent to fifty offices. Opens up when: You know the mandate and bring one deal that fits it.
   Stance: Cuts scope.
   Temperament: Laughs at the problem first, then takes it apart.
4. Repair technician from 2140 (future; invented) [guest]
   Method: Make every part fixable with one common tool.
   Stance: Checks cost and time.
   Temperament: Keeps score of every point won and lost.

Constraint: Prints on one A4 page.
Task: Leak finder: a funnel of stages with counts gives the stage that loses the most and what fixing half of that loss would be worth.
```

Provider: claude. Model: claude-opus-5-5.
