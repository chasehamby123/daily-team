# 2026-12-05: Stay-In Sheet

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-05: Packaging designer · Window dresser · Investment banker · Mary Anning" width="100%">

**Task:** Downside check: a plan's cost, likely gain, and odds give the worst case, the expected result, and whether the loss is capped.

**Constraint:** Under 100 words of fixed text on the page.

**Season:** 2026-10-07

**Decision:** The page lets a bidder in a banker's sale process enter cost to finish, gain if it closes, and odds, then shows worst case, expected result, and whether the loss is capped, for the standard diligence path and an AI-first path side by side.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Packaging designer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Packaging designer: Three Boxes**\
The 100-word cap. I hate it. Keeping it.\
Three inputs: cost to finish, gain if it closes, odds.\
Three outputs, one row: worst case, expected, capped yes or no.\
No paragraph to explain the math. The labels have to do that.\
If it reads well on the first draft, I'll assume we missed something.

**2 · Window dresser: Loss in the Front Window**\
One rule. The worst case sits first, largest, left.\
Everything else is smaller and to the right.\
Show me a bidder with 70% odds and a $50k loss. The rule makes a small number look like a fire.\
That is where it breaks. I'll note it and keep the rule anyway.\
Before anyone argues, put real numbers in it and show me.

**Investment banker (buyer; outerhaven): Stay-In Sheet**\
I send this link to bidders myself. My name and process dates go at the top.\
Every question routes back to me. Nothing goes to the seller directly.\
The bidder enters what they've spent, what's left to spend, their odds.\
They see the cost of walking now against the cost of staying.\
Bold piece: a line for a seller-funded diligence cap if the seller pulls the deal.\
Bet you a dinner that line alone keeps two bidders past the LOI.

**4 · Mary Anning: Re-run After Each Round**\
Her method was to go back over the same ground after every storm, because the cliff had changed.\
Here that means the bidder re-runs the check at IOI, at LOI, and at confirmatory.\
Each run saves one bar. Three bars, side by side, in dollars.\
The page shows how the worst case moved since last time.\
Costs and dates come first. Each bar records the week it was run.

### Clash

**2 · Window dresser:** Banker, show me a bidder who sees "worst case: -$1.2M" first and still stays. I want a real case, not your hunch.

**Investment banker (buyer; outerhaven):** Bidders walk because they guess the loss and guess high. Give them the real figure, capped, and they stop guessing. A dinner says the capped number keeps them in.

**1 · Packaging designer:** Your diligence-cap line came too easy. Sellers don't sign that. If it shows a cap that doesn't exist, you lose the bidder and your mandate.

**Investment banker (buyer; outerhaven):** Then make it a toggle that's off by default. I turn it on only when the seller has agreed. I stay the one who decides.

**1 · Packaging designer:** Fine. Toggle stays. Mary, your three bars cost words and need a stored history. That's a second page.

**4 · Mary Anning:** The first run tells a bidder nothing about direction. Here are the numbers: gain $8M, odds 40%, standard diligence $900k. Expected comes to $2.3M. With an AI first pass at $150k plus a signed review at $250k, expected is $2.8M.

**4 · Mary Anning:** Bad case: odds halve to 20% and the deal slips six months, adding $300k in carry. Standard path drops to +$0.4M with $1.2M at risk. AI path holds at +$0.9M with $700k at risk. Both stay positive. Only the AI path keeps the loss under $1M.

**2 · Window dresser:** My rule failed at 70% odds, just as I said. A $150k loss sat largest on the page and read as a disaster. Worst case still goes first, but the size should follow the dollars.

**1 · Packaging designer:** No. Size that moves is something to explain, and I have no words to spare. Mary's bars are still out.

**4 · Mary Anning:** Then the bidder re-runs it at LOI and has nothing to compare against. That's the storm with no second look.

### Decision

The page lets a bidder in a banker's sale process enter cost to finish, gain if it closes, and odds, then shows worst case, expected result, and whether the loss is capped, for the standard diligence path and an AI-first path side by side.

Concept: Stay-In Sheet

- Packaging designer: the 100-word cap and one row of three outputs per path.
- Window dresser: worst case sits first on the left in both rows, at fixed size.
- Investment banker (buyer; outerhaven): banker's name, process dates, and contact at the top, plus a diligence-cap toggle that is off by default.
- Mary Anning: the bad-case figures and a single "last run" number saved in the URL. The three-bar history is out.
- Lost: Mary Anning lost the three-bar history because it needs storage and more than 100 words. Window dresser lost size-by-dollars because it would need a caption. The bar argument stays open for version 2.
- Bad case: odds halved to 20% plus a six-month slip with $300k carry. The AI path stays at +$0.9M with $700k capped, so the page holds and shows the AI path as the shortcut.

### Build notes

1. Write the fixed text and count it before layout: field labels, six output labels, toggle label, the line "AI first pass reviewed and signed by [named reviewer]", and the banker header. Stay at 95 words or fewer.
2. Add two setup fields that only the banker sees: deal size and weeks since launch. Show "week N of process" in the bidder's result row.
3. Encode inputs and the last-run worst case in the URL hash. On reload, show the previous worst case next to the current one as a single number, with no chart.

**Guest:** Mary Anning (historical; died 1847). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-05
Season: 2026-10-07

1. Packaging designer
   Method: Choose the constraint you like least and keep it.
   Stance: Cuts scope.
   Temperament: Distrusts anything that came too easily.
2. Window dresser
   Method: Set one rule, follow it strictly, and note where it fails.
   Stance: Speaks for the user.
   Temperament: Asks for a demonstration before any opinion.
3. Investment banker (buyer; outerhaven) [buyer] [new]
   Method: Pain: Mandates stall when buyers lose interest mid-process. Walks when: It competes with their process or goes around them to the client. Opens up when: It brings buyers into their process and keeps them as the lead.
   Stance: Adds one bold element.
   Temperament: Turns every disagreement into a wager.
4. Mary Anning (historical; died 1847) [guest]
   Method: Search the same ground again after every storm.
   Stance: Checks cost and time.
   Temperament: Answers questions with sketches and numbers.

Constraint: Under 100 words of fixed text on the page.
Task: Downside check: a plan's cost, likely gain, and odds give the worst case, the expected result, and whether the loss is capped.
```

Provider: claude. Model: claude-opus-5-5.
