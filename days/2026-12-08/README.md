# 2026-12-08: Last Month in Dollars

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-08: Perfumer · Glassblower · Home services owner · Glass fox" width="100%">

**Task:** Response time simulator: enquiries per hour and reply delays give the share answered within five minutes, one hour, and one day.

**Constraint:** Under 30 KB in total.

**Season:** 2026-10-07

**Decision:** The page takes enquiries per hour and reply delays across day, evening, and overnight, returns the share answered within 5 minutes, 1 hour, and 1 day, and shows last month's lost jobs in dollars and the 12-month total.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Perfumer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Perfumer: The Drydown**\
A lead fades the way a scent fades off skin. Strong at five minutes, faint at an hour, gone by morning.\
First I need a definition. What counts as "answered"? A voicemail greeting is not an answer.\
The page takes enquiries per hour across three bands: day, evening, overnight. It also takes the reply delay in each band.\
It returns three shares: answered within 5 minutes, 1 hour, and 1 day. Then it prices last month's loss.\
Two questions only: how many trucks, and how many months the phone has gone unanswered after six.\
One hour to build. Whatever exists at the end of that hour is the page.

**2 · Glassblower: Three Nights by Hand**\
I don't trust a model I haven't run by hand. Pull three real nights off the call log and walk each call through.\
Ring at 9:12. Called back at 7:40 next morning. Gone. Do that three times and the pattern shows itself.\
Then the slider does the same thing for a whole month.\
Reach matters as much as the math. The numbers go into the URL, so one link reaches whoever keeps the books.\
The rule says no new software. Fine. A link is not software.

**3 · Home services owner: Last Month in Dollars**\
I run four trucks. My phone goes to voicemail at six and my guys are home.\
Tell me what last month cost me. Dollars, one number, big.\
If I have to sign up, download something, or connect my calendar, I'm out.\
Ten minutes is the whole budget, and I'd rather it took two.\
The last answering service I tried charged me $400 and booked a drain job for a Tuesday I was closed.\
Show me the money first. Then explain it.

**4 · Glass fox: The Clear Ledger**\
Ha. A page that tells a plumber people don't like waiting. Fine. Now turn it around.\
Run the clock from the customer's side. Water on the floor at 9:04. Your voicemail at 9:05. Somebody else's truck booked by 9:11.\
Every formula sits under the result, in plain view, with the inputs it used.\
Show the share lost at each step. Nothing gets folded away behind a "learn more."\
Put the competitor's six minutes next to the owner's eleven hours.

### Clash

**1 · Perfumer:** Owner, before we go further. Does "answered" mean someone picked up, or that the customer left with a time slot?

**3 · Home services owner:** Perfumer, it means they got a time. I checked my log twice: 31 after-hours calls in November, and 9 had a slot by noon the next day.

**2 · Glassblower:** Owner, I still want you to walk three of those nights through by hand before the sliders open. The rule is ten minutes, and three nights fits inside ten minutes.

**3 · Home services owner:** Glassblower, my call log is in the carrier app on my phone. Copying three nights onto a web page is where I close the tab. Prefill it and let me fix the numbers.

**4 · Glass fox:** Perfumer, your drydown chart is pretty, but it fades the owner's lead. It should show the customer walking to the next number.

**1 · Perfumer:** Glass fox, define "the customer's clock" before I give you the top of the page.

**4 · Glass fox:** Perfumer, minutes from the first ring to dialing a competitor. Six by default, editable, and the formula sits under it.

**2 · Glassblower:** Fox, put two paths side by side with the same inputs. A flat answering service at $350 a month, or an AI that answers the first call and books, paid $25 per booked job. The AI step costs a fraction of a person at 2 a.m.

**3 · Home services owner:** Glassblower, then run the bad month. Volume halves to 15 enquiries and only 20% would have booked. That's 3 jobs at $350, or $1,050. The flat service still costs $350. The per-job path costs $75. I need to see both before anyone is in my calendar.

**4 · Glass fox:** Owner, your dollar number sits at the top and my customer clock sits underneath, and I still say that's backwards. People feel the clock before they believe the number.

### Decision

The page takes enquiries per hour and reply delays across day, evening, and overnight, returns the share answered within 5 minutes, 1 hour, and 1 day, and shows last month's lost jobs in dollars and the 12-month total.

Concept: Last Month in Dollars

- Perfumer: the three time bands, the drydown bars for 5 min, 1 hr, and 1 day, the definition "answered = customer left with a time slot", and two qualifying questions (trucks; months unanswered).
- Glassblower: one sample night prefilled and editable as a worked example, the URL that carries every input to the bookkeeper, and the side-by-side comparison of a flat service and per-job AI.
- Home services owner: the dollar figure at the top, no login, no install, every input prefilled, and the target of under two minutes from load to result.
- Glass fox: the customer-clock strip under the result, with a 6-minute default for dialing a competitor, and every formula visible under its output.
- Lost: Glassblower lost the three-night hand entry as a required step because it breaks the owner's ten-minute limit. Glass fox lost the top of the page because the owner opens up only when the loss is in money. The fox still disputes the order.
- Bad case: 15 enquiries a month, 20% booking rate, $350 job. That is 3 lost jobs, or $1,050 a month. The flat service at $350 and the per-job AI at $75 both cost less than the loss, so the page holds. At 4 enquiries a month, the loss is 0.8 jobs, or $280, which is below the $350 flat fee. The page shows that case in red and recommends the per-job path.

### Build notes

1. Write one HTML file with inline CSS and JS, under 30 KB. Use three band inputs: enquiries/hour, hours in band, and median reply delay. Model each band's delay as exponential to get the shares at 5, 60, and 1,440 minutes. Defaults: 4 trucks, 31 after-hours enquiries, $350 job, 40% book rate.
2. Order the output as follows. Last month's loss in dollars. The 12-month total. The three drydown bars. The customer-clock strip. Then a two-column table: flat service ($350/month) against AI first-call ($25 per booked job), computed from the same inputs at normal and half volume. Add a note that the owner reviews every AI booking before it is confirmed.
3. Serialize every input into the URL hash, and add one "Copy link for whoever does your books" button. Put the two qualifying questions (trucks, months unanswered) below the result, with no submit gate.

**Guest:** Glass fox (creature; invented). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-08
Season: 2026-10-07

1. Perfumer
   Method: Time-box to one hour and keep the result.
   Stance: Questions the brief.
   Temperament: Will not go on until a word is defined.
2. Glassblower
   Method: Do the task by hand three times before automating any of it.
   Stance: Plans how it reaches people.
   Temperament: Treats every rule as a challenge.
3. Home services owner (buyer; voxxy) [buyer] [new]
   Method: Pain: Misses jobs because nobody answers after hours. Walks when: Setup takes more than ten minutes or needs new software. Opens up when: It counts the jobs they lost last month in money.
   Stance: Guards execution quality.
   Temperament: Measures twice and says so.
4. Glass fox (creature; invented) [guest]
   Method: Show everything it does and hide nothing.
   Stance: Pushes for a less expected result.
   Temperament: Laughs at the problem first, then takes it apart.

Constraint: Under 30 KB in total.
Task: Response time simulator: enquiries per hour and reply delays give the share answered within five minutes, one hour, and one day.
```

Provider: claude. Model: claude-opus-5-5.
