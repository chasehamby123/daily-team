# 2026-12-22: The Buyer's Chair, lettered as The Ledger Line

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-22: Sign painter · Costume designer · Owner preparing to sell · Leonardo da Vinci" width="100%">

**Task:** Payback calculator: setup cost, monthly cost, and monthly gain give the month the buyer breaks even, shown on a timeline.

**Constraint:** Three colors at most.

**Season:** 2026-10-07

**Decision:** The page puts the owner in the buyer's seat, takes setup cost, monthly cost, and monthly gain, and draws the month the buyer breaks even on a ruled timeline, all-cash and earnout side by side, with the bad case shown under both.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Sign painter. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Sign painter: The Ledger Line**\
No stock icons, no sample company called Acme.\
Every label comes off a real small-business P&L: "Owner draw," "Rent," "Net before tax."\
The owner types their own figures into the same rows they already keep.\
The timeline is one ruled line, months as tick marks, like a ledger margin.\
Break-even gets one red stroke. Black ink, cream paper, that red. Nothing else.\
If the lettering is sloppy, nobody trusts the number under it.

**2 · Costume designer: Ninety Seconds**\
I timed the competitor calculators. Four minutes, eleven fields, two pop-ups.\
Three fields here. Setup, monthly cost, monthly gain. Then the timeline draws.\
Under ninety seconds from landing to the break-even month.\
One share button that copies a plain link with the figures in it.\
That link is the forward to a spouse, an accountant, a business partner.\
Show me someone using it cold before I sign off on any label.

**3 · Owner preparing to sell: The Buyer's Chair**\
I've had two brokers call me. Both opened with a number. Both were lying.\
So don't tell me what I'm worth. Put me in the buyer's chair.\
Setup cost is their price plus what it costs them to take over.\
Monthly cost has to include the manager they hire to replace me.\
Then I see how long they wait to get their money back. That tells me what they'll fight about.\
I want the list of what they'll dig into before the calculator, not after.

**4 · Leonardo da Vinci: Twelve Sketches**\
I would draw this timeline a dozen ways before picking one.\
Bars, a single line, a stack of coins, a calendar grid, a road with a marker.\
Each sketch tests a different question. The brief asks for break-even.\
The owner's fear may be a different month: the month the business stops needing them.\
A buyer prices that month as hard as the payback month.\
Draw both and see which one the owner looks at first.

### Clash

**3 · Owner preparing to sell:** Costume designer, ninety seconds is fine, but three fields hides my problem. Where does "replace the owner" go? That's the first thing every buyer will ask.

**2 · Costume designer:** Inside monthly cost, with a default of 6,500 a month and a note. Show me a tester who misses it and I'll add a fourth field.

**1 · Sign painter:** Agreed, three fields. I'll letter the default in the ledger as its own row, "Manager to replace owner," pre-filled. It still counts as one field.

**4 · Leonardo da Vinci:** Sign painter, I'll give up the coin stack and the road. I won't give up the second marker. The month the owner can walk away belongs on the same line as break-even.

**2 · Costume designer:** Second marker costs eight seconds of reading per tester. Demonstrate that it changes a decision and it stays.

**3 · Owner preparing to sell:** It does for me. If my buyer breaks even in month 46 but I'm stuck training them until month 30, that's two and a half years of my life on an earnout.

**1 · Sign painter:** Then the shortcut goes in. All-cash on one line, 75 percent up front with a 24-month earnout below it. Same three inputs, same bad case. The owner keeps upside if revenue holds and sees the cost if it doesn't.

**3 · Owner preparing to sell:** Run the bad case now. Revenue drops 30 percent after I leave and the close slips six months.

**4 · Leonardo da Vinci:** Price 600,000 plus 40,000 transition. Gain 22,000, cost 8,000: break-even month 46. Cut gain 30 percent to 15,400: net 7,400, month 87, month 93 with the slip. Earnout: buyer pays 450,000 now, the 150,000 tranche falls to 105,000, owner takes 555,000 instead of 600,000. The buyer's break-even moves to month 81, which is a deal a buyer will still sign.

**2 · Costume designer:** The numbers hold. My objection stands. Two lines and two markers is too much for ninety seconds, and I haven't seen a tester read it yet.

### Decision

The page puts the owner in the buyer's seat, takes setup cost, monthly cost, and monthly gain, and draws the month the buyer breaks even on a ruled timeline, all-cash and earnout side by side, with the bad case shown under both.

Concept: The Buyer's Chair, lettered as The Ledger Line

- Sign painter: ledger row labels from a real P&L, cream, black, and one red, the break-even stroke.
- Costume designer: three fields, a ninety-second target, a share link carrying the figures.
- Owner preparing to sell: the buyer's-chair framing, the "what buyers will check" list above the calculator, no valuation anywhere on the page.
- Leonardo da Vinci: the second marker for the month the owner can step away, drawn on the same line.
- Lost: Leonardo lost the alternate sketches because three colors and one line leave no room for them. The costume designer lost the single-line timeline because the owner showed the earnout changes when they can leave. The costume designer's demand for a tester before the second marker ships is still open.
- Bad case: tested a 30 percent revenue drop after handover plus a six-month slip. All-cash break-even moves from month 46 to 93. The earnout moves it to 81 and costs the owner 45,000. The page holds, and it shows both lines without softening either.

### Build notes

1. Above the fields, print "What a buyer will check first" as five ledger rows: owner dependency, top-customer share, three years of clean books, lease terms, staff who stay. Then ask two questions only: annual revenue band, and months until they want to sell. Owners with revenue over 1 million and under 18 months to sale go to the call list.
2. Add a row "Cleaning your books before a buyer sees them." It shows AI review of 36 months of statements at about 6,000 against 25,000 in accountant hours, signed off by a named CPA. If the deal falls through after diligence, the owner is out 6,000 instead of 25,000.
3. Build one SVG timeline, 120 months wide. Black ticks every 12 months, a red stroke at break-even, a hollow black marker at the owner's step-away month. The earnout line sits 24 pixels below the all-cash line. A "Bad case" toggle redraws both lines at minus 30 percent gain and plus six months. Test the page cold with five owners and record the seconds each one takes, as the costume designer asked.

**Guest:** Leonardo da Vinci (historical; died 1519). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-22
Season: 2026-10-07

1. Sign painter
   Method: Use found material only.
   Stance: Guards execution quality.
   Temperament: Agrees fast, then quietly does it their own way.
2. Costume designer
   Method: Count words, clicks, and seconds, then reduce each.
   Stance: Plans how it reaches people.
   Temperament: Asks for a demonstration before any opinion.
3. Owner preparing to sell (buyer; outerhaven) [buyer] [new]
   Method: Pain: Has no idea what buyers will ask or pay. Walks when: It opens with a valuation that sounds too good. Opens up when: You explain what buyers will dig into before anyone talks price.
   Stance: Pushes for a less expected result.
   Temperament: Hoards evidence before saying anything.
4. Leonardo da Vinci (historical; died 1519) [guest]
   Method: Sketch the subject many times before deciding anything.
   Stance: Questions the brief.
   Temperament: Concedes small points to win the big one.

Constraint: Three colors at most.
Task: Payback calculator: setup cost, monthly cost, and monthly gain give the month the buyer breaks even, shown on a timeline.
```

Provider: claude. Model: claude-opus-5-5.
