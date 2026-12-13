# 2026-12-14: The Dropped Stitch

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-14: Textile designer · Lighting designer · Corporate development head · Gulliver" width="100%">

**Task:** Missed opportunity counter: inbound volume, response time, and close rate give how many deals or bookings slip away each month.

**Constraint:** The user does exactly one thing on the page.

**Season:** 2026-10-07

**Decision:** The page takes one pasted line of pipeline numbers and shows how many fit targets went to another buyer each month and how that adds up against the board's acquisition target.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Textile designer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Textile designer: The Dropped Stitch**\
One dropped stitch does not stay one stitch. It runs down the whole panel.\
A slow reply to a teaser works the same way. The target signs someone else's NDA, and that gap stays in your year.\
I scaled it ten times smaller first: one teaser, one day late. It tells you nothing.\
Then ten times larger: ten years of late replies. That shows the rate.\
So the page counts per month and lets it run to the board's year-end.\
The user pastes one line of pipeline stats. The page shows the run.

**2 · Lighting designer: One Lamp**\
I don't trust the brief. "Response time" might be the wrong lamp.\
Picture a stage lit from twelve directions. Everything is lit and nothing reads.\
The page should have one number lit and everything else in shadow until asked for.\
That number: fit targets that went to another buyer this month.\
Do not show total deals or close rate. Only the fits.\
The rest sits in a dim panel underneath for anyone who wants it.

**Corporate development head (buyer; outerhaven): Fit-Weighted Leakage**\
My board wants three acquisitions by December. I've closed one.\
Every vendor shows me "deals lost." Half those deals I'd never touch. They don't fit our core.\
Count only the ones that fit our business and could have been integrated. Otherwise I close the tab.\
And tell me what the fix costs against what I'm losing.\
One paste. Numbers only. No target names leave my building.

**4 · Gulliver: The Waiting Room**\
I have stood where a man was a mountain, and where he was an insect. Nothing changed but the size.\
Do the same with your slow replies. Seat every fit company you missed in one waiting room.\
In a month it is a few chairs. Over ten years it is a hall the size of a town.\
Put the board's target of three beside that hall. Three chairs.\
Let the reader see the two sizes side by side and laugh, then stop laughing.

### Clash

**Corporate development head (buyer; outerhaven):** Textile designer, "paste one line" is your rule, so I'll test it. If that line has a target name in it, legal ends this in an hour. Make the page refuse anything except numbers, and parse it in the browser.

**1 · Textile designer:** Good, that's the right edge to finish. But numbers alone won't tell you which teasers fit. Our run is built on the fit share, so the line needs a fit count too, or we're back to counting deals you'd never touch.

**2 · Lighting designer:** On a tour once, the operator kept adding fill until the actors looked like paper. We cut it down to one side lamp, and then you could see faces. The fit count comes from AI reading each teaser against your core business. It takes under an hour, where an analyst takes 6. At 30 teasers that is 180 hours a month. First reply drops from 9 days to 2, and you sign off every score before an NDA goes out.

**Corporate development head (buyer; outerhaven):** I'll take the AI screen if my name is on the sign-off. The shortcut is on the other side. For a fit target I'd otherwise lose, take 20% now with an option on the rest within 24 months. Show that next to the usual 100% buy, with the same inputs and the bad case for both.

**4 · Gulliver:** Lighting designer, nobody is backing you on the brief, so I will. Some of these slow replies saved the house from bad marriages. The waiting room should also hold the misfits a slow reply kept out.

**Corporate development head (buyer; outerhaven):** My board reads that as an excuse for being slow. One credit line for avoided misfits and I've lost the room.

**1 · Textile designer:** Bad case, before we go bigger. Default: 30 teasers a month, 20% fit, so 6. About 4% of fits are gone per day of delay past day 2, so 9 days loses 28%. That is 1.7 fits a month, and at 12% close it comes to 2.4 deals a year. Halve the volume and halve the close rate and it drops to 0.84 fits a month and 0.6 deals a year. "Deals lost" does not hold. "Fit targets lost" still comes to 10 a year.

**2 · Lighting designer:** Then light only the fits. Gulliver is right that a slow reply also filters out misfits. The brief assumes speed is always good, and I still don't accept that.

**4 · Gulliver:** Then let the hall have two doors, the fits that walked out and the misfits that never came in. The board can count both.

**Corporate development head (buyer; outerhaven):** It gets one door. If the second one is there, I don't forward the page.

### Decision

The page takes one pasted line of pipeline numbers and shows how many fit targets went to another buyer each month and how that adds up against the board's acquisition target.

Concept: The Dropped Stitch

- Textile designer: the monthly run, carried to year-end and to 10 years, and the bad-case switch of the headline from deals to fit targets.
- Lighting designer: one lit number, fit targets lost per month, with close rate, volume, and deal range in a dim panel below. Also the AI screen costing: 180 analyst hours a month against under 30 AI hours, first reply from 9 days to 2.
- Corporate development head (buyer; outerhaven): numbers-only paste parsed in the browser, fit weighting, named sign-off on every AI fit score, and the 20% stake with a 24-month option shown beside the full buy.
- Gulliver: the waiting room graphic, with missed fits as chairs and the board's 3 chairs drawn at the same scale.
- Gulliver lost the second door for avoided misfits, because the buyer will not forward a page that reads as an excuse to the board. The Lighting designer's objection to the brief is noted and still open.
- Bad case: volume halved and close rate halved gives 0.6 deals a year, so "deals lost" fails. Fit targets lost holds at 0.84 a month, about 10 a year, so that is the headline. In the stake path, the loss on a failed integration is capped at 20% of price. In the full buy, the full price is at risk.

### Build notes

1. Build one textarea that accepts digits, %, and labels only, and strips any other words before parsing. Read inbound, fit count, median reply days, and close rate. If optional deal size and months of data are present, use them to show the call link only when deal size is at least $20M and the data covers at least 6 months.
2. Set the headline as one number in 72px: fit targets lost per month. Under it, place a 10-year chair grid next to 3 board-target chairs at the same scale. Put the base, bad case, and deal range in a collapsed panel.
3. Add a two-column table with the same inputs in each column: "Buy 100%" and "20% stake, 24-month option". Each column shows the base case, the bad case (volume halved, close rate halved, integration fails), and the AI screen saving of 150 analyst hours a month. Add the line "Fit scores reviewed and signed by your corp dev lead."

**Guest:** Gulliver (literary; Jonathan Swift, died 1745). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-14
Season: 2026-10-07

1. Textile designer
   Method: Try it ten times larger and ten times smaller.
   Stance: Plans how it reaches people.
   Temperament: Praises an idea, then takes it apart.
2. Lighting designer
   Method: Design for one sense alone.
   Stance: Questions the brief.
   Temperament: Tells a story from the workshop instead of arguing.
3. Corporate development head (buyer; outerhaven) [buyer] [new]
   Method: Pain: The board wants growth by acquisition this year. Walks when: It ignores how the target fits the core business. Opens up when: It speaks to fit and integration, not only price.
   Stance: Guards execution quality.
   Temperament: Treats every rule as a challenge.
4. Gulliver (literary; Jonathan Swift, died 1745) [guest]
   Method: Change the scale until something looks absurd.
   Stance: Pushes for a less expected result.
   Temperament: Sides with whoever is losing.

Constraint: The user does exactly one thing on the page.
Task: Missed opportunity counter: inbound volume, response time, and close rate give how many deals or bookings slip away each month.
```

Provider: claude. Model: claude-opus-5-5.
