# 2026-12-19: The Test Call Sheet

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-19: Locksmith · Cobbler · Clinic owner · Robinson Crusoe" width="100%">

**Task:** Vendor question list: the buyer's priorities give a printable list of questions to ask before signing with any provider.

**Constraint:** Built for people over 70.

**Season:** 2026-10-07

**Decision:** The page asks the clinic owner two numbers, shows what missed calls have cost over the months the problem has run, sets flat-fee and per-booking pricing side by side with the same inputs and the bad case for both, and prints a one-page A...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Locksmith. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Locksmith: The Test Call Sheet**\
Rough pass first. All twelve questions on the page before any one gets polished.\
Then the bold part. Before signing, the owner rings the vendor's demo line as an 82-year-old patient would.\
Slow voice. Asks for Tuesday, changes it to Thursday, asks to speak to Sandra.\
The sheet scores that call: did it wait, did it repeat, did it hand over.\
A lock is tested by trying the door. The sales deck is the brochure.

**2 · Cobbler: One Sheet, Twelve Questions**\
Ha. A list of questions about a phone robot, for a reader who reads with a magnifier. Fine.\
What I won't use: no word "AI-powered", no tick box smaller than a thumbnail, no second page, no grey text, no font under 16pt.\
That leaves twelve questions on one A4 sheet. No thirteenth.\
Each question gets a blank line for the vendor's answer, in pen.\
A shoe that pinches gets left in the cupboard. So does a two-page form.

**3 · Clinic owner: Ask Before You Sign**\
I lose about 30 calls a week. Front desk is two people and one of them is on the phone with a pharmacy half the morning.\
Put what that costs me at the top, in dollars, before a single question.\
Then the questions I actually got burned on. Setup took eleven weeks, not two. Auto-renewal at 18 months, buried on page 9.\
Price per month, price per booking, notice period, who answers when it breaks on a Saturday.\
If the page says "robot" or "replace your staff" anywhere, I'm out.

**4 · Robinson Crusoe: What the Caller Already Has**\
I build from what is on the beach. So, what does a caller of eighty carry to the telephone.\
A landline. A hearing aid that whistles. A pen and the back of an envelope. Time, and patience, if not insulted.\
Each question asks whether the vendor's machine works with those things and nothing more.\
Does it wait four seconds for an answer. Does it say the date as "Thursday the 9th", not "01-09".\
Does it give the caller a real person the moment they ask.

### Clash

**1 · Locksmith:** Clinic owner, you've said the least about the others. Which of these four would you actually print and take to a meeting?

**3 · Clinic owner:** Mine, with Crusoe's questions in it. And I'm not taking Cobbler's twelve as law. I have fifteen I'd ask, minimum.

**2 · Cobbler:** Ha, fifteen. At 16pt that's a second page, and the second page ends up under the coffee cup. Twelve. And Locksmith, your call script goes on the back, three lines, not a full play.

**4 · Robinson Crusoe:** Cobbler, the sheet is for the owner's desk, but the patient is never in that room. I'd thought the test call was a gimmick. No, I've changed my mind: the demo line is the only thing that washes up free, before any contract. It is the one piece of evidence the vendor cannot write for you. Keep it.

**3 · Clinic owner:** Then here's question one. Cobbler, run it with me: will you bill per booked appointment for the first 90 days, instead of a flat fee. Flat is $600 a month. Per booking is $14. I miss 30 calls a week, about 4 in 10 would book, at $90 a visit. That's roughly $4,680 a month walking out the door.

**2 · Cobbler:** Bad case. Calls halve to 15 a week, and the older patients hang up on the machine so only 1 in 10 books. That's about 6.5 bookings a month, worth $585. Flat fee: you pay $600 and lose $15 a month. Per booking: you pay $91 and keep $494. In the good case flat wins, $600 against $728. So the page shows both columns with the same inputs and says it plainly: per booking until the first 90 days prove the volume.

**1 · Locksmith:** And the AI does two jobs on the page. It answers the first ring, which gives the desk back about 2 hours a week of callbacks at 4 minutes each. It also reads the vendor's contract and flags renewal and notice clauses. The practice manager reads the flags and signs. Crusoe, anything the over-70 caller loses in that?

**4 · Robinson Crusoe:** One thing. Question two should ask whether the machine says it is a machine in its first sentence. An old caller who finds out halfway feels tricked, and a tricked caller does not ring back.

**3 · Clinic owner:** No. The first word they hear is "automated", they hang up and call the clinic across town. Ask whether it says who it is: "Hillview Clinic, this is the booking line." That's honest enough.

**4 · Robinson Crusoe:** It is honest about the clinic and silent about the machine. I'll grant the wording can be gentler. I won't grant leaving it out.

### Decision

The page asks the clinic owner two numbers, shows what missed calls have cost over the months the problem has run, sets flat-fee and per-booking pricing side by side with the same inputs and the bad case for both, and prints a one-page A4 sheet of twelve questions in 16pt with a three-line test-call script on the back.

Concept: The Test Call Sheet

- Locksmith: the test call to the vendor's demo line, scored on three checks: waited, repeated, handed over.
- Cobbler: twelve questions, one sheet, 16pt minimum, thumb-sized tick boxes, a pen line for each answer.
- Clinic owner: dollar cost of missed calls at the top, and question one on per-booking billing for 90 days. No "robot", no "replace your staff".
- Robinson Crusoe: the caller's kit as the test. Four-second wait, dates read as spoken words, a real person on request.
- The Clinic owner lost fifteen questions because a second page does not get read. The Locksmith lost the full script because three lines fit on the back. The disclosure wording is still open. Question two is printed in Crusoe's form, "Does it tell callers early that this is an automated line?", and the owner's greeting appears beneath it as a suggested script.
- Bad case: calls halved to 15 a week and booking rate cut to 1 in 10. Flat fee loses $15 a month. Per booking keeps $494. The page holds only with per booking shown as the first-90-days default, so it says that.

### Build notes

1. Two inputs only: missed calls per week (default 30) and months the problem has run (default 6). Output: lost revenue to date at $90 a visit and 40% booking rate, both editable, plus a two-column table of flat $600 against $14 per booking for the normal case and the bad case.
2. Print stylesheet: `@media print`, A4, one page front and back. Body 16pt, headings 20pt, black on white, tick boxes 12mm square, a 10mm pen line under each question. The calculator prints as a three-line summary box at the top.
3. Back of the sheet: the test-call script in three lines, three score boxes, and a contract field. The sheet notes that the AI flags renewal and notice clauses and that the practice manager signs the review.

**Guest:** Robinson Crusoe (literary; Daniel Defoe, died 1731). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-19
Season: 2026-10-07

1. Locksmith
   Method: Finish one complete rough pass before polishing any single part.
   Stance: Adds one bold element.
   Temperament: Insists on hearing from the quietest person.
2. Cobbler
   Method: List every material you cannot use, then start.
   Stance: Cuts scope.
   Temperament: Laughs at the problem first, then takes it apart.
3. Clinic owner (buyer; voxxy) [buyer] [new]
   Method: Pain: Loses bookings to missed calls and slow replies. Walks when: It feels like a robot will annoy patients. Opens up when: Patients still feel looked after and staff get time back.
   Stance: Checks cost and time.
   Temperament: Treats every rule as a challenge.
4. Robinson Crusoe (literary; Daniel Defoe, died 1731) [guest]
   Method: Build only from what washed up.
   Stance: Speaks for the user.
   Temperament: Changes their mind out loud, mid-argument.

Constraint: Built for people over 70.
Task: Vendor question list: the buyer's priorities give a printable list of questions to ask before signing with any provider.
```

Provider: claude. Model: claude-opus-5-5.
