# 2026-12-11: Dry Fit

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-11: Furniture maker · Stand-up comedian · Fund manager raising capital · The Trickster" width="100%">

**Task:** Meeting prep sheet: the buyer's goal and limits give a one-page agenda and a list of numbers to bring.

**Constraint:** Learnable in 30 seconds.

**Season:** 2026-10-07

**Decision:** The page takes a fund target, a minimum cheque, and an investor name, tests the investor's last five cheques against the minimum, and only then gives a four-line agenda and six numbers to bring.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Furniture maker. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Furniture maker: Dry Fit**\
I sat with a placement head who hates prep sheets. Her words: "Forty of them, all agenda, no filter."\
So you dry-fit before you glue. Two checks come before anything else: their cheque against your minimum, and their record in your strategy over three years.\
Fail either, and the page says send the deck and keep the afternoon.\
Pass both, and you get the agenda and the numbers.\
One page. The joints show before the finish goes on.

**2 · Stand-up comedian: Three Boxes**\
Three inputs. Thirty seconds.\
Agenda, four lines. Numbers, five.\
Anything else is a second page.

**3 · Fund manager raising capital: The Cheque Line**\
Fund II. €250m target, €10m minimum. Last raise: 140 first meetings, 22 commitments.\
Picture a horizontal bar. A red line at €10m. The investor's last five cheques plotted as dots.\
If the dots sit under the line, I don't care how warm the coffee was.\
Bold element: across the top, the partner hours I have already burned below that line, priced at €400 an hour.\
Then show me the agenda.

**4 · The Trickster: Ask at Minute Five**\
Every prep sheet saves the ask for minute forty. Break it.\
The agenda opens with the ask: amount, close date, minimum.\
If the room goes cold, you have fifty-five minutes back.\
A sixty-minute meeting with two partners, travel, and prep costs six hours.\
Show me one meeting where the late ask changed the answer. Then I'll listen.

### Clash

**4 · The Trickster:** Fund manager, show me. Take one investor from your last list and run it through the filter.

**3 · Fund manager raising capital:** Swiss family office. Said "around €15m." Last three cheques were €3m, €4m, €2m. Six meetings, two partners, 31 hours, €12,400. The filter kills it at line one. That figure goes at the top.

**2 · Stand-up comedian:** Priced hours stay. Agenda stops at four lines.

**1 · Furniture maker:** Comedian, take the four lines. The numbers list goes to six. The man I interviewed lost a first close because nobody brought the fee offset figure.

**4 · The Trickster:** Furniture maker, cost check. Who finds the five past cheques? A partner reading pension board minutes spends an hour on each investor.

**1 · Furniture maker:** Trickster, the user pastes the investor's name. AI reads the public filings and minutes and pulls the last five commitments in about ten minutes. The head of IR signs off before the sheet goes out. That saves 50 minutes on each of 140 investors, 117 hours per raise.

**3 · Fund manager raising capital:** Furniture maker, add the anchor row. Usual path: 140 meetings. Shortcut: one anchor at €50m for 10% of the GP's carry. Same inputs, side by side, with the bad case shown for each.

**2 · Stand-up comedian:** Second page. Cut it.

**4 · The Trickster:** Fund manager, here is the bad case. Conversion halves from 16% to 8%, giving 11 commitments at €11m, so €121m against €250m. The close slips six months, which is €2.5m of fees at 2%. The filter still removes about 60% of meetings, roughly 500 partner hours. If the anchor walks at month four, you lose four months and owe nothing. If it stays, the 10% of carry costs about €5m at 2x gross. Both paths hold. So put the ask at minute five.

**3 · Fund manager raising capital:** Trickster, the numbers hold. The ask does not move. An LP who hears the amount in minute five hears a seller, and that one left my last fund at €20m.

### Decision

The page takes a fund target, a minimum cheque, and an investor name, tests the investor's last five cheques against the minimum, and only then gives a four-line agenda and six numbers to bring.

Concept: Dry Fit

- Furniture maker: the two-check filter runs before the agenda, and the "send the deck instead" result appears when the investor fails it.
- Stand-up comedian: three inputs, a four-line agenda, and a test that the page can be learned in 30 seconds.
- Fund manager raising capital: the Cheque Line bar, the priced hours across the top, and the anchor row next to the usual path.
- The Trickster: the agenda opens with the investor's own constraints, checked against the minimum, before the pitch. The bad case runs under every result.
- The comedian lost on the anchor row, because the shortcut has to appear next to the usual path. It stays as one row of six figures on the same page. The Trickster's ask at minute five stays out, because the buyer has lost a €20m LP to that move. That point is still disputed.
- Bad case: conversion halved to 8%, close slipped six months, anchor walks at month four. The filter still saves about 500 partner hours. Neither path costs more than the usual raise. The page holds.

### Build notes

1. Build three inputs: fund target, minimum cheque, investor name. The two qualifying questions sit under them: months into the raise and hours spent so far. Combine them into one line: "At this rate, the next 9 months cost X partner hours below your line."
2. Wire the investor name to an AI lookup of public commitment records that returns the last five cheques with source links. Show an "IR sign-off" field. The print button stays disabled until that field is filled.
3. Lay out one A4 HTML page. The Cheque Line bar goes at the top, the four-line agenda and six numbers go in the middle, and the usual-path and anchor rows go at the bottom with base case and bad case columns. Time a first-time user, and cut any element that pushes the time past 30 seconds.

**Guest:** The Trickster (archetype; archetype). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-11
Season: 2026-10-07

1. Furniture maker
   Method: Interview someone who dislikes the category.
   Stance: Speaks for the user.
   Temperament: Concedes small points to win the big one.
2. Stand-up comedian
   Method: Count words, clicks, and seconds, then reduce each.
   Stance: Cuts scope.
   Temperament: Speaks rarely, and only in short verdicts.
3. Fund manager raising capital (buyer; outerhaven) [buyer] [new]
   Method: Pain: Spends the raise on investors who will never commit. Walks when: It wastes partner time on people who will not write a cheque. Opens up when: Investors are filtered by cheque size and track record first.
   Stance: Adds one bold element.
   Temperament: Answers questions with sketches and numbers.
4. The Trickster (archetype; archetype) [guest]
   Method: Break one rule to see if it was ever needed.
   Stance: Checks cost and time.
   Temperament: Asks for a demonstration before any opinion.

Constraint: Learnable in 30 seconds.
Task: Meeting prep sheet: the buyer's goal and limits give a one-page agenda and a list of numbers to bring.
```

Provider: claude. Model: claude-opus-5-5.
