# 2026-12-16: The Exclusivity Clock

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-16: Florist · Glassblower · Independent sponsor · Hydra" width="100%">

**Task:** Time-back calculator: weekly hours on manual tasks and an hourly cost give the hours and money an automated step would return.

**Constraint:** Explainable in one sentence at the top of the page.

**Season:** 2026-10-07

**Decision:** The page takes a sponsor's weekly hours on four deal tasks and their hourly cost, and shows the net hours and dollars an automated step returns before exclusivity ends, with the cost of a dead deal under each path.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Florist. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Florist: The Exclusivity Clock**\
The brief, as a question: how many hours a week does the sponsor lose to work a machine can do, before the window shuts.\
One answer, in one number, at the top. The evidence sits under it.\
Inputs: weekly hours on each manual task, hourly cost, weeks left in exclusivity.\
Output: hours returned, dollars returned, and both carried to the exclusivity date.\
Every step of the math sits on the page, folded shut, one click open.\
No figure goes in until I have seen where it came from.

**2 · Glassblower: Seller File In, LP Package Out**\
Before: the seller emails a scanned P&L at 11pm.\
After: the sponsor sends a clean package to an LP who decides in a week.\
The calculator sits between those two. That's the pipe.\
Inputs run in the order the work runs: receive, clean, model, send.\
Hours per stage. Rate. Done.\
Skip a stage and it cracks at the joint.

**Independent sponsor (buyer; outerhaven): The Gap Line**\
Sketch. EV $18M. Senior debt $9M. Seller note $2M. Committed equity $1.5M. Gap $5.5M.\
My week: 12 hours cleaning seller numbers, 8 answering LP questions, 5 rerunning the model.\
That's 25 hours I'm not on the phone closing the $5.5M.\
Put that against my LOI date and I'll read it.\
Call me a "deal source" and I close the tab.\
And nobody contacts my seller.

**4 · Hydra: What Grows Back**\
Cut the cleaning hours and two heads rise: the review, and the seller's next file.\
The page counts both. Net hours, never gross.\
Then it says where the returned hours go: to equity calls.\
I wager the sponsor cares less for dollars than for calls.\
Show twelve calls a week. That number has teeth.

### Clash

**2 · Glassblower:** Florist, four tasks in a list is a form. The sponsor thinks seller file in, LP package out. Order it that way or they quit at field two.

**1 · Florist:** Glassblower, same four inputs, your order. I take that. I won't take a blank field without a default, and I don't have their typical numbers yet.

**3 · Independent sponsor:** Florist, defaults: 12, 8, 5, $350 an hour. Most of us price our time off the fee we'd take at close. And keep "broker" off the page.

**4 · Hydra:** Sponsor, your 12 cleaning hours. AI takes them to 3, then your CPA reviews for 2. That's 7 back, not 9. I wager the gross figure loses you on the second visit.

**3 · Independent sponsor:** Hydra, fine, net. 7 + 4 + 3 is 14 hours. At $350 that's $4,900 a week. Eleven weeks to my exclusivity date, $53,900. That's the line.

**2 · Glassblower:** Sponsor, and after the line, you send it to—

**3 · Independent sponsor:** My co-investor. So it has to read like my deal, with my numbers, and outerhaven's name small at the bottom.

**4 · Hydra:** Florist, the shortcut. Usual path: sponsor pays a $45k QoE up front. Other path: AI-prepped financials cut the QoE scope to $25k, outerhaven funds it against a share of the equity check, repaid at close. Same inputs. My head says the second one is what gets forwarded.

**1 · Florist:** Hydra, bad case first. Close slips six months, then dies, so 37 weeks. Usual path: $45k gone, plus 25 × 37 × $350, $323,750 of time. Shortcut: $0 cash to the sponsor, outerhaven absorbs $25k, time 11 × 37 × $350, $142,450. Hours halve to 7 back, still $2,450 a week net of review. It holds.

**4 · Hydra:** Florist, then put the 14 hours as calls in the headline. Wager my next head the calls line is the one they quote.

### Decision

The page takes a sponsor's weekly hours on four deal tasks and their hourly cost, and shows the net hours and dollars an automated step returns before exclusivity ends, with the cost of a dead deal under each path.

Concept: The Exclusivity Clock

- Florist: one-sentence answer at the top, every formula folded open beneath it, no figure without a source line.
- Glassblower: inputs ordered as the work runs, seller file in, clean, model, LP package out, with a "send to co-investor" view at the end.
- Independent sponsor: defaults of 12, 8, 5 hours and $350, the equity gap and exclusivity date as the only two qualifying questions, no "broker" or "deal source" in the copy.
- Hydra: net hours after review, and the shortcut shown beside the usual path with the same inputs.
- Hydra lost the calls headline. No data supports a calls-per-hour conversion, so calls show as a secondary line the user sets. That argument stays open until there is usage data.
- Bad case: tested a six-month slip followed by a dead deal, and a halving of task hours. The usual path loses $45k cash and $323,750 of time. The shortcut loses $0 cash and $142,450 of time. Halved hours still return $2,450 a week net of review. The page holds.

### Build notes

1. Build one HTML file. Row 1 is the sentence: "Enter your weekly hours on manual deal work and your hourly cost to see the hours and dollars an automated step returns before your exclusivity ends." Below it go four stage inputs with defaults 12/8/5 hours and $350, then equity gap ($) and weeks to exclusivity end.
2. Compute net hours as gross hours cut minus review hours, with review defaulted to 2 per week. Show a two-column table, Usual path and Shortcut, with cash at risk, time cost to close, and time cost if the deal dies after a 26-week slip. Include the note: "Financial outputs reviewed and signed by your CPA."
3. Add a "Copy for co-investor" button that exports the sponsor's numbers, deal name field, and the gap line as plain text. outerhaven appears only in a one-line footer, with no seller contact field anywhere on the page.

**Guest:** Hydra (creature; Greek myth). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-16
Season: 2026-10-07

1. Florist
   Method: Translate the brief into a question, then answer only the question.
   Stance: Guards execution quality.
   Temperament: Hoards evidence before saying anything.
2. Glassblower
   Method: Ask what the user does just before and just after, and design for both.
   Stance: Questions the brief.
   Temperament: Impatient; cuts people off mid-sentence.
3. Independent sponsor (buyer; outerhaven) [buyer] [new]
   Method: Pain: Has the deal but not the equity to close it. Walks when: It treats them like a broker or tries to take the deal. Opens up when: You respect their deal and bring capital that keeps them in control.
   Stance: Plans how it reaches people.
   Temperament: Answers questions with sketches and numbers.
4. Hydra (creature; Greek myth) [guest]
   Method: For every problem you cut, check what grows back.
   Stance: Pushes for a less expected result.
   Temperament: Turns every disagreement into a wager.

Constraint: Explainable in one sentence at the top of the page.
Task: Time-back calculator: weekly hours on manual tasks and an hourly cost give the hours and money an automated step would return.
```

Provider: claude. Model: claude-opus-5-5.
