# 2026-12-31: The Stay-or-Go Sheet

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-31: Chef · Sculptor · Roll-up operator · Daedalus" width="100%">

**Task:** Fit quiz: eight multiple-choice questions give which of three approaches suits the buyer and why.

**Constraint:** Works fully offline after the first load.

**Season:** 2026-10-07

**Decision:** The page asks eight questions about one target owner, or reads an eight-letter code from an AI call summary, and returns one of three deal structures with integration cost, the owner's likely stay-or-leave position, and the month-six bad...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Chef. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Chef: The Walkout Test**\
The costliest mistake in an add-on is paying full price for a business whose customers follow the owner out the door. Design that out first.\
Eight questions, all about the owner, none about the industry.\
Three results: Clean Exit, Earn-out Stay, Rollover Partner.\
Cut the market map. Cut the valuation slider. No, wait, keep one number, the price. Without it the bad case has nothing to bite on.\
Two qualifying questions at the end: add-ons per year, typical deal size.

**2 · Sculptor: The Door Chart**\
Every question gets a label printed under it that says what it reveals about the owner.\
A question with no label gets cut. Five survive easily. Three have to earn their place.\
One bold element: a door chart. A single bar runs from Stays to Leaves, and each answer moves a marker along it.\
The result is where the marker lands, plus the structure that fits that spot.\
Integration cost sits next to it in dollars.

**3 · Roll-up operator: Broker Call Sheet**\
I do forty broker calls to close one add-on. Forty.\
Every quiz I've been sent talks about the industry and skips the part where the founder's sister runs payroll and plans to quit in March.\
Make it something I fill in during the call or right after it. Eight taps, under two minutes, on a phone.\
Tell me who wants to stay and who wants out, and what each one costs me to integrate.\
The day a page tells me integration is free, I close the tab.

**4 · Daedalus: The Exit Clause**\
Every structure built around an owner needs a way out for both sides. I build the exit first, then the room around it.\
Each of the three results carries its own exit: what happens if the owner leaves at month six.\
I count eight questions, and I will count them again. Each one must be able to change the result, or it goes.\
The user should leave with one sentence to say on the next broker call.\
It must work on a plane with no signal, so everything lives in the one file.

### Clash

**2 · Sculptor:** Chef, the Walkout Test has the right instinct about the owner. The name treats every owner as a flight risk, though, and half the owners on those forty calls want to stay and say so in the first five minutes.

**1 · Chef:** The walkout is the expensive mistake. Actually, no. An owner who stays and refuses the new billing system for two years costs more than one who leaves clean. I was designing against the wrong failure. Both go in, so stay-and-resist becomes its own answer path.

**3 · Roll-up operator:** Daedalus, your rule says every structure gets an exit. Rollover owners don't get an exit. That's the whole point of rollover: they're locked in with me.

**4 · Daedalus:** Then your rollover is a room with no door, and the owner will find a window. I measured this twice. A put-call at 4x trailing EBITDA, live after 36 months or on departure, gives both sides a priced way out. It goes on the result card in one line.

**3 · Roll-up operator:** Fine, run it against a real one, Chef. The target does $4M revenue and $800k EBITDA at 5x, so $4M. Clean Exit is $4M cash plus $350k integration. If 25% of customers walk, EBITDA drops to $600k and I've paid $1M over value. Earn-out is $3M upfront plus $1M over three years. The owner quits at month six, the $1M is never paid, integration slips six months, and that costs $180k.

**1 · Chef:** And Rollover is $3.2M cash for 80%. Owner leaves, EBITDA falls to $600k, you buy the 20% back at 4x, which is $480k, so $680k over value. Rollover takes the same work as Clean Exit, puts $800k less cash out, and caps the loss below $1M. That's the shortcut, and it holds. Clean Exit does not hold when customers belong to the owner, so the page only offers it when question 3 says they don't.

**4 · Daedalus:** The page cannot call a model with no signal, so the AI works before the page does. The operator records the broker call. A model turns the transcript into an eight-letter code the page reads offline, which saves about 25 minutes per call, or 16 hours across forty calls. The bigger saving is the dead deal. A first pass over the lease and customer list cuts the $60k legal bill on a target that falls through to about $15k. Deal counsel still signs every structure.

**2 · Sculptor:** Operator, the door chart is how you'd see it mid-call. The marker drifts toward Leaves while the broker talks, and you know which question to ask next.

**3 · Roll-up operator:** A moving bar on a phone while I'm talking to a broker is a toy. I want the code in, the answer out, and the call notes done. Put the chart on the result screen or drop it.

**4 · Daedalus:** Sculptor, I counted the taps. A live chart doubles the screen redraws on an old phone and pulls the eye off the question. Still, the operator hasn't shown the chart costs him a single answer. I won't call this one yet.

### Decision

The page asks eight questions about one target owner, or reads an eight-letter code from an AI call summary, and returns one of three deal structures with integration cost, the owner's likely stay-or-leave position, and the month-six bad case, all working offline after first load.

Concept: The Stay-or-Go Sheet

- Chef: the three results, the stay-and-resist answer path, and the rule that Clean Exit only appears when customers do not sit with the owner.
- Sculptor: a purpose label under every question, and the door chart on the result screen showing where the owner lands between Stays and Leaves.
- Roll-up operator: eight taps on a phone, dollar integration cost on every result, the $4M worked example as the default, and the two qualifying questions (add-ons per year, typical deal size).
- Daedalus: the exit line on each result, including the 4x put-call on Rollover, plus the offline code input fed by the AI transcript summary, with deal counsel sign-off printed on the card.
- Lost: Sculptor lost the live chart during questions, because the operator fills this in on a call and a moving bar competes with the next question. Whether the chart belongs on screen during the questions is still open and goes to user testing.
- Bad case: tested owner departure at month six with 25% customer loss on a $4M, $800k EBITDA target. Earn-out holds ($180k slip, $1M unpaid). Rollover holds ($680k over value, capped by the put-call). Clean Exit fails ($1M over value plus $350k), so it is gated behind question 3 and the page holds.

### Build notes

1. Build `stay-or-go.html` as a single file with inline CSS and JS and no external requests. Store answers in `localStorage`. Accept an eight-letter code (A–D per question) in one input field that pre-fills all eight answers.
2. Each result card shows four rows in this order: structure, cash out and integration cost, month-six bad case in dollars, and exit term. Below them sits a side-by-side table of all three structures using the same inputs, with Clean Exit greyed out when question 3 returns "owner holds the customers."
3. After the result, ask the two qualifying questions. Compute months of sourcing as add-ons per year × 40 calls ÷ calls per week. Print that figure next to the 16-hour AI saving per close and the $45k dead-deal saving, then a "Send to deal counsel" `mailto:` link that carries the code and the result.

**Guest:** Daedalus (myth; Greek myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-31
Season: 2026-10-07

1. Chef
   Method: Find the most expensive possible mistake and design it out first.
   Stance: Cuts scope.
   Temperament: Changes their mind out loud, mid-argument.
2. Sculptor
   Method: Label every part with its purpose, then delete the parts with no label.
   Stance: Adds one bold element.
   Temperament: Praises an idea, then takes it apart.
3. Roll-up operator (buyer; outerhaven) [buyer] [new]
   Method: Pain: Finds add-on targets one broker call at a time. Walks when: It ignores integration cost and whether owners stay. Opens up when: It shows which owners want to stay on and which want out.
   Stance: Checks cost and time.
   Temperament: Treats every rule as a challenge.
4. Daedalus (myth; Greek myth) [guest]
   Method: Design the way out of whatever you build.
   Stance: Speaks for the user.
   Temperament: Measures twice and says so.

Constraint: Works fully offline after the first load.
Task: Fit quiz: eight multiple-choice questions give which of three approaches suits the buyer and why.
```

Provider: claude. Model: claude-opus-5-5.
