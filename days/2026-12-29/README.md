# 2026-12-29: Before and After the Room

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-29: Cobbler · Tailor · Investment banker · Scheherazade" width="100%">

**Task:** Meeting prep sheet: the buyer's goal and limits give a one-page agenda and a list of numbers to bring.

**Constraint:** Saves the input in the browser and restores it on reload.

**Season:** 2026-10-07

**Decision:** The page takes one acquirer's goal and limits in the banker's own sell-side process, saves them in the browser, and prints a one-page 30-minute agenda, a list of numbers to bring, and the one thing that buyer gets if they come back.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Cobbler. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Cobbler: Before and After the Room**\
What does the banker do the hour before? Opens last call's notes, rereads the buyer's limits, pulls figures out of the model.\
And the hour after: writes the follow-up and logs what moved and what didn't.\
So the page takes both ends. In: the buyer's goal, check ceiling, timeline, last objection. Out: a 30-minute agenda and the numbers to bring.\
After the meeting, the same form takes what the buyer said. It saves in the browser, so round three opens with round two already filled in.\
I asked two associates. About 3 hours of prep per buyer per round. I want that figure on the page before I say anything else about it.

**2 · Tailor: Three Hand-Cut Agendas**\
I wrote three agendas by hand for three invented buyers: a strategic, a sponsor, a family office.\
All three tore at the same seam. Minute twenty, when the buyer's ceiling meets the asking range.\
So the sheet names that seam on the agenda. Their ceiling, the range, the gap in dollars.\
One bold piece: the gap figure printed large at the top, so the banker can't walk in pretending it isn't there.\
The AI draft came out clean on the first try. That worries me. I want to watch it fail once.

**Investment banker (buyer; outerhaven): Keep Them at the Table**\
Buyers go quiet in round two. Mandate stalls.\
Sheet is for me. Not the buyer. Not the client.\
Nothing gets sent. It prints.\
Agenda. Numbers. One next step.\
Cut the rest.

**4 · Scheherazade: The Next Tranche**\
Show me a meeting that ended well, and I will show you one that ended with something promised.\
The buyer leaves the room and the story stops. By Thursday they have a different story on their desk.\
So the last line of every agenda leaves a door open: what they will see next time, if they come back.\
The next tranche of the data room. The Q4 close. A walk through the plant.\
Put that last line on a real sheet in front of me first. Then I will tell you whether it is the right line.

### Clash

**4 · Scheherazade:** Tailor, show me the large gap on a real sheet. If the buyer is six million short, does the banker walk in staring at a wall?

**2 · Tailor:** Scheherazade, I ran the sponsor by hand. $54M ceiling, $60M ask, $6M gap. Every agenda item worth keeping served that gap. Every item that didn't was filler.

**Investment banker (buyer; outerhaven):** Tailor, gap stays. Small. Top right.

**1 · Cobbler:** Banker, two questions decide whether you're worth a call: mandate EV, and weeks this buyer has been quiet. The result shows fee at risk for each month the process runs past plan. I timed the AI draft on Tailor's three: 40 minutes with review, against 3 hours by hand. Then two ways to pay: $400 per prep pack, or 5% of your success fee, paid at close only.

**Investment banker (buyer; outerhaven):** Cobbler, share at close. Nothing before. Then I read it.

**4 · Scheherazade:** Banker, then let the open door reach the buyer. Send them a link to the next tranche so they come back on their own.

**Investment banker (buyer; outerhaven):** Scheherazade, no. They come back through me. The line stays on my sheet.

**1 · Cobbler:** Bad case. $60M EV at 2% is a $1.2M fee. The deal slips six months at $40k a month in team cost, so $240k burned. Half the buyers drop, 8 down to 4. Fee path: $400 × 4 buyers × 3 rounds is $4,800, paid even if it dies. Share path: $60k at close, $0 if it dies. Our cost is about $35 in model calls per pack, so a dead deal costs us $420. Both paths hold.

**2 · Tailor:** Cobbler, the AI draft still ships before anyone runs three by hand on the banker's own deal. It came out clean because the inputs were mine.

**1 · Cobbler:** Tailor, it ships marked as a draft, and the MD signs every number before printing. Your three runs become the test set, not a gate.

### Decision

The page takes one acquirer's goal and limits in the banker's own sell-side process, saves them in the browser, and prints a one-page 30-minute agenda, a list of numbers to bring, and the one thing that buyer gets if they come back.

Concept: Before and After the Room

- Cobbler: the before/after form. Post-meeting notes save to localStorage and prefill the next round. Two qualifying inputs: mandate EV and weeks quiet. A fee-at-risk-per-month result.
- Tailor: the ceiling-versus-range gap, stated in dollars as its own agenda item at minute twenty, with the figure printed in the top right. The three hand-built agendas ship as test cases.
- Investment banker (buyer; outerhaven): print-only output. No send, share, or email function. The client and buyer are never contacted. Agenda, numbers, and one next step, with nothing more on the sheet.
- Scheherazade: the closing line on every agenda names the next tranche, document, or site visit the buyer earns by returning.
- Lost arguments: Scheherazade lost the direct link to the buyer, because it goes around the banker. Tailor lost the large-type gap, because the banker reads the sheet across a table and the figure only needs to be found. Tailor's three-runs-before-AI gate is still open. Cobbler overruled it with a draft label and MD sign-off, and Tailor has not agreed.
- Bad case: tested with a six-month slip and half of 8 buyers dropping on a $60M mandate. The fee path costs the banker $4,800 if the deal dies. The share path costs $0, and outerhaven loses $420 in model costs. The page holds and shows both paths side by side.

### Build notes

1. Store the form state under one `localStorage` key per buyer name. Write it on each `input` event and restore it on `DOMContentLoaded`. Include a "Round" selector so round-two notes prefill the round-three form.
2. Generate the agenda as fixed blocks: 0–5 open, 5–20 buyer goal, 20–25 gap ($ceiling − $range low), 25–30 next step and next tranche. Mark it "Draft — MD sign-off required" until a sign-off name is entered, then enable `window.print()` with a `@media print` A4/Letter one-page layout.
3. Below the sheet, show the cost panel with the same inputs in two columns: per-pack fee ($400 × buyers × rounds) and 5% of the success fee at close. Each column has a bad-case row for a six-month slip and half the buyers dropping. Add hand-built tests for the strategic, sponsor, and family office cases.

**Guest:** Scheherazade (myth; folk tale collection). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-29
Season: 2026-10-07

1. Cobbler
   Method: Ask what the user does just before and just after, and design for both.
   Stance: Checks cost and time.
   Temperament: Hoards evidence before saying anything.
2. Tailor
   Method: Do the task by hand three times before automating any of it.
   Stance: Adds one bold element.
   Temperament: Distrusts anything that came too easily.
3. Investment banker (buyer; outerhaven) [buyer] [new]
   Method: Pain: Mandates stall when buyers lose interest mid-process. Walks when: It competes with their process or goes around them to the client. Opens up when: It brings buyers into their process and keeps them as the lead.
   Stance: Cuts scope.
   Temperament: Speaks rarely, and only in short verdicts.
4. Scheherazade (myth; folk tale collection) [guest]
   Method: End each part with a reason to come back.
   Stance: Speaks for the user.
   Temperament: Asks for a demonstration before any opinion.

Constraint: Saves the input in the browser and restores it on reload.
Task: Meeting prep sheet: the buyer's goal and limits give a one-page agenda and a list of numbers to bring.
```

Provider: claude. Model: claude-opus-5-5.
