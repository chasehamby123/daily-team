# 2026-12-17: Fit Before Fee

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-17: Beekeeper · Clockmaker · Founder raising a growth round · Ebenezer Scrooge" width="100%">

**Task:** Readiness scorecard: twelve yes-or-no questions give a score out of 100, the three weakest areas, and one next step for each.

**Constraint:** Every result names one next step the user can take.

**Season:** 2026-10-07

**Decision:** The page asks for round size and months spent raising, then takes twelve weighted yes-or-no answers and returns a score out of 100, three fund types that fit with reasons, the cost of the months already spent, the three weakest areas eac...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Beekeeper. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Beekeeper: The Cost of the Wrong Room**\
Twelve frames. Lift each one, yes or no, and see where the comb is thin.\
Pitching a fund is a frame you can slide back in. Taking its money is a queen you cannot replace this season.\
So the four permanent questions weigh double: lead fit, runway at signing, board terms, preference terms. The other eight weigh single.\
Two questions up top, before the twelve: round size, and months already raising.\
The bold part: the result multiplies months raising by estimated monthly burn and prints it in large type. That is the colony feeding a swarm that already left.\
This problem has run for months. The page says it in dollars.

**2 · Clockmaker: Twelve Tolerances**\
"Ready" is an adjective. Replace it.\
Runway 12 months or more. Net revenue retention 110% or more. 30 named funds that led your stage in 18 months.\
Six areas, two questions each.\
Weights sum to 100. Printed beside each question.\
Each weak area ends in one step with a date.

**Founder raising a growth round (buyer; outerhaven): Fit Before Fee**\
Last year I paid for a list of 40 funds. Eleven didn't do growth. Two hadn't written a check since 2023. Five months gone.\
Cut it to the twelve questions and the fit list. Nothing else.\
Before any email box, show me three fund types that fit my numbers, and why.\
If "retainer" shows up near the top, I'm gone.\
Two minutes. If it names one fund type I'd want in the room, I forward it to my CFO.

**4 · Ebenezer Scrooge: Three Ledgers**\
A ledger has three columns, and most men read only the middle one.\
First: what has the raising already eaten. The months, the salaries paid while the founder sat in other men's offices.\
Second: what it costs this week.\
Third: what it costs when the round slips half a year, as rounds do.\
I will argue the other side. Perhaps this founder is ready enough and only cursed with a bad list. The card must be allowed to say that.

### Clash

**4 · Ebenezer Scrooge:** Beekeeper, your burn figure is a guess in a good coat. Round size over twenty-four months is wrong by half for a lean firm.

**1 · Beekeeper:** It is labelled an estimate and the user can type over it. That makes it reversible. It stays, and it stays large.

**Founder raising a growth round (buyer; outerhaven):** Keep the number, fine. But the fit list goes above it. I've been sold fear before. Reasons first, then the dollars.

**2 · Clockmaker:** A fit list needs inputs. Stage, sector, ARR band. Three more fields.

**Founder raising a growth round (buyer; outerhaven):** Then pull them out of the twelve. "ARR above $10M, yes or no" already gives you the band. No new fields.

**2 · Clockmaker:** Agreed. Sector stays out. Fit by stage and check size only.

**1 · Beekeeper:** The shortcut goes on the result too. Retainer path next to success-only path, same round, same bad case, side by side.

**Founder raising a growth round (buyer; outerhaven):** Then put it below the fold, with success-only first. A retainer row anywhere near my score and I close the tab.

**4 · Ebenezer Scrooge:** I'll run it out. Take a $20M round that slips six months, with burn at $833k a month. The retainer founder is out $30k and $5.0M of burn with no money raised. The success-only founder is out $0 in fees and the same $5.0M. Your side, Beekeeper: 40 analyst hours of fund mapping at $150, which is $6,000 for nothing. With AI mapping and 4 hours of partner review, it is $600. The bold version holds only if the machine builds the list.

**2 · Clockmaker:** Show both rows or neither. Half a comparison is a lie.

### Decision

The page asks for round size and months spent raising, then takes twelve weighted yes-or-no answers and returns a score out of 100, three fund types that fit with reasons, the cost of the months already spent, the three weakest areas each with one dated next step, and a fee comparison placed below the fold.

Concept: Fit Before Fee

- Beekeeper: the two-question opener, double weight on the four permanent questions, and the months-times-burn figure in large type below the fit list.
- Clockmaker: every question carries a numeric threshold, six areas of two questions, weights printed beside each question, and a date on each next step.
- Founder raising a growth round (buyer; outerhaven): no email gate before the result, no added fields, and the fit list placed first. Each fund type shows stage, check size, and the reason it matches.
- Ebenezer Scrooge: the three-column cost block (spent, this week, six-month slip) and a "ready, wrong list" verdict when the score is 70 or higher and the fit area is the weakest.
- Lost: the Founder lost on hiding the retainer row. Clockmaker held that a one-sided comparison misleads, so both rows appear, success-only first, below the fold, and no fee appears above the fit list.
- Bad case: on a $20M round that slips six months, the founder pays $5.0M in burn on either path plus $30k on the retainer path. The publisher loses $600 of AI-assisted mapping instead of $6,000. The success-only path holds for both sides only with AI mapping, so it is offered only on rounds of $10M or more.

### Build notes

1. Weights: four permanent questions at 13 points each (lead fund wrote a growth check in the last 18 months; runway of 12 months or more at term sheet; board seats decided before outreach; liquidation preference capped at 1x). Eight questions at 6 points each. Total 100. Rank the three weakest areas by percent of the area maximum and break ties by weight. Each area gets one next step with a date, set as today plus 14 days.
2. Cost block: burn defaults to round size divided by 24 in an editable field labelled "estimate." Show three figures: months raising times burn, burn for one week, and burn for a six-month slip. Under them, a two-row table: success-only at 5% on close against a $30k retainer plus 4%, each shown on close and on no close for the entered round size.
3. Fit list: an AI pass maps funds by stage and check size from the round-size answer and the ARR question, and returns three fund types with one-line reasons. A footer names the partner who reviews any list before it is sent. The only call to action is "Get the 30 named funds," placed after the fit list, with no fee stated.

**Guest:** Ebenezer Scrooge (literary; Charles Dickens, died 1870). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-17
Season: 2026-10-07

1. Beekeeper
   Method: Sort each decision into reversible and permanent, and slow down only on the permanent ones.
   Stance: Adds one bold element.
   Temperament: Gets louder the more sure they are.
2. Clockmaker
   Method: Replace every adjective in the brief with a measurable target.
   Stance: Speaks for the user.
   Temperament: Speaks rarely, and only in short verdicts.
3. Founder raising a growth round (buyer; outerhaven) [buyer] [new]
   Method: Pain: Burns months on investors who never fit. Walks when: Someone wants a fee up front just to make intros. Opens up when: You show which investors fit and why before asking for anything.
   Stance: Cuts scope.
   Temperament: Concedes small points to win the big one.
4. Ebenezer Scrooge (literary; Charles Dickens, died 1870) [guest]
   Method: Weigh what a choice costs in the past, present, and future.
   Stance: Checks cost and time.
   Temperament: Argues the opposite side to test an idea.

Constraint: Every result names one next step the user can take.
Task: Readiness scorecard: twelve yes-or-no questions give a score out of 100, the three weakest areas, and one next step for each.
```

Provider: claude. Model: claude-opus-5-5.
