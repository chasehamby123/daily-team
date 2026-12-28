# 2026-12-28: The Cheque Card

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-28: Translator · Locksmith · Fund manager raising capital · Don Quixote" width="100%">

**Task:** Pipeline health check: deals by stage and age give a list of stalled deals and the total value at risk.

**Constraint:** Fits in a postcard-sized area.

**Season:** 2026-10-07

**Decision:** The page is a postcard-sized card that filters an LP list by cheque size and track record, then shows the capital and partner hours tied up in stalled names, the names to stop calling, and the cost of the usual path beside the success-fe...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Translator. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Translator: The Cheque Card**\
What I can't use: charts, a CRM login, more than two questions, the words "nurture" and "relationship".\
What's left is one card, 148 by 105 mm.\
They paste the LP list: name, stage, days in stage, indicated cheque, largest cheque written in 24 months.\
The card filters by cheque size and track record before it shows anything else.\
Then it gives one number: capital that sits on stalled names, and partner hours spent on it.\
The two questions are fund target and months since launch. Those two tell me if we call them.

**2 · Locksmith: Card for the Partner on the 6:40 to Zurich**\
Picture one person. She's a managing partner, month eleven of a $150M Fund II, 40 names in the pipe.\
She's already been told by three advisers to "build relationships."\
I'll take the other side of the room's idea: lead with names she can stop calling, and put the money second.\
Front of the card is the drop list. Back of the card is the dollar total.\
Nobody shows her what to stop doing, and that's why she'd keep the card.

**Fund manager raising capital (buyer; outerhaven): Filter First, Then Talk**\
My week has nine LP meetings in it and maybe two of those people can write $10M.\
The last placement shop sent me a deck of 300 "aligned investors." I didn't open it after page two.\
If this thing asks for my cheque floor and screens on what they've actually written, I'll give it two minutes.\
Show me days in stage against what normally closes. Soft circle past 30 days isn't soft, it's gone.\
If my IR head can't forward it to the other partners, it doesn't exist.

**4 · Don Quixote: The Card That Names Who Will Sign**\
First I want the impossible card: it reads every name and says which ones will sign and which will not.\
That cannot be done. Fine. Ride at it anyway and see what's left standing.\
What survives is the past. A man who has never written the cheque will not write it for you.\
So the card should judge by what each investor has done and ignore what they say.\
And I question your brief. A deal isn't stalled when it was never alive in the first place.

### Clash

**4 · Don Quixote:** Fund manager, your stalled list is dead men you are still feeding. Forget the stages and judge only what they have written befo—

**Fund manager raising capital (buyer; outerhaven):** Fine, I'll give you that some were never live. But I still need stage and age, because a $20M pension in diligence for 50 days is normal and I'm not dropping it.

**2 · Locksmith:** Translator, I'll argue it the other way. Put the drop list on the front. A dollar figure she'll argue with. A name she'll act on.

**1 · Translator:** Locksmith, I'll wager you a lunch. Show the card to five partners and four of them read the dollar figure before any name. It goes on the front. The names go on the back, ranked by hours wasted.

**2 · Locksmith:** Fund manager, then put the shortcut on the front beside it. Same 40 names. Usual path: a $25k monthly retainer agent works all of them. Shortcut: filter first and pay 1.5% only on capital that closes from the kept list. That way we keep a share of the upside.

**Fund manager raising capital (buyer; outerhaven):** I'll take the success fee side. But if the word "retainer" is the first thing I see, I'm out. Put my numbers first and the fees underneath.

**4 · Don Quixote:** Translator, who fills the track-record column? Forty names, filings, pension board minutes. A squire would take a month to—

**1 · Translator:** An AI model reads the 13Fs, the board minutes and the endowment reports. That cuts about 20 analyst hours on 40 names down to under two. The IR head signs off every name before it lands on the drop list. Nothing gets cut by the machine alone.

**Fund manager raising capital (buyer; outerhaven):** Bad case. Half my soft circles walk and first close slips six months. At 2% on $150M that's $1.5M in fees I never see. On the usual path, 84 partner hours on stalled names doubles to 168, plus $150k in retainer. The shortcut costs zero in fees if nothing closes. If the filter wrongly cuts one $5M name, I lose $75k of fee, and the IR sign-off should catch it.

**2 · Locksmith:** Translator, I still say "drop" is the right word on the back. "Pause" lets her keep feeding them. Your lunch bet doesn't settle that.

### Decision

The page is a postcard-sized card that filters an LP list by cheque size and track record, then shows the capital and partner hours tied up in stalled names, the names to stop calling, and the cost of the usual path beside the success-fee shortcut.

Concept: The Cheque Card

- Translator: one card at 148 × 105 mm, two questions (fund target, months since launch), and the dollar-at-risk figure on the front.
- Locksmith: the back of the card is a ranked drop list, and the shortcut column sits beside the usual path on the front.
- Fund manager raising capital (buyer; outerhaven): the cheque floor and track-record filter run first, with stage-normal ages (soft circle 30 days, diligence 75 days), and the fund's own numbers come before any fee line.
- Don Quixote: the track-record test ranks names by cheques actually written in 24 months and ignores stated interest.
- Lost: Locksmith lost the front of the card, because a partner forwards a dollar figure to other partners before a list of names. Don Quixote lost dropping stage and age, because a large pension in normal diligence would be cut by mistake.
- Bad case: tested with half the soft circles walking and a six-month slip on a $150M fund. The usual path costs 168 partner hours plus $150k in retainer. The shortcut costs no fees and puts $75k at risk on one wrong cut, which IR sign-off covers. The page holds. "Drop" versus "pause" on the back is still open.

### Build notes

1. Build a single HTML file with a 560 × 400 px card that flips front to back. The front shows inputs, the at-risk total, partner hours, and two columns: usual path at a $25k/month retainer, and the shortcut at 1.5% of closed capital. Both columns use the same inputs and each shows its bad-case line.
2. The paste box accepts CSV with the columns name, stage, days_in_stage, indicated_cheque, largest_cheque_24m. Names below the cheque floor or with no matching cheque on record are screened out first. Stall thresholds are set per stage: intro 30, data room 45, diligence 75, soft circle 30.
3. Add a "Fill track record" step that is labelled as AI-read from 13F filings, board minutes and annual reports, with its source shown per name. Add a required "Reviewed by" field for the IR head. The drop list stays greyed out until that field is filled.

**Guest:** Don Quixote (literary; Cervantes, died 1616). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-28
Season: 2026-10-07

1. Translator
   Method: List every material you cannot use, then start.
   Stance: Guards execution quality.
   Temperament: Turns every disagreement into a wager.
2. Locksmith
   Method: Name the audience as one specific person.
   Stance: Pushes for a less expected result.
   Temperament: Argues the opposite side to test an idea.
3. Fund manager raising capital (buyer; outerhaven) [buyer] [new]
   Method: Pain: Spends the raise on investors who will never commit. Walks when: It wastes partner time on people who will not write a cheque. Opens up when: Investors are filtered by cheque size and track record first.
   Stance: Plans how it reaches people.
   Temperament: Concedes small points to win the big one.
4. Don Quixote (literary; Cervantes, died 1616) [guest]
   Method: Attempt the impossible version first and keep what survives.
   Stance: Questions the brief.
   Temperament: Impatient; cuts people off mid-sentence.

Constraint: Fits in a postcard-sized area.
Task: Pipeline health check: deals by stage and age give a list of stalled deals and the total value at risk.
```

Provider: claude. Model: claude-opus-5-5.
