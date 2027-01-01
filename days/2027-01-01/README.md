# 2027-01-01: Seat Stack

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2027-01-01: Calligrapher · Packaging designer · Merchant banker · Ada Lovelace" width="100%">

**Task:** Hire or automate calculator: a role's salary, ramp time, and workload against a tool's cost give the cheaper path at 6, 12, and 24 months.

**Constraint:** Still makes sense in 10 years: no trends.

**Season:** 2026-10-07

**Decision:** The page takes a role's loaded cost, ramp, and workload, plus a tool's setup, fee, and review hours, and draws three paths on one time line with cost per placed deal at 6, 12, and 24 months.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Calligrapher. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Calligrapher: One Stroke, Three Marks**\
I asked my niece what this was for. She said, "So you know if you should get a person or a machine." That is the whole page.\
One horizontal stroke for time. Three marks on it: 6, 12, 24 months.\
Two paths run under it. The line gets thicker wherever money goes out.\
Where the two lines cross, that is the answer. If I can't draw the crossing, we don't ship.\
Then two questions, no more: how many deals a year, and how long the seat has been empty.

**2 · Packaging designer: Load-Bearing Label**\
Early in the studio we shipped a box that closed perfectly on the bench. It split on the first truck because nobody had put weight in it.\
Salary alone is the empty box. The page asks for loaded cost, ramp months, and hours of workload.\
The tool path carries its real weight too: setup, the monthly fee, and the hours a person spends checking its output.\
The result reads like a label. Three numbers and one verdict on the front. Every assumption printed on the back panel.

**Merchant banker (buyer; outerhaven): Show Me the Stack**\
First, "cheaper." Cheaper how? Cash out the door, or cost per deal placed? I need that settled before anything else.\
I don't read salaries. I read who funds what. Fixed, variable, at-risk. Stack each path like a deal.\
The last vendor sent me a savings figure with nothing under it. I closed the tab.\
If the person deciding has none of their own budget in the path, the path is a wish.\
Show it per deal placed. That's the number nobody expects, and it's the one I'd forward.

**4 · Ada Lovelace: The Second Job**\
The brief sets a person against a tool. I want to test that pair before we draw it.\
A tool that reads an information memorandum can also sort the next hundred.\
So I ask what it does after its first task, and whether that is worth a line on the page.\
There is a third path too. Tool plus reviewer, with the reviewer paid from the deals that close.

### Clash

**3 · Merchant banker:** Calligrapher, define "cheaper path" before you draw it. Cash by month 6 and cost per placed deal give opposite answers in a slow year.

**1 · Calligrapher:** Then both go on the drawing. Cash is the stroke, and cost per deal sits in small type under each mark. If it needs a second chart, it's a second page, and that page never gets read.

**2 · Packaging designer:** Banker, I had a client who wanted the price on the front and the ingredients hidden. Returns doubled inside a quarter. Your stack goes on the face of the label, or they won't trust the verdict.

**4 · Ada Lovelace:** Banker, your stack only shows two paths. Add a third: the tool reads the memoranda, and a named reviewer signs off for a small draw plus a share of fees on placed deals. Same inputs as the other two.

**3 · Merchant banker:** Define "share." Share of our fee, or of deal size? Fee, fine. And the reviewer takes a lower draw in exchange. That's their skin in it. Without that I walk.

**2 · Packaging designer:** Drop test, all three paths. Salary 120k loaded to 156k, four months' ramp. Tool 2k a month, 15k setup, 20 review hours at 150. At 24 months that's hire 312k, tool 135k. Halve deals from 24 to 12 and at 12 months the hire costs 13k a deal and the tool 6.3k. Double the tool fee and it reaches 183k, still under. Slip the hire's ramp six months and you pay 78k for half a desk.

**4 · Ada Lovelace:** Calligrapher, put the second job on the stroke too. The tool sorting the deal pipeline is worth more than the hours it saves.

**1 · Calligrapher:** I can't draw a benefit nobody has measured. It stays off the line until the user can type a number for it.

**4 · Ada Lovelace:** Then the page undercounts the machine every time, and the hire always looks closer than it is.

### Decision

The page takes a role's loaded cost, ramp, and workload, plus a tool's setup, fee, and review hours, and draws three paths on one time line with cost per placed deal at 6, 12, and 24 months.

Concept: Seat Stack

- Calligrapher: one horizontal stroke with marks at 6, 12, and 24 months, a visible crossing point, and two qualifying questions (deals per year, months the seat has been empty).
- Packaging designer: loaded cost and review hours as required inputs, a front-panel result with three numbers and one verdict, and an assumptions panel under it.
- Merchant banker: each path stacked as fixed, variable, and at-risk, a cost-per-placed-deal line under each mark, and a definitions row for "cheaper" and "share."
- Ada Lovelace: the third path, where the tool does the first read of each memorandum and a named reviewer signs off on a reduced draw plus a share of fees on placed deals.
- Lost: Ada Lovelace lost the second-job line because it has no user input behind it and cannot be drawn. It stays out until the page can ask for a measured figure. The disagreement remains open.
- Bad case: halved deal volume, a doubled tool fee, and a six-month ramp slip were run on all three paths. The tool and shared-reviewer paths stay under the hire at every mark. The shared-reviewer path holds best when deals slip, because the reviewer's share pays out only on placed deals. The page holds.

### Build notes

1. Build one HTML file with an SVG time line at 0 to 24 months. Each of the three paths is drawn as a stacked band of fixed, variable, and at-risk cost. The crossing point is labelled in months.
2. Add a "Bad case" toggle that halves deals, doubles the tool fee, and adds six months to ramp. It redraws all three paths using the same inputs and shows the shifted crossing point beside the original.
3. Put the two qualifying questions under the result. Multiply "months the seat has been empty" by monthly loaded cost and show that figure as cost already paid. Print the review line as fixed text: "First read by the tool. Sign-off by a named reviewer."

**Guest:** Ada Lovelace (historical; died 1852). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2027-01-01
Season: 2026-10-07

1. Calligrapher
   Method: Ask a child to explain what it is for.
   Stance: Plans how it reaches people.
   Temperament: Will not accept a plan they cannot draw.
2. Packaging designer
   Method: Work in silence for the first ten minutes before any music or talk.
   Stance: Guards execution quality.
   Temperament: Tells a story from the workshop instead of arguing.
3. Merchant banker (buyer; outerhaven) [buyer] [new]
   Method: Pain: Needs placeable deals with a clear capital stack. Walks when: The sponsor has no money of their own in the deal. Opens up when: The sponsor has skin in the game and the stack is laid out.
   Stance: Pushes for a less expected result.
   Temperament: Will not go on until a word is defined.
4. Ada Lovelace (historical; died 1852) [guest]
   Method: Imagine what the machine could do beyond its first job.
   Stance: Questions the brief.
   Temperament: Sides with whoever is losing.

Constraint: Still makes sense in 10 years: no trends.
Task: Hire or automate calculator: a role's salary, ramp time, and workload against a tool's cost give the cheaper path at 6, 12, and 24 months.
```

Provider: claude. Model: claude-opus-5-5.
