# 2026-12-10: The Handover File

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-10: Front-end engineer · Creative coder · Retiring owner with no successor · Clockwork beetle" width="100%">

**Task:** Document checklist: the buyer's stage gives a list of documents to prepare before a deal or rollout, grouped and ticked off in the browser.

**Constraint:** Usable with one thumb on a phone.

**Season:** 2026-10-07

**Decision:** The page is a one-thumb checklist of the 32 documents a retiring owner needs before handing on the business.

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Front-end engineer. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Front-end engineer: The Handover File**\
First line on the screen: "What the next person needs to keep your doors open."\
Four groups: The people. The money. The name. The keys.\
Every row is a 56px tap target. The bottom bar holds the next group, so the thumb never reaches up.\
Ticks save to localStorage. No account, no email wall.\
I write all 32 item labels before I draw a single box.\
If a label needs two lines, I cut the label.

**2 · Creative coder: The Empty Chair**\
I storyboarded it. Frame one: a table, your chair at the head, empty seats.\
Each group you finish puts someone in a seat. Frame four: the head chair gets taken.\
I'm not sold that a checklist is the pain. Nobody loses sleep over a missing lease.\
They lose sleep over who sits in that chair.\
So the list is the floor. The chair is what they remember.\
One frame per state. No state without a frame.

**Retiring owner with no successor (buyer; outerhaven): Who Keeps Their Job**\
Start with my people. Not the accounts. My people.\
Who holds the big customers. Who knows the old machine. Whose contract says what.\
I've had three firms ring me. Every one said "multiple" in the first minute. I hung up.\
If this says "exit value" anywhere, I'm gone.\
If my accountant can read it on her phone in the car, I'll send it to her.\
Two minutes. That's what I've got between deliveries.

**Clockwork beetle (creature; invented): Run Without Winding**\
Wind me once. Count how far I go before I stop.\
Do the same to the shop. Each tick adds days the place runs without the owner's hand.\
Start the counter at whatever is honest. Most start low.\
Tick "key supplier contacts written down" and watch it climb from 3 days to 11.\
The list stops being homework. It becomes a measure.\
I'll argue the other side too: perhaps the owner is the part that should be left out.

### Clash

**2 · Creative coder:** Retiring owner, you said people first. That's my point. A list of documents won't touch that fear. The chair does.

**Retiring owner with no successor (buyer; outerhaven):** I don't need a cartoon of my staff. I need to know which of their contracts dies when I sell. That IS the fear. Write it down.

**4 · Clockwork beetle:** Front-end engineer, take the chair out and put my counter in. One number, "days it runs without you," at the top of the screen.

**1 · Front-end engineer:** Fine, the counter goes in. It sits in the bottom bar, at thumb height, under the group name. Same weight as the label.

**Retiring owner with no successor (buyer; outerhaven):** And show me the other way out. My foreman asked if the staff could buy it over time. Put that next to the outside sale. Same numbers for both. Not on a separate screen.

**4 · Clockwork beetle:** Then run them both cold. Profit 120,000 a year. Price 400,000. Outside buyer pays on the day, but one deal in three falls through, and you've paid 15,000 in fees for nothing. Staff route pays 80,000 a year for five years from profit. Cut profit 30% and that drops to 56,000 a year. It runs past seven years before you're paid.

**1 · Front-end engineer:** Creative coder, AI reads the staff contracts and the lease and flags every change-of-control clause. That cuts the accountant's prep from about 40 hours to 8, and the fee drops from 15,000 to roughly 4,000. That's what gets lost if the deal dies. The chair animation comes out to keep the page under 60KB.

**2 · Creative coder:** Then put one frame back. When the last group is done, the head chair empties and the counter reads "runs without you." Four states, under 2KB of SVG. Stripping the only moment they'll remember is wrong.

**Retiring owner with no successor (buyer; outerhaven):** Beetle, your counter opens at 3 days. You show me 3 days and I close the tab. I built this place over thirty-one years.

**4 · Clockwork beetle:** Then 3 days is the truth. Hide it, and you find out from a buyer's accountant instead of from your own.

### Decision

The page is a one-thumb checklist of the 32 documents a retiring owner needs before handing on the business. It opens with their staff. It shows how many days the business runs without them, and sets a sale to the staff next to an outside sale, using the same numbers for both.

Concept: The Handover File

- Front-end engineer: the four groups, 56px rows, the bottom bar that holds navigation and the counter, localStorage ticks, and copy written first.
- Creative coder: one end state only. When all four groups are ticked, an empty head chair and the line "The next person can sit here." Four storyboarded states, 2KB of inline SVG.
- Retiring owner with no successor: "The people" is group one. The two qualifying questions are "How many people work for you?" and "How long have you been trading?" The words "exit," "multiple," and "investor" are banned from the page. A forward button sends a plain-text list to their accountant.
- Clockwork beetle: the "days it runs without you" counter, a staff-sale panel beside the outside-sale panel, and the bad case shown on both.
- Lost arguments: The creative coder lost the full chair animation. It added 40KB and gave the owner nothing to act on. The beetle's counter also stays at its honest starting value, and the owner has not accepted that. This stays open. The page shows the low number with the line "Most owners start here" and does not soften it.
- Bad case: The test used profit down 30%, one outside deal in three falling through, and 15,000 in fees. AI contract review, signed off by the owner's named accountant, cuts the lost fees to about 4,000. The staff route stretches from 5 years to just over 7 but keeps paying. The page holds. It shows both routes with the stretched term in the same font size as the expected term.

### Build notes

1. Write `copy.json` first. It holds 32 item labels across four groups, each 48 characters or fewer, plus the two qualifying questions. Run a grep check that fails the build on "exit," "multiple," "investor," or "flip."
2. Build `index.html` as one file under 60KB. Use a fixed bottom bar 72px tall holding the group name, the counter, and the next button. Each item adds a set number of days to the counter, stored in `data-days`. Tick state is saved to localStorage under `handover-v1`.
3. Add the two-route panel after group two. It takes inputs for yearly profit and price. A toggle applies a 30% profit drop to both routes. Show "AI reads contracts: about 4,000, reviewed by your accountant" against "Manual prep: about 15,000," and show the fee lost if a deal falls through under each.

**Guest:** Clockwork beetle (creature; invented). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-10
Season: 2026-10-07

1. Front-end engineer
   Method: Write the copy before the layout.
   Stance: Guards execution quality.
   Temperament: Agrees fast, then quietly does it their own way.
2. Creative coder
   Method: Storyboard every change of state.
   Stance: Questions the brief.
   Temperament: Defends the first idea in the room.
3. Retiring owner with no successor (buyer; outerhaven) [buyer] [new]
   Method: Pain: Wants out but fears for staff and the name on the door. Walks when: It sounds like private equity buying to strip and flip. Opens up when: You talk about carrying on what they built and keeping the team.
   Stance: Plans how it reaches people.
   Temperament: Gets louder the more sure they are.
4. Clockwork beetle (creature; invented) [guest]
   Method: Wind it once and watch how far it runs without help.
   Stance: Pushes for a less expected result.
   Temperament: Argues the opposite side to test an idea.

Constraint: Usable with one thumb on a phone.
Task: Document checklist: the buyer's stage gives a list of documents to prepare before a deal or rollout, grouped and ticked off in the browser.
```

Provider: claude. Model: claude-opus-5-5.
