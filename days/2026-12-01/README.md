# 2026-12-01: Close Before the Clock

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-01: Sign painter · Creative coder · Independent sponsor · Penelope" width="100%">

**Task:** Follow-up cadence planner: a lead source and deal size give a dated sequence of follow-up touches, printable.

**Constraint:** Every result appears in a full sentence as well as a number.

**Season:** 2026-10-07

**Decision:** The page takes an investor's lead source, the equity still needed, and the exclusivity end date, and prints a dated list of follow-up touches for two paths, the usual raise and one anchor partner, with the dollar gap each path leaves at ...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Sign painter. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Sign painter: The Blank Wall First**\
I start with the empty sheet. With nothing entered, it reads: "No dates yet. Your exclusivity clock is running anyway."\
Error state: a touch lands on a Sunday or after exclusivity ends. It turns red and gives the reason in one sentence.\
Printed, it has to read from across a desk. Dates at 18pt. Names at 11pt. One column.\
Three inputs: where the investor came from, equity still needed, exclusivity end date.\
Every touch gets a sentence: "Touch 4 of 7 is a call on March 12, 21 days before exclusivity ends."\
Score so far: the user writes 0 words before the sheet works.

**2 · Creative coder: Ten Checks or One**\
I ran it at $800k of equity and at $80M. At the small end, seven touches is noise. At the big end, seven touches is rude. An institution wants the data room by touch 3.\
So deal size changes the shape of the cadence, and the count follows from it.\
Bold element: one horizontal bar from today to exclusivity end. Every touch is a tick. The money you won't reach is shaded.\
Landscape print.\
Penelope hasn't spoken yet. I want her cut before mine.

**Independent sponsor (buyer; outerhaven): Close Before the Clock**\
Signed LOI. 90 days exclusive. $6M of $9M equity in hand.\
The last two firms that called me wanted to "run the process." That means my deal with their name on it.\
I want dates I can put in my calendar on Monday. I want to know how many people I have to reach to find $3M.\
Don't call me a broker. Don't call it deal flow.\
If I can't draw it on a napkin, I won't use it.

**Penelope (myth; Greek myth): The Thread That Comes Out**\
I wove by day and unpicked by night. The cloth was real work, and the waiting was real work too.\
A cadence that runs straight at the deadline snaps on the last day.\
Put one thread in that can come out. Touch 6 goes to the seller: thirty more days, with soft circles as proof.\
Seven touches. Cut the other seven.\
Anything not ready goes back on the loom with a date on it.

### Clash

**3 · Independent sponsor:** Coder, the bar is decoration. I need a list of dates I can paste into Outlook.

**2 · Creative coder:** Sponsor, the list is there too. The bar shows the shaded gap: at an 18% reply rate you are $1.1M short on day 90. A list never shows you that.

**4 · Penelope:** Coder, he is the one losing this, so I stand with him. The list goes first. The bar sits under it, smaller.

**1 · Sign painter:** Penelope, I'll give you that point. It's 1 to you, 1 to the coder for the gap. But a shaded gradient prints as grey mud on an office laser. Solid black ticks, one hatch pattern for the gap.

**4 · Penelope:** Painter, now the seller thread. Day 55. Nobody plans to ask for time, so they ask on day 89 with empty hands.

**3 · Independent sponsor:** Penelope, I asked a seller for an extension at day 60 once. He heard "no money" and called the next buyer that afternoon. That does not go on a printed sheet.

**2 · Creative coder:** Sponsor, a cost point for you. AI drafts all seven touches per investor from your teaser, which takes 6 minutes instead of 40. Across 45 investors that's 25 hours back. If the deal dies on day 70, you didn't spend those 25 hours. You read and sign every message before it goes out.

**3 · Independent sponsor:** Painter, put the shortcut on the sheet. A placement agent takes 3% of $3M, which is $90,000, plus his hand in my investor list. One anchor partner for $2M who takes equity pro rata and leaves me the board seat and the promote. Same inputs, both columns.

**1 · Sign painter:** Bad case. Reply rate halves from 18% to 9%. At $750k average check and one commit per two replies, the usual path goes from 45 investors to 89. That is 623 touches in 90 days, about 7 a day for one person. It fails. The anchor path needs 1 yes from 12 contacts plus 2 small checks. If the anchor walks on day 45, the sheet reprints from day 46 and shows the $3M gap with 45 days left. That one holds.

**4 · Penelope:** Sponsor, your own bad case just drew my thread. On day 46 with $3M open, you are asking the seller for time either way. Ask while you still hold something to show him.

### Decision

The page takes an investor's lead source, the equity still needed, and the exclusivity end date, and prints a dated list of follow-up touches for two paths, the usual raise and one anchor partner, with the dollar gap each path leaves at the deadline written as a sentence.

Concept: Close Before the Clock

- Sign painter: the empty state, the red error rows with one-sentence reasons, the 18pt date column, and a full sentence for every touch and every total.
- Creative coder: cadence shape scales with check size, so the data room comes by touch 3 above $10M. The black-tick bar sits under the list.
- Independent sponsor: the Outlook-ready list comes first. The two-column comparison shows the placement fee in dollars and states that board control and promote stay with the sponsor on the anchor path. No broker wording anywhere.
- Penelope: seven touches maximum per investor. There is a printed "decision point" on day 55: "If soft circles are under $1.5M by March 20, decide whether to ask the seller for 30 days."
- Lost: Penelope lost the scheduled seller touch, because the sponsor has watched an extension request kill a deal. The page marks a decision date and never drafts the request. Penelope says the decision point is the request with its name taken off, and that argument stays open.
- Bad case: with a 9% reply rate and the anchor walking on day 45, the usual path needs 623 touches and the page says it fails. The anchor path reprints from day 46 with a stated $3M gap and holds. The 90-day close is shown as reachable only on the anchor path.

### Build notes

1. Set the inputs to lead source (LP referral, family office intro, conference, cold list), equity still needed, and exclusivity end date. Warm sources space 5 touches over 21 days. Cold sources space 7 touches over 35 days. Any touch dated after exclusivity ends turns red with the sentence "This touch falls 4 days after exclusivity ends."
2. Build the two-column comparison from the same inputs. Usual path: investors needed at 18% and at 9% reply, touches per day, and placement fee at 3%. Anchor path: contacts needed, fallback date if the anchor walks on day 45, and the remaining gap. Every number appears inside a full sentence such as "At a 9% reply rate you need 89 investors and 7 touches a day."
3. Add a print stylesheet: landscape, black ticks with a hatched gap and no gradients, an .ics export button for the date list, and a footer line stating that AI drafts the touch text and the sponsor reads and signs each message before it is sent.

**Guest:** Penelope (myth; Greek myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-01
Season: 2026-10-07

1. Sign painter
   Method: Design the error and empty states first.
   Stance: Speaks for the user.
   Temperament: Keeps score of every point won and lost.
2. Creative coder
   Method: Try it ten times larger and ten times smaller.
   Stance: Adds one bold element.
   Temperament: Insists on hearing from the quietest person.
3. Independent sponsor (buyer; outerhaven) [buyer] [new]
   Method: Pain: Has the deal but not the equity to close it. Walks when: It treats them like a broker or tries to take the deal. Opens up when: You respect their deal and bring capital that keeps them in control.
   Stance: Checks cost and time.
   Temperament: Will not accept a plan they cannot draw.
4. Penelope (myth; Greek myth) [guest]
   Method: Undo what is not ready and buy time to get it right.
   Stance: Cuts scope.
   Temperament: Sides with whoever is losing.

Constraint: Every result appears in a full sentence as well as a number.
Task: Follow-up cadence planner: a lead source and deal size give a dated sequence of follow-up touches, printable.
```

Provider: claude. Model: claude-opus-5-5.
