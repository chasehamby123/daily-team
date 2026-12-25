# 2026-12-25: The Crossing Month

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-25: Radio producer · Creative coder · Retiring owner with no successor · Florence Nightingale" width="100%">

**Task:** Capacity planner: current volume, growth rate, and staff hours give the month the buyer's team runs out of capacity.

**Constraint:** No more than five inputs.

**Season:** 2026-10-07

**Decision:** The page takes five inputs and returns the month a retiring owner's team runs out of hours for paying work, under a one-date exit and under a twelve-month handover, with one sentence, one chart, and the month by which to make one hire.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Radio producer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Radio producer: The Sentence**\
I build it in the real file from hour one. No mock-up, no slides.\
Five boxes, one button, one sentence back: "At this rate your team runs out of hours in August 2027."\
That sentence has to survive being read aloud to nine people in a workshop. I timed it. Eleven seconds.\
Four boxes feed the model. The fifth tells us whether a call is worth making: years you've run it.\
I'd cut the chart unless it earns its place. I've counted twice and it costs a day.\
The result runs month by month, so the owner sees a problem with a calendar attached.

**2 · Creative coder: The Owner's Band**\
Grey first. One rising line for work. One flat line for the team's hours. Where they cross, a month.\
Then the one bold thing. The owner's own hours sit on top of the team line as a solid band in colour.\
Tick "after I step back" and the band goes. The crossing jumps forward.\
That jump is the page.\
No gradients, no icons. If it doesn't read in black and white, it doesn't ship.

**Retiring owner (buyer; outerhaven): Who Covers My Hours**\
I've had three letters this year from funds wanting to "partner." They went in the bin.\
What I want to know is simple. When I stop, does my team cope, and from when.\
Thirty-one years. Nine people. Two of them have been with me since the first van.\
Show me the month. Then show me what keeps the name on the door past it.\
If the first box asks for my turnover, I'm gone.\
Keep it under two minutes. I've got a job booked at seven.

**4 · Florence Nightingale: The Crossing Month**\
Before anything gets drawn: what is capacity. Paid hours, or hours spent on paying work.\
In a small firm those differ by about a fifth. Travel, quotes, the phone, redoing jobs.\
One chart. Months along the bottom, hours up the side, the crossing month marked by name.\
A second line on the same axes shows the admin hours handed back, the phone and the quotes.\
The chart should force one decision: start the handover before that month, not after it.

### Clash

**4 · Florence Nightingale:** Producer, you wrote "runs out of hours." Define it. If the staff box means paid hours, your month is wrong by a year.

**1 · Radio producer:** Then the box reads "hours your team spends on paying work each month." I measured it: that label fits one line at 320 pixels. I'm still not adding a sixth box for admin.

**2 · Creative coder:** You're cutting her second line, so I'm on her side. Admin is where AI gives time back: the after-hours calls, the booking, the first draft of a quote. Call it 80 of 1,040 hours. That goes beside the owner's band.

**Retiring owner (buyer; outerhaven):** That's one to you, coder. But two of my people run the phones and they're good at it. If the page says a machine replaces them, I close the tab.

**2 · Creative coder:** It replaces nobody. It takes the voicemails left at 7pm and drafts the quote. Your office manager checks and signs every price before it goes out. The hours stay with the team.

**1 · Radio producer:** Owner, here's the shortcut, same five inputs. The usual path: you sell and leave on one date. The other: you taper over twelve months and keep a share of profit while the team takes over. I'll run both on one screen.

**Retiring owner (buyer; outerhaven):** A share I understand. My old boss handed it to me that way. Point to you. But a share held by who. If the answer is a fund, I'm out, and you haven't said.

**4 · Florence Nightingale:** Coder, here's the bad case on your numbers. Work is 1,000 hours, growing 1% a month. Team 1,040, owner 160. With the owner in, they cross at month 18. Owner leaves on one date: month 4. At 2% growth that becomes month 9 with him and month 2 without. Taper plus 80 admin hours back holds to month 8 at 2%. Nothing holds past a year, so the page gives a hiring date. It cannot promise the team copes.

**Retiring owner (buyer; outerhaven):** Then say that. One hire by month 8 is something I can sign before I go. Score's level.

**2 · Creative coder:** Producer, the band stays in colour even with the hire line on the chart. I know you still want the chart gone.

### Decision

The page takes five inputs and returns the month a retiring owner's team runs out of hours for paying work, under a one-date exit and under a twelve-month handover, with one sentence, one chart, and the month by which to make one hire.

Concept: The Crossing Month

- Radio producer: the result sentence, the five-input limit, the "years you've run it" qualifier, and the two exit paths side by side.
- Creative coder: grey chart first, with the owner's hours as the one coloured band that drops out when "after I step back" is ticked.
- Retiring owner (buyer; outerhaven): the framing. The page says team, handover, and the name on the door. It asks no turnover question and never mentions funds. The share sits with the team or a named successor.
- Florence Nightingale: the definition of capacity as hours on paying work, the marked crossing month, and the second line showing 80 admin hours returned.
- Lost: the Radio producer lost the chart cut. Florence and the coder showed that the band dropping out is the decision itself. Florence lost the separate admin input. The 8% admin saving is a fixed assumption, stated under the chart, so the page stays at five boxes.
- Bad case: growth was doubled from 1% to 2% a month. Under the one-date exit the team runs short in month 2, or month 6 with the admin hours back. The handover holds to month 8. Neither path holds past twelve months, so the page drops "your team will cope" and gives a hire-by month instead. Volume halved to 500 hours: the team never runs short, and the page says so.

### Build notes

1. `index.html`, one file. Inputs: monthly work hours, monthly growth %, team hours on paying work, owner's hours per month, years you've run it. One `calc()` loops 60 months for both paths. The handover path tapers the owner's 160 hours to 0 by month 12 and adds 8% of team hours back.
2. Inline SVG chart, 640×320, greyscale. The owner's band is the only fill, `#1f5fa8`. Each path's crossing month is labelled in text on the axis, for example "Aug 2027". The "after I step back" checkbox removes the band and redraws.
3. Result block under the chart. One read-aloud sentence per path, the hire-by month, and a note that the office manager signs off quotes drafted by AI and the accountant signs off the figures before any handover terms. If the owner enters 20 or more years, a "talk about carrying it on" link appears.

**Guest:** Florence Nightingale (historical; died 1910). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-25
Season: 2026-10-07

1. Radio producer
   Method: Prototype in the final material.
   Stance: Cuts scope.
   Temperament: Measures twice and says so.
2. Creative coder
   Method: Make it work in black and white before adding color.
   Stance: Adds one bold element.
   Temperament: Sides with whoever is losing.
3. Retiring owner with no successor (buyer; outerhaven) [buyer] [new]
   Method: Pain: Wants out but fears for staff and the name on the door. Walks when: It sounds like private equity buying to strip and flip. Opens up when: You talk about carrying on what they built and keeping the team.
   Stance: Checks cost and time.
   Temperament: Keeps score of every point won and lost.
4. Florence Nightingale (historical; died 1910) [guest]
   Method: Turn the numbers into a picture that forces a decision.
   Stance: Speaks for the user.
   Temperament: Will not go on until a word is defined.

Constraint: No more than five inputs.
Task: Capacity planner: current volume, growth rate, and staff hours give the month the buyer's team runs out of capacity.
```

Provider: claude. Model: claude-opus-5-5.
