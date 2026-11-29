# 2026-11-29: Denial Code First

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-11-29: Furniture maker · Printmaker · Revenue cycle manager · Ada Lovelace" width="100%">

**Task:** Benchmark checker: the buyer's own figures sit next to typical ranges they can edit, with each gap marked ahead, level, or behind.

**Constraint:** One column only.

**Season:** 2026-10-07

**Decision:** The page takes the buyer's denial counts by reason and payer and their logged rework minutes, places them in one column beside editable typical ranges marked Ahead, Level, or Behind, and turns each Behind into staff hours per month and a...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Furniture maker. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Furniture maker: Rework Ledger**\
Build it with a real remit export, not sample rows.\
One column, each row one denial reason.\
Their count, their minutes, then the range.\
Gap times claims times minutes gives hours per month.\
Two questions: claims per month, and months above range.\
I want the cost of the build before I say more.

**2 · Printmaker: Row Blocks**\
Five parts, cut once, reused down the page.\
Reason label. Your figure. Range with an edit pencil. Mark. Hours.\
Mark is a word: Ahead, Level, Behind. No colour alone.\
The user should change a range in one tap and see the mark flip.\
Show me it flipping before anyone calls it done.

**Revenue cycle manager (buyer; voxxy): Denial Code First**\
Open on the denial reasons I already track. CARC 197, 16, 50, 4, 252.\
Then my rework hours, from my log.\
Bold part: split every reason by payer, indented underneath.\
That is where my week goes. One plan denies auths the others approve.\
A page that averages payers together is a page I close.

**4 · Ada Lovelace: One Gap That Repeats**\
Cut to five reasons and the hours line. Drop the other metrics.\
Then ask what the checker becomes in month two.\
If they paste next month's file, the same rows show which gap held.\
A gap that repeats is a staffing cost. A gap that closes is noise.\
Build for the second paste, not the first.

### Clash

**3 · Revenue cycle manager:** Ada, you cut payers to save rows, and that is the one thing that keeps me reading. Our Medicaid plan denies 197 at triple the commercial rate. The payer rows stay.

**4 · Ada Lovelace:** Then I'll argue the other side: a "typical range" for one payer's 197 rate is a number nobody publishes. Put a range on the reason, and let your own payer split sit under it with no range at all.

**2 · Printmaker:** Furniture maker, show me one row built. One column at phone width. If "yours 11%" and "range 5–8%" wrap, the mark lands under the wrong number.

**1 · Furniture maker:** Built at 360 pixels with a 12,000-claim month, 1,320 denials. One line fits: reason, yours, range, mark. Payer rows indent 16 pixels below. Two days of work, half a day for the edit control.

**3 · Revenue cycle manager:** Fine. But minutes stay mine. We log 31 minutes per reworked denial. Put a "typical" next to that and you are telling my director we are slow.

**4 · Ada Lovelace:** Furniture maker, the shortcut. Same inputs, two paths. A flat $9,000 a month for denial work, or 10% of overturned dollars. With a model reading the 835 codes and drafting appeals, rework drops from 31 to 12 minutes. That is 418 hours a month back, and a coder still signs each appeal.

**1 · Furniture maker:** Bad case. Volume halves to 660 denials, overturn falls from 50% to 25%, $180 average recovered. Share path pays $2,970 a month and the buyer risks nothing. Fee path stays at $9,000 for less work. Hours saved fall to 209, still more than one FTE. The share holds. The fee does not.

**2 · Printmaker:** Revenue cycle manager, tap the 197 range and set it to 3–6%. Your mark goes from Level to Behind. Is that the moment you forward it.

**3 · Revenue cycle manager:** That is the moment. And it only lands because the Medicaid row sits under it showing where the 197s come from.

**4 · Ada Lovelace:** It lands until your director asks what range the Medicaid row is measured against and the answer is blank. I still say a blank reads as a gap in the page.

### Decision

The page takes the buyer's denial counts by reason and payer and their logged rework minutes, places them in one column beside editable typical ranges marked Ahead, Level, or Behind, and turns each Behind into staff hours per month and a fee-versus-share comparison with the bad case shown.

Concept: Denial Code First

- Furniture maker: built with a real 12,000-claim remit file, the hours formula, and two questions: claims per month and months above range.
- Printmaker: five reusable row parts, word marks in place of colour alone, one-tap range edit that flips the mark live.
- Revenue cycle manager: opens on their five tracked CARC reasons, payer rows indented under each reason, their own 31 minutes with no benchmark beside it.
- Ada Lovelace: scope cut to five reasons, a "paste next month" slot that marks which gaps repeated, the fee-versus-share block with AI rework savings.
- Printmaker lost the case for a range on rework minutes, because the buyer would read it as a charge against their team. Ada's objection to payer rows without ranges stays open. The rows ship with the label "your split, no published range" and the team will check with the buyer's director whether that blank reads as missing data.
- Bad case: denials halved to 660 and overturn rate halved to 25%. The share path drops to $2,970 a month and still saves 209 staff hours. The flat fee stays at $9,000 against less work. The page holds on the share path and shows the fee path failing next to it.

### Build notes

1. Parse a pasted 835 or CSV into five CARC reason rows with payer sub-rows. Each row is one line at 360 px: reason, yours, range (editable, pencil icon), mark word, hours per month.
2. Compute hours as (your rate − range top) × claims × logged minutes ÷ 60. Below the rows, stack the fee path ($9,000 flat) over the share path (10% of overturned dollars). Each path shows base case and bad case (volume ÷ 2, overturn ÷ 2). Add a footnote naming the coder who signs each AI-drafted appeal.
3. Add a "paste next month" field that keeps last month's marks in localStorage. Tag each row "repeated" or "closed". Ask the two qualifying questions only after the first result shows.

**Guest:** Ada Lovelace (historical; died 1852). The method is drawn from public-domain history, myth, or literature, or invented. The guest never speaks as the figure, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-11-29
Season: 2026-10-07

1. Furniture maker
   Method: Prototype in the final material.
   Stance: Checks cost and time.
   Temperament: Hoards evidence before saying anything.
2. Printmaker
   Method: Build a kit of parts, then assemble.
   Stance: Speaks for the user.
   Temperament: Asks for a demonstration before any opinion.
3. Revenue cycle manager (buyer; voxxy) [buyer] [new]
   Method: Pain: Staff time drains into prior authorisations and denials. Walks when: It ignores how payers behave in practice. Opens up when: It starts from the denial reasons and rework hours they already track.
   Stance: Adds one bold element.
   Temperament: Defends the first idea in the room.
4. Ada Lovelace (historical; died 1852) [guest]
   Method: Imagine what the machine could do beyond its first job.
   Stance: Cuts scope.
   Temperament: Argues the opposite side to test an idea.

Constraint: One column only.
Task: Benchmark checker: the buyer's own figures sit next to typical ranges they can edit, with each gap marked ahead, level, or behind.
```

Provider: claude. Model: claude-opus-5-5.
