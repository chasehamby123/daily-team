# 2026-12-26: The Unlabelled Case

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-26: Museum curator · Stand-up comedian · Private equity principal · Benjamin Franklin" width="100%">

**Task:** Downside check: a plan's cost, likely gain, and odds give the worst case, the expected result, and whether the loss is capped.

**Constraint:** No more than two levels of heading.

**Season:** 2026-10-07

**Decision:** The page takes a teaser's reported EBITDA, each add-back with its stated reason, the purchase multiple, diligence cost, and close odds, and returns the worst case, the expected result, and whether the loss is capped, for a pay-at-close p...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Museum curator. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Museum curator: The Unlabelled Case**\
I start with the empty vitrine. An add-back with no reason gets no number in the total.\
It sits greyed out with a tag: "No explanation given. Not counted."\
Error state first. If adjusted EBITDA runs more than 30% above reported, that warning is the first thing on screen.\
Then three results: worst case, expected result, loss capped yes or no.\
Two questions only: teasers screened per quarter, and typical deal size. Together they price a year of screening.\
The result is a card one screen tall. It gets forwarded to the IC chair as it is.

**2 · Stand-up comedian: Close on the Loss**\
I wrote the last line first. "Worst case: you pay $8.4M for earnings that never existed."\
Everything above it is setup: inputs, add-backs, odds. Only that number gets the pause.\
Every field has a unit. Every result shows its formula on tap.\
One wrong decimal and the room stops trusting the whole act.\
The principal has barely spoken. I want their version before we lock the order.

**Private equity principal (buyer; outerhaven): Pay for It When It Shows Up**\
Last spring a teaser showed $5.0M adjusted. $1.2M of that was "owner one-time" items.\
Three of those items turned up every single year.\
We ran full diligence anyway and lost $420k when the QoE came back.\
Give me two columns with the same inputs. Usual: 7x on $5.0M at close.\
Other: 7x on the $3.8M clean, plus an earnout on the $1.2M if it shows up in the trailing twelve months.\
Show the bad case for both. That page I forward.

**Benjamin Franklin (guest): The Crossed-Out Ledger**\
Hundreds of teasers to find one call. That is a sorting problem wearing a valuation costume, and it's funny how much it costs.\
My method is a ledger: reasons to pursue on the left, reasons to walk on the right, each one weighted.\
Where a pro and a con weigh the same, strike both out. What remains is the decision.\
The brief says cost, gain, odds. I'd ask whose odds. The seller's banker wrote the gain.

### Clash

**2 · Stand-up comedian:** Principal, does a seller ever take that earnout, or are we building a column nobody signs?

**Private equity principal (buyer; outerhaven):** One did. The founder said the items were real and he'd wait for them. Two others walked. So put the drop on the page: 35% close odds pay-at-close, 25% with the earnout.

**4 · Benjamin Franklin:** Curator, your empty case and my struck line are the same move. An unexplained add-back weighs zero. Cross it out.

**1 · Museum curator:** Same weight, different display. A struck line disappears. A grey case stays on the wall so the reader sees what the banker tried. And I'm breaking the brief's single worst case into two: dies after diligence, and closes on bad add-backs. Those are different losses.

**2 · Stand-up comedian:** Two worst cases kill the ending. One number lands. Two numbers are a list.

**1 · Museum curator:** Then the larger one lands and the smaller one sits under it in grey. On cost: an AI pass reads the CIM and tags each add-back as recurring, one-time, or unsupported. That costs about $8k a deal against a $160k QoE. A named associate signs the tags before any number shows as clean.

**4 · Benjamin Franklin:** Bad case, in numbers. Every add-back fails and the deal still closes. Pay-at-close: $35.0M paid for a $26.6M business, $8.4M lost, loss not capped. Earnout: $26.6M paid, earnout pays zero, loss capped at diligence, $428k. If close slips six months, add about $90k of deal-team time to both columns.

**Private equity principal (buyer; outerhaven):** That holds. But your weights are where the banker gets back in. I had an associate score every con at 1 to keep a deal he liked alive.

**4 · Benjamin Franklin:** Then the page sets the weights on a fixed scale and shows them. The associate doesn't pick them.

### Decision

The page takes a teaser's reported EBITDA, each add-back with its stated reason, the purchase multiple, diligence cost, and close odds, and returns the worst case, the expected result, and whether the loss is capped, for a pay-at-close path and an earnout path side by side.

Concept: The Unlabelled Case

- Museum curator: unexplained add-backs stay visible in grey at zero weight, the 30% gap warning comes first, the two qualifying questions are used, and the result card can be forwarded.
- Stand-up comedian: the worst-case line ends the card in the largest type, and every field shows its unit and formula.
- Private equity principal (buyer; outerhaven): two columns with identical inputs, earnout on unproven add-backs, close odds at 35% and 25%.
- Benjamin Franklin: a fixed-weight pursue/walk ledger runs as a pre-screen, with equal pairs struck through.
- The comedian lost on a single worst case. The two losses differ in size and cause, and merging them hides the $8.4M overpay behind the $428k diligence loss. The principal's doubt about the ledger is still open. Fixed weights limit the gaming, but the principal says associates will still choose which lines go in.
- Bad case: tested with all $1.2M of add-backs failing, the deal closing, and a six-month slip. Pay-at-close loses $8.5M and is not capped. The earnout path loses $518k and is capped. The page holds and recommends the earnout column whenever the unexplained share is above 15%.

### Build notes

1. Inputs: reported EBITDA, a table of add-back rows (amount, reason text, AI tag, signer name), multiple, diligence stages ($8k AI pass, $160k QoE, $260k legal), close odds per path, and slip in months. A row with an empty reason renders grey at weight zero.
2. Results: worst case A = full diligence lost. Worst case B = add-back shortfall × multiple, shown as $0 on the earnout path. Expected result = odds × gain − (1 − odds) × sunk diligence − odds × shortfall × multiple × failure share. Each figure opens its formula on tap.
3. Qualifying block on the card: teasers per quarter × typical deal size × the share with unexplained add-backs above 15% gives the yearly exposure. That single line is what a call follows from.

**Guest:** Benjamin Franklin (historical; died 1790). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-26
Season: 2026-10-07

1. Museum curator
   Method: Design the error and empty states first.
   Stance: Plans how it reaches people.
   Temperament: Treats every rule as a challenge.
2. Stand-up comedian
   Method: Make the ending first.
   Stance: Guards execution quality.
   Temperament: Insists on hearing from the quietest person.
3. Private equity principal (buyer; outerhaven) [buyer] [new]
   Method: Pain: Screens hundreds of teasers to find one worth a call. Walks when: The teaser hides the real earnings. Opens up when: Earnings are shown clean with every adjustment explained.
   Stance: Pushes for a less expected result.
   Temperament: Tells a story from the workshop instead of arguing.
4. Benjamin Franklin (historical; died 1790) [guest]
   Method: List the pros and cons, weigh them, and cross out equals.
   Stance: Questions the brief.
   Temperament: Laughs at the problem first, then takes it apart.

Constraint: No more than two levels of heading.
Task: Downside check: a plan's cost, likely gain, and odds give the worst case, the expected result, and whether the loss is capped.
```

Provider: claude. Model: claude-opus-5-5.
