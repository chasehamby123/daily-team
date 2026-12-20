# 2026-12-20: The Callback Clock

[Today](../../README.md) · [Archive](../../ARCHIVE.md)

<img src="team.png" alt="Team for 2026-12-20: Librarian · Stonemason · Insurance agency owner · Phoenix" width="100%">

**Task:** One-pager builder: a few fields about the buyer's opportunity give a clean printable one-page summary they can send on.

**Constraint:** System fonts only.

**Season:** 2026-10-07

**Decision:** The page takes leads per month and months the callback gap has run, pre-fills shared-lead share, minutes to first call, close rate, and commission from defaults the owner overwrites, and prints a one-page summary that shows policies lost...

## Asset

<a href="artifact-1.html"><img src="artifact-1.png" alt="Screenshot of artifact-1.html" width="100%"></a>

[artifact-1.html](artifact-1.html), led by Librarian. Model: claude-opus-5-5.

## The session

### Pitch

**1 · Librarian: The Callback Clock**\
I wrote the help text first. It ran to nine lines, and then I measured it again and it was eleven.\
So I cut the fields until each label is its own help: "Leads last month." "Minutes until the first call, on a normal Tuesday."\
The printed page is one lead's first hour, drawn as a clock face. Minute 1, minute 5, minute 30. Each wedge goes grey as the lead cools.\
Under the clock, one number: policies lost per month, and what that becomes over twelve months of renewals.\
Owners will expect a bar chart. They will get a clock they can hand to a partner without explaining it.

**2 · Stonemason: Checked Against the Book**\
In the yard we had one rule for a dry wall. Every stone touches two below it. The wall failed only where someone bent that rule for a pretty stone.\
My rule here is that every figure on the page must be one the owner can check in their own CRM before they forward it.\
Leads, minutes to first call, close rate. Those three pass the rule.\
Commission per policy fails it. That is an estimate, so the page prints it in grey with "your figure" beside it.\
This page gets forwarded to a business partner, a carrier rep, or a banker. The footer prints where each number came from.

**3 · Insurance agency owner: Seconds, Agent Still Holding the Phone**\
I buy four hundred leads a month. My producers call back in forty minutes when it's quiet and three hours when it isn't.\
By then somebody else has quoted them.\
The last vendor sold me a dialer that left voicemails at nine at night. I got a complaint letter and I cancelled.\
So the page shows this. A lead hears from us in seconds. A licensed agent picks up on the transfer. Consent is on file.\
If it says "automated" or "AI caller" anywhere in big type, I don't forward it to my producer.

**4 · Phoenix: The Ash Report**\
The clock is lovely. It is also a lie of omission.\
Burn the summary and start from what is left in the CRM: the leads that came in, were never reached, and were sold to four other agencies the same minute.\
The page is last month's loss, itemised, then rebuilt as next month with the gap closed.\
Speed is part of the pain. Shared leads are the rest of it, and the brief does not mention them.\
One field more, and the page stops flattering the owner.

### Clash

**4 · Phoenix:** Librarian, the clock is the best picture on this table, and it tells the wrong story when half the leads were sold to five agencies before your minute 1. Ask what share of leads are shared.

**1 · Librarian:** Phoenix, that makes three qualifying questions. I counted twice. Leads per month and months the gap has run are the two that tell us if a call is worth it. A third one is a form.

**3 · Insurance agency owner:** Librarian, I'm with the bird on this. Half of my four hundred are shared internet leads. If this page tells my partner speed fixes everything, he finds out by March that it doesn't, and then he stops believing the page.

**2 · Stonemason:** Owner, a client once asked me to waterproof a wall, and the water was coming up from the ground the whole time. Your lead-source column already holds the shared count. Pre-fill a 50% split with "change to yours." Then it is a figure you can check, and the form still asks two questions.

**4 · Phoenix:** Stonemason, then let the machine read the CRM export and fill all of it. It can also answer the first call. Four hundred leads at four minutes of dialing each is 26 agent hours a month gone, and the voice does that part in eight seconds.

**3 · Insurance agency owner:** Phoenix, the voice says it's calling for my agency. It asks two questions and hands the call live to a licensed agent. My compliance lead signs the consent wording. If any of that is missing, it's a robocaller and I'm out.

**2 · Stonemason:** Librarian, put two paths on the same inputs. The usual one is a flat $900 a month. The other is 15% of first-year commission on policies the fast callback touched, and nothing on renewals.

**1 · Librarian:** Stonemason, I ran it twice. At the base case of 400 leads, contact rises from 30% to 60%. With a 20% close rate on contacts and $168 commission, that is 24 policies, or $4,032 a month. In the bad case, leads halve to 200 and contact only rises to 45%. That is 6 policies and $1,008. The flat fee clears by $108. The share costs $151 and clears by $857. We go bold on the share only.

**3 · Insurance agency owner:** Stonemason, a share sounds fine until the vendor wants to audit my book. Cap it at twelve months, and the page has to say so in the same size type as the price.

**4 · Phoenix:** Librarian, a pre-filled 50% still hides the ash. An owner who leaves the default has told you nothing, and you will call him as if he had.

### Decision

The page takes leads per month and months the callback gap has run, pre-fills shared-lead share, minutes to first call, close rate, and commission from defaults the owner overwrites, and prints a one-page summary that shows policies lost per month and over twelve months, the fast-callback fix with a licensed agent on the transfer, and the flat-fee and commission-share paths side by side with the bad case for each.

Concept: The Callback Clock

- Librarian: the clock face of one lead's first hour, labels that need no help text, and the cap of two qualifying questions.
- Stonemason: every figure tagged "from your CRM" or "your estimate" in the footer, the pre-filled 50% shared-lead split, and the two payment paths on the same inputs.
- Insurance agency owner: the call flow printed as agency name, two questions, live transfer to a licensed agent, and consent wording signed by the compliance lead. The words "automated" and "AI caller" are out. The 12-month cap on the share is printed at price size.
- Phoenix: the "Last month" column built from unreached leads, the shared-lead line in the result, and the 26 agent hours a month counted as saved.
- Phoenix lost the shared-lead question. A third question costs more completions than it returns, and the default is visible and editable. Phoenix's point that an unchanged default reads as no answer is still open.
- Bad case: at 200 leads and a contact lift of 30% to 45%, the page shows 6 policies and $1,008 a month. The flat $900 fee holds by $108 and the 15% share holds by $857. The page holds and leads with the share path.

### Build notes

1. Set the font stack to `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` for text and `ui-monospace, Menlo, Consolas, monospace` for figures. Draw the clock as inline SVG with 4 wedges at minutes 1, 5, 30, and 60. Add `@page { size: letter; margin: 0.5in }` and test that the summary fits one sheet in Chrome and Safari print preview.
2. Build two required inputs, `leads_per_month` and `months_gap_running`, and four pre-filled inputs: shared share 50%, minutes to first call 40, close rate 20%, commission $168. Each pre-filled field is marked "change to yours." Store an `edited` flag per field and print "default used" beside any figure the owner left unchanged.
3. Compute both payment paths from the same inputs: $900 flat, and 15% of first-year commission capped at 12 months. Print the base case and the bad case (leads halved, contact 45%) in a 2×2 table. Print the 26-hours-saved line under it. Name the compliance sign-off line "Consent wording approved by: ______" in the footer.

**Guest:** Phoenix (creature; myth and folklore). The method is drawn from public-domain history, myth, or literature, or invented. The guest speaks in character in original words, never quoting the source, and nothing here is endorsed by anyone.

## Team

```text
Team for 2026-12-20
Season: 2026-10-07

1. Librarian
   Method: Write the help text, then change the design until the help text is not needed.
   Stance: Pushes for a less expected result.
   Temperament: Measures twice and says so.
2. Stonemason
   Method: Set one rule, follow it strictly, and note where it fails.
   Stance: Plans how it reaches people.
   Temperament: Tells a story from the workshop instead of arguing.
3. Insurance agency owner (buyer; voxxy) [buyer] [new]
   Method: Pain: Leads go cold before an agent calls back. Walks when: It sounds like a robocaller or a compliance risk. Opens up when: Agents stay in the loop and new leads hear back in seconds.
   Stance: Guards execution quality.
   Temperament: Sides with whoever is losing.
4. Phoenix (creature; myth and folklore) [guest]
   Method: Burn the old version and rebuild from what is left.
   Stance: Questions the brief.
   Temperament: Praises an idea, then takes it apart.

Constraint: System fonts only.
Task: One-pager builder: a few fields about the buyer's opportunity give a clean printable one-page summary they can send on.
```

Provider: claude. Model: claude-opus-5-5.
