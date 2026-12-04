# 2026-12-04: Cost Per Seller Who Stays

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-04: Brand strategist · Weaver · Roll-up operator · The Outsider" width="100%">

**Task:** Hire or automate calculator: a role's salary, ramp time, and workload against a tool's cost give the cheaper path at 6, 12, and 24 months.

**Constraint:** Has a dark mode that follows the system setting.

**Season:** 2026-10-07

**Decision:** The page compares three ways to source add-ons over 6, 12, and 24 months and divides each path's full cost, integration included, by the number of sellers still in place at month 24.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Brand strategist. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Brand strategist: The Fourteenth Add-On**\
The page is for one person. She runs a home-services roll-up, 13 add-ons in four years, and spends Tuesday and Thursday on broker calls.\
The brief says hire or automate. That is the wrong first question.\
Her real question is whether the next seller stays for 24 months after close.\
The page opens with two inputs: add-ons she wants to close a year, and how long she has sourced through brokers alone.\
The result shows a cost that runs for two years. A one-time saving is the wrong result.

**2 · Weaver: Bare Warp**\
Everyone assumes the page ends on a verdict banner that says "Automate" in green. I'd cut it.\
Three columns, 6, 12, 24 months. Hire row, tool row, the gap in dollars. She reads the gap and decides.\
A banner is a knot on the front of the cloth. It looks finished and hides where the thread broke.\
Dark mode follows the system. Contrast holds at 4.5 to 1 in both themes, so the numbers stay readable at 11 p.m.\
Every row adds up. If a total is off by a dollar, she stops trusting the rest.

**Roll-up operator (buyer; outerhaven): Stay or Go**\
I take forty broker calls a month. Most are owners who want a check and a flight to Florida.\
I don't need a sourcing calculator. I need one that knows an owner leaving in month four costs me the customer list.\
Put integration cost in. Put the owner flag in. Then I'd forward it to my deal partner.\
Last vendor showed me "deal velocity." Never asked who runs the shop after close.

**4 · The Outsider: Cost Per Seller Who Stays**\
I opened three of these calculators from other sites. All three end on the same thing, salary against subscription.\
None of them counts what happens after the deal closes.\
Someone new to this sees a strange number missing: what it costs to find one seller who is still there in two years.\
Make that the bottom line. Divide everything by sellers who stay.

### Clash

**2 · Weaver:** Brand strategist, the fourteenth add-on is a story. The page has to work for someone who never reads the headline. Strip it to the grid.

**1 · Brand strategist:** The grid tells her nothing about why. Without the person, it's a spreadsheet. She has six spreadsheets. She needs the one that answers her question.

**3 · Roll-up operator:** Both of you, stop. Show me the owner column or I'm gone. Hire a sourcing associate, $95k, four months to ramp. Fine. Does that person ask the seller if they're staying—

**4 · The Outsider:** I checked. Broker teasers from 22 listings. 14 say "owner flexible on transition." That phrase means nothing. An AI pass over first-call transcripts can tag stay, exit, or unclear, and attach the quote it relied on.

**3 · Roll-up operator:** Then the tool row gets the AI read. $1,800 a month. I review the tags myself, Friday morning, signed off before anything goes to QoE.

**2 · Weaver:** Taking the other side: if the tool tags owners, the hire row looks dumb. An associate on $60k base plus 1% of enterprise value at close keeps the upside on the human side. Put that row next to the tool.

**1 · Brand strategist:** Yes. Three rows. Full salary, base plus share, tool with AI tags. Same inputs. Same bad case under all three.

**4 · The Outsider:** Bad case, then. Broker flow halves, 40 calls to 20. First close slips six months. One owner leaves at month four. Full hire at 12 months: $123.5k loaded, zero closes. Base plus share: $78k, zero closes. Tool: $21.6k plus 4 review hours a week. Tool still holds. Base plus share costs $45k less than full hire.

**3 · Roll-up operator:** And the owner who leaves. That's $180k in integration plus lost accounts. Put that on the page or the numbers are fake.

**2 · Weaver:** It goes in as one row. The verdict banner stays out. I still say she reads the gap herself, and the Brand strategist still wants a headline that tells her.

### Decision

The page compares three ways to source add-ons over 6, 12, and 24 months and divides each path's full cost, integration included, by the number of sellers still in place at month 24.

Concept: Cost Per Seller Who Stays

- Brand strategist: the two opening questions, add-ons per year and months spent sourcing through brokers only, plus a one-line headline naming the operator's Tuesday.
- Weaver: three columns, no verdict banner, system-following dark mode at 4.5 to 1 contrast, totals that reconcile to the dollar.
- Roll-up operator: an integration cost input, an owner-departure row at $180k default, and an owner-intent column with the source quote shown.
- The Outsider: the bottom line, cost per seller who stays, and the AI read of teasers and call transcripts, reviewed and signed off by the operator before QoE.
- The Weaver lost the argument to remove the headline. The headline gives the grid a reason to exist. The Weaver's objection to any verdict wording remains open, so the headline states the question and never the answer.
- Bad case: broker flow at 20 calls a month, first close at month 12, one seller out at month 4. At 12 months, full hire costs $123.5k, base plus share costs $78k, and the tool costs $21.6k plus 208 review hours. The page holds, and it shows all three bad-case numbers next to the base case.

### Build notes

1. Write one `index.html` with three result columns (6, 12, 24 months) and three path rows. Put color tokens in CSS custom properties and switch them with `@media (prefers-color-scheme: dark)`. Check contrast in both themes.
2. Add a "Bad case" toggle that sets broker calls to 50 percent, delays the first close by 6 months, and removes one seller at month 4. Recompute cost per seller who stays for every row in one function. Test that the row totals equal the column totals.
3. Add an owner-intent panel with fields for each teaser or transcript excerpt. Show the AI tag (stay, exit, unclear) beside the quoted sentence. Require a reviewer name and date before the tag counts toward the totals.

**Guest:** The Outsider (archetype; archetype). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-04
Season: 2026-10-07

1. Brand strategist
   Method: Name the audience as one specific person.
   Stance: Questions the brief.
   Temperament: Gets louder the more sure they are.
2. Weaver
   Method: Remove the feature everyone assumes is required.
   Stance: Guards execution quality.
   Temperament: Argues the opposite side to test an idea.
3. Roll-up operator (buyer; outerhaven) [buyer] [new]
   Method: Pain: Finds add-on targets one broker call at a time. Walks when: It ignores integration cost and whether owners stay. Opens up when: It shows which owners want to stay on and which want out.
   Stance: Plans how it reaches people.
   Temperament: Impatient; cuts people off mid-sentence.
4. The Outsider (archetype; archetype) [guest]
   Method: Use it like someone who has never seen one.
   Stance: Pushes for a less expected result.
   Temperament: Hoards evidence before saying anything.

Constraint: Has a dark mode that follows the system setting.
Task: Hire or automate calculator: a role's salary, ramp time, and workload against a tool's cost give the cheaper path at 6, 12, and 24 months.
```

Provider: claude. Model: claude-opus-5-5.
