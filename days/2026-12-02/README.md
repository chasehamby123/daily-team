# 2026-12-02: What They Ask First

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-02: Documentary director · Exhibition designer · Owner preparing to sell · Daedalus" width="100%">

**Task:** Risk register: risks with likelihood and impact give a ranked table and a three-by-three heat grid.

**Constraint:** Every empty state says what to do next.

**Season:** 2026-10-07

**Decision:** The page lists the 12 risks buyers check in diligence, ranks the ones the owner ticks, places them on a 3×3 grid, and shows the months of fixes against the owner's sale date before any price appears.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Documentary director. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Documentary director: What They Ask First**\
I timed the last owner I filmed. Four minutes of talk before he named his top customer.\
The page gets 90 seconds and 12 tickboxes. Each one is a risk a buyer checks in diligence.\
Tick, set likelihood and impact from 1 to 3, done. No price on screen until the risks are in.\
Two questions up front: revenue band, and months until you want to sell.\
The result is a fix list measured in months, set against that date.

**2 · Exhibition designer: The Interview Grid**\
Every heat grid has the same rule: colour does the talking. I break that one.\
Each of the 9 cells holds the question a buyer will ask about the risks inside it.\
High-high reads "If your top customer leaves next year, what is left?"\
The ranked table runs underneath in plain rows.\
The owner reads the grid as the running order of their own diligence meeting.

**Owner preparing to sell (buyer; outerhaven): The List Before the Number**\
Last fella who came round opened with "businesses like yours go for six times." I laughed him out the door.\
Six times what. Nobody's seen my books but me and Sandra.\
Tell me what they'll poke at. My biggest client is 38 percent of turnover. Will they care.\
I sign every quote. Is that a problem or a selling point.\
If the page gives me that list in order, I'll send it to my accountant tonight.

**4 · Daedalus: Every Cell Has a Door**\
A register that only names the walls is a cell. I have built one and lived in it.\
Each row carries its way out: the fix, who does it, how many months it takes.\
The grid shows where you stand now. A second state shows where you stand after the fixes.\
Empty cells say what to do: tick a risk, or move one.\
I will judge it on one thing. Can the owner walk out of the high-high corner on paper before a buyer walks in.

### Clash

**3 · Owner preparing to sell:** Ha, nine boxes with questions in them. Lovely. Documentary director, I won't read nine questions. Give me the three that come first.

**2 · Exhibition designer:** Owner, the grid is those three, placed. Top right is first. You read one cell, not nine.

**4 · Daedalus:** Exhibition designer, it is a handsome room. But with no colour the eye has no door, and the owner hunts for the corner. Keep the red, and put your question in the row.

**1 · Documentary director:** Daedalus, we cut an interview once where the answer took 40 seconds to arrive and the audience left at 12. A grid gets about 5 seconds. Colour fits in 5 seconds. A question takes 8. Questions go in the table.

**2 · Exhibition designer:** Then I break a different rule. Rank the table by months to fix, longest first. Likelihood times impact tells the owner what hurts, and months tells them what to start Monday.

**4 · Daedalus:** The sale has two doors too, owner. Use your figures. Profit £600k. Open risks pull a buyer from 4x to 3.2x. Sell all now: £1.92m. Sell 70 percent now for £1.344m, keep 30, fix the risks over 24 months, sell the rest at 4x: £720k. Total £2.064m.

**3 · Owner preparing to sell:** Now run it on the year it all goes wrong. My big client walks.

**4 · Daedalus:** Profit falls 30 percent to £420k and the multiple stays at 3.2x. Your 30 percent fetches £403k. Total £1.747m against £1.92m clean. The kept share costs you £173k, about 9 percent. That door is narrower than it looked.

**1 · Documentary director:** Owner, the other bad case is the deal dying after the diligence bills are paid. Seller-side diligence runs £40k to £80k. AI reads your contracts and three years of bank exports first for about £300. Your accountant checks it in 6 hours, about £900. If the buyer pulls out, you are down £1,200, not £45k.

**3 · Owner preparing to sell:** Fine. But exhibition designer, rank by months and my 38 percent client drops to the bottom, because nobody fixes that in a year. That is the first thing they'll ask, and you'd put it last.

### Decision

The page lists the 12 risks buyers check in diligence, ranks the ones the owner ticks, places them on a 3×3 grid, and shows the months of fixes against the owner's sale date before any price appears.

Concept: What They Ask First

- Documentary director: 12 tickboxes, a 90-second target, two qualifying questions (revenue band, months to target sale), and a fix plan in months set against that date.
- Exhibition designer: each table row carries the buyer's question in quotes. A "months to fix" column sits beside the score.
- Owner preparing to sell: no price on screen until step 3. The profit field there is optional. The top three rows are labelled "Asked first."
- Daedalus: every row has a fix, an owner, and a month count. The grid toggles between "Now" and "After fixes." The sell-all and keep-30 paths sit side by side with the bad case.
- Exhibition designer lost the colourless grid, because a grid gets 5 seconds and colour reads in that time. Exhibition designer also lost the months-first ranking, because it would put customer concentration last. The table ranks by likelihood times impact, and months to fix breaks ties.
- Bad case: profit down 30 percent and a six-month slip. The keep-30 path ends £173k below the clean sale, so the page shows both paths and recommends neither. The AI pre-read holds: £1,200 at risk instead of £45k if the deal falls through.

### Build notes

1. Hard-code the 12 risks with default scores and question text. Examples: top customer over 25 percent of revenue (3,3), owner signs every quote (3,2), cash-basis books (2,3), lease ending within 24 months (2,2), key staff with no written contract (2,2). Score each row as likelihood × impact and sort it. Break ties by months to fix.
2. Write an empty state for every surface. Empty table: "No risks ticked. Start with three: top customer share, who signs quotes, how the books are kept." Empty grid cell: "Nothing here. Tick a risk above or move one with its sliders." Empty step 3: "Enter last year's profit to compare selling all now with keeping 30 percent."
3. Build the step 3 panel as two columns using the same inputs, each showing a base case and a bad case (profit −30 percent, six-month slip). Below them, add a line on the AI contract and bank pre-read: "about £300, reviewed and signed off by your accountant, about £900." End with a contact form that carries the revenue band and the months to sale.

**Guest:** Daedalus (myth; Greek myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-02
Season: 2026-10-07

1. Documentary director
   Method: Count words, clicks, and seconds, then reduce each.
   Stance: Plans how it reaches people.
   Temperament: Tells a story from the workshop instead of arguing.
2. Exhibition designer
   Method: Take the conventions of a genre and break exactly one.
   Stance: Pushes for a less expected result.
   Temperament: Treats every rule as a challenge.
3. Owner preparing to sell (buyer; outerhaven) [buyer] [new]
   Method: Pain: Has no idea what buyers will ask or pay. Walks when: It opens with a valuation that sounds too good. Opens up when: You explain what buyers will dig into before anyone talks price.
   Stance: Questions the brief.
   Temperament: Laughs at the problem first, then takes it apart.
4. Daedalus (myth; Greek myth) [guest]
   Method: Design the way out of whatever you build.
   Stance: Guards execution quality.
   Temperament: Praises an idea, then takes it apart.

Constraint: Every empty state says what to do next.
Task: Risk register: risks with likelihood and impact give a ranked table and a three-by-three heat grid.
```

Provider: claude. Model: claude-opus-5-5.
