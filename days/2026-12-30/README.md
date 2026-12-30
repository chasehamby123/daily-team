# 2026-12-30: The Capital Route

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-30: Urban planner · Clockmaker · Real estate developer · Katsushika Hokusai" width="100%">

**Task:** Process cost breakdown: each step of a workflow with time and wage gives the cost per case and the most expensive step.

**Constraint:** Every number shows its unit.

**Season:** 2026-10-07

**Decision:** The page takes a developer's raise step by step in hours and hourly rates and returns the cost per raise attempt, the costliest step, and carry in $ per week until the window closes, with the usual advisor path and an AI-assisted success...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Urban planner. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Urban planner: The Capital Route**\
Ha. A rule that every number carries its unit sounds like a filing cabinet. I'm keeping it, because it's the rule I like least.\
The page treats a raise like a route with stops: pro forma rebuild, appraisal, lender Q&A, term sheet review, investor calls.\
Each stop shows hours, an hourly rate, and dollars.\
At the end of the route: cost per raise attempt, the costliest stop, and carry in $ per week until the window closes.\
Two questions only: equity gap in $, and weeks since you started raising.\
Both tell us whether this is a 26-week problem worth a call.

**2 · Clockmaker: Escapement**\
No sample "Project X". Use a real-shaped deal: a 48-unit mid-rise, a $14,200,000 stack, and an $8,000,000 equity gap.\
Fill in actual hours. Analyst at $85/h. Developer at $250/h. Counsel at $650/h.\
Then the unexpected line: add up the developer's own hours across every stop.\
55 h at $250/h is $13,750. That is more than legal.\
The quietest person on this deal is the analyst who rebuilt the pro forma 6 times. Her 22 h go on the page too.

**Real Estate Developer (buyer; outerhaven): Stack and Clock**\
My rate lock runs out in 18 weeks. That's the whole brief.\
Show me the stack in dollars, each step in hours and dollars, and one line: what each week late costs me.\
The last advisor sent me a deck that said "attractive returns" and gave no numbers. Closed it in 30 seconds.\
Land loan is $6,000,000 at 9.5% per year. Call it $11,000 per week of carry.\
If the page shows me that, I'll give it 2 minutes. If it shows me a timeline with no dates, I'm gone.

**4 · Katsushika Hokusai: Same Raise, Four Seats**\
My working method was to draw one subject from many positions until its shape held.\
Here the subject is one raise. Show it from the developer's seat, the lender's, the equity partner's, and the contractor's.\
The brief says "cost per case", and nobody has said what a case is: one attempt, or one close.\
That needs to be settled before lunch.

### Clash

**1 · Urban planner:** Ha, Developer, the unit rule is going to save us. "$11,000 per week" reads as money, and "11k" reads as a guess. Which line on this page makes you forward it to your partner?

**3 · Real Estate Developer:** Carry per week next to weeks left on the lock: $11,000 per week against 18 weeks. That's one point for you. Put the step hours under it, though, not on top, or you lose that point.

**2 · Clockmaker:** Developer, the hours you want at the bottom are where you show up. Your 55 h at $250/h comes to $13,750, and legal comes to $11,700. You're the costliest step. Your analyst could have told you that after her 6th rebuild if anyone had asked her.

**4 · Katsushika Hokusai:** Clockmaker, it only adds up that way if a case is one attempt. If a case is one close, a failed attempt counts twice. Let's decide it now: a case is one attempt.

**3 · Real Estate Developer:** Agreed, one attempt. 2 of my last 3 raises died at credit committee, so attempts are what I pay for. Hokusai, I'm not reading a lender panel and a contractor panel. Show me one view: mine.

**2 · Clockmaker:** Urban planner, here is where AI cuts hours. It rebuilds the pro forma from the GC budget, which takes 22 h down to 3 h. It does the first pass on term sheets, which takes 18 h down to 6 h, and outside counsel still signs. A data room answers lender Q&A, which takes 30 h down to 12 h. That brings each attempt from $34,320 to $20,405.

**1 · Urban planner:** Then the shortcut goes next to the usual path, with the same inputs. Path A is a $25,000 retainer plus 1.0% at close, which is $80,000. Path B has no retainer and pays 1.5% at close, which is $120,000, only if the deal funds. Developer, run the bad case on both.

**3 · Real Estate Developer:** Bad case: 3 attempts, 2 fail, window slips 26 weeks. Path A pays $25,000 plus 3 × $34,320, so $127,960 before close. Path B pays 3 × $20,405, so $61,215. Both pay 26 × $11,000 = $286,000 in carry. Path B holds on fees. Carry doesn't care which path you picked, so don't promise me 8 weeks.

**4 · Katsushika Hokusai:** Developer, you lost 2 of 3 raises in the lender's seat and you still refuse to look from it. Put that view behind one click. I'm not dropping this point.

### Decision

The page takes a developer's raise step by step in hours and hourly rates and returns the cost per raise attempt, the costliest step, and carry in $ per week until the window closes, with the usual advisor path and an AI-assisted success-fee path side by side.

Concept: The Capital Route

- Urban planner: the route of 5 stops, the two intake questions (equity gap in $, weeks raising), and the Path A and Path B comparison.
- Clockmaker: the 48-unit worked example with real hours and rates, the developer's own 55 h as a separate line, and the AI hour cuts.
- Real Estate Developer: carry at $11,000 per week against 18 weeks on the rate lock as the headline, with step hours below it.
- Katsushika Hokusai: the definition of a case as one attempt, and a single "lender's view" toggle that shows which steps credit committee rejects.
- Lost: Hokusai lost the four-panel layout because the developer will read one view in 2 minutes and not four. The Developer lost the call to hide his own hours, because at $13,750 they beat legal at $11,700, and leaving them out would make the page vague.
- Bad case: 3 attempts with 2 failures and a 26-week slip. Path B costs $61,215 in fees against $127,960 for Path A. Both carry $286,000. The page holds on fees. The "close in 8 weeks" claim was cut, and the page shows carry per week of slip in its place.

### Build notes

1. Prefill the 5 steps with the worked example (pro forma 22 h × $85/h, lender Q&A 30 h × $250/h, term sheet review 18 h × $650/h, appraisal and reports 40 h × $175/h, investor calls 25 h × $250/h). Every input field gets a fixed unit suffix: h, $/h, $, weeks.
2. Put the result block at the top in this order: carry in $ per week × weeks left, cost per attempt in $, costliest step highlighted, and the developer's own hours in h and $. Below it, a two-column Path A and Path B table that reruns at 1 attempt, 3 attempts, and a 26-week slip.
3. Mark each AI-reduced step with the hours before and after. Add a note on the term sheet and pro forma steps that names the reviewer who signs off: outside counsel for term sheets, the developer's CFO for the pro forma. End the page with the two intake questions and a call request button.

**Guest:** Katsushika Hokusai (historical; died 1849). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-30
Season: 2026-10-07

1. Urban planner
   Method: Choose the constraint you like least and keep it.
   Stance: Plans how it reaches people.
   Temperament: Laughs at the problem first, then takes it apart.
2. Clockmaker
   Method: Use real content only, no placeholders.
   Stance: Pushes for a less expected result.
   Temperament: Insists on hearing from the quietest person.
3. Real estate developer (buyer; outerhaven) [buyer] [new]
   Method: Pain: Needs project capital before the window closes. Walks when: The numbers are vague or the timeline slips. Opens up when: The capital stack and timeline are laid out in plain numbers.
   Stance: Guards execution quality.
   Temperament: Keeps score of every point won and lost.
4. Katsushika Hokusai (historical; died 1849) [guest]
   Method: Show the same subject from many viewpoints.
   Stance: Questions the brief.
   Temperament: Wants everything decided before lunch.

Constraint: Every number shows its unit.
Task: Process cost breakdown: each step of a workflow with time and wage gives the cost per case and the most expensive step.
```

Provider: claude. Model: claude-opus-5-5.
