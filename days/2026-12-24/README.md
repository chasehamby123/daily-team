# 2026-12-24: The Six O'Clock Cue Sheet

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-24: Lighting designer · Bookbinder · Home services owner · Janus" width="100%">

**Task:** Before-and-after map: today's process as a list of steps becomes a side-by-side view marking the steps that could be removed or automated.

**Constraint:** All text at 18 px or larger.

**Season:** 2026-10-07

**Decision:** The page takes two numbers from a home services owner, shows his after-hours call steps today next to the same steps with three removed and four answered for him, and totals what last month's missed calls cost him, monthly and over a year.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Lighting designer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Lighting designer: The Cue Sheet**\
Five assumptions in this brief. I check each one before I hang a single lamp.\
One, the calls come after hours. Two, nobody picks up. Three, those callers book someone else. Four, the owner knows what a job is worth. Five, he changes nothing that takes longer than a cue change.\
Left column is today's cue sheet: nine steps from ring to booked job. Right column is the same nine, three struck out, four marked "answered for you."\
Two inputs only: missed after-hours calls last month, average job value. The total sits under the columns at 48 px.\
Every label 18 px or larger. If it does not read from the back row, it gets cut.

**2 · Bookbinder: Signatures**\
Every step is a change of state. Phone rings. Phone rings out. Voicemail light. Kitchen light on at 6am. Callback. No answer. Gone.\
I would lay each one as a leaf. "Before" on the left page, "after" on the facing page.\
Where a step goes away, the right page stays blank, and the dollar figure sits in the gutter.\
The odd part: you turn the leaves with the arrow keys, the way the call moves through the night.\
Or no turning. One long spread. I am keeping both until someone shoots one down.

**3 · Home services owner: Last Month's Phone**\
Show me last month. My calls, not a demo.\
I put in how many after-hours calls I missed and what a job runs me, say $340 for a water heater callout, and it tells me what walked.\
Left side is what I do now. Voicemail, check it at six, call back at seven, and they've already got another truck in the driveway.\
Right side is the same list with the dead steps crossed out.\
It has to say right there: works on the phone you already have. Forward it after 6pm. Done.\
If I can't draw it on a napkin for my wife, I'm not signing anything.

**4 · Janus: The Doorway at Six**\
A good brief. It knows where the door is: the hour the shop closes.\
It only looks one way, though. It watches the call that comes in after six and forgets the customer who called before.\
I would split the page at the threshold itself. Behind the door, the day's steps. Ahead of it, the night's.\
Then the question the brief skips: how many of those lost callers had used you before. A lost stranger is one job. A lost regular is years of jobs.\
Mark each step by which face sees it: the owner looking back, or the customer looking ahead.

### Clash

**4 · Janus:** Lighting designer, your cue sheet is clean. Nine steps, three struck, two inputs. But you take one month and multiply by twelve. That counts every caller as a stranger, and the regular who stops calling costs more than that.

**1 · Lighting designer:** Then that is assumption six, and two inputs cannot check it. A third question costs us the owner before he scrolls. We keep two.

**3 · Home services owner:** He's got a point, though, Janus. Half my water heater people are repeat. But I don't know that number. Ask me and I'll guess, and then I won't trust the total.

**2 · Bookbinder:** So don't ask, show it. On the struck callback step, the facing page says "and next time, they call someone else first." No number, just the turn of the page. No, wait. A page with no number is a page he skips. Give it a number, as a range.

**1 · Lighting designer:** A range is two numbers and twice the argument. One figure, low assumption, labelled as an assumption. And Bookbinder, one spread, no arrow keys. It gets read on a phone in a truck cab.

**3 · Home services owner:** What's it cost me? The last answering service charged $280 a month and booked a guy on Christmas Eve at a house forty minutes past my area.

**4 · Janus:** Two doors, then, with the same inputs. A flat $199 a month, or $25 per job that actually books. Twelve missed calls, 60% booked, $340 a job: $2,448 back. Flat nets $2,249. Per job nets $2,268. In a dead month, per job costs nothing.

**2 · Bookbinder:** And the four automated steps are one thing: the first call gets answered. It asks the problem, the address, and the zip code, books only into slots he left open, and texts him the summary. No price gets quoted until he confirms it himself. His 6am voicemail session, twenty minutes a day, comes off the left page entirely.

**1 · Lighting designer:** Bad case. Calls halve to six, booking drops to 40%. That is 2.4 jobs, $816 back. Flat nets $617. Per job nets $756. Both hold, so the page stays as pitched. It shows both fee options next to each other, and the zip code check answers the Christmas Eve booking.

**4 · Janus:** I accept the low figure for the regulars. I do not accept it as the whole loss, and the page should say plainly that it is the floor.

### Decision

The page takes two numbers from a home services owner, shows his after-hours call steps today next to the same steps with three removed and four answered for him, and totals what last month's missed calls cost him, monthly and over a year.

Concept: The Six O'Clock Cue Sheet

- Lighting designer: two inputs, the side-by-side columns, the 48 px total, the 18 px floor on every label, and the assumptions listed under the total.
- Bookbinder: one spread split at a 6pm line, removed steps shown as blank cells with their dollar cost in the gap, and the line "next time, they call someone else first."
- Home services owner: his own month as the input, "works on the phone you already have, forward it after 6pm" as the first line on the right column, and a layout simple enough to sketch by hand.
- Janus: the 6pm threshold as the dividing line, the flat-versus-per-job comparison, and the repeat-customer figure set at a low 25% and labelled "the floor."
- Lost: Bookbinder lost the arrow-key leaves and the range, because the page is read one-handed on a phone. Janus lost a third input for repeat customers, because a third question costs the owner's two minutes and he admits he would only guess.
- Bad case: calls halved to six a month and booking cut to 40%. The page still shows $617 net on the flat fee and $756 net per job. Both options hold, and the per-job option costs $0 in a month with no bookings.

### Build notes

1. Build two number fields in 24 px type with defaults of 12 and $340. Show the monthly total, the yearly total, and the "floor" repeat-customer line under both columns. Nothing on the page is smaller than 18 px, footnotes included.
2. Lay out the nine "before" steps and the nine "after" steps in two columns split by a 6pm rule. Mark "removed" steps with a struck label and a blank cell. Mark "answered for you" steps with a solid tag. Step 9, "you confirm price and time," is the one step a named person does.
3. Place the flat $199 option and the $25-per-booked-job option side by side, using the same two inputs. Show a "bad case" switch that halves calls and drops booking to 40%. Each result displays its net figure.

**Guest:** Janus (myth; Roman myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-24
Season: 2026-10-07

1. Lighting designer
   Method: List the assumptions in the brief and check each one.
   Stance: Guards execution quality.
   Temperament: Wants everything decided before lunch.
2. Bookbinder
   Method: Storyboard every change of state.
   Stance: Pushes for a less expected result.
   Temperament: Changes their mind out loud, mid-argument.
3. Home services owner (buyer; voxxy) [buyer] [new]
   Method: Pain: Misses jobs because nobody answers after hours. Walks when: Setup takes more than ten minutes or needs new software. Opens up when: It counts the jobs they lost last month in money.
   Stance: Plans how it reaches people.
   Temperament: Will not accept a plan they cannot draw.
4. Janus (myth; Roman myth) [guest]
   Method: Look back and forward at every threshold.
   Stance: Questions the brief.
   Temperament: Praises an idea, then takes it apart.

Constraint: All text at 18 px or larger.
Task: Before-and-after map: today's process as a list of steps becomes a side-by-side view marking the steps that could be removed or automated.
```

Provider: claude. Model: claude-opus-5-5.
