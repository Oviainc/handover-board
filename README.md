# Handover Board

**A local-first day-end handover board for small teams: morning briefs written in English, French and Spanish, an interface in 76 languages, no account, no subscription.**

**Live tool:** https://oviainc.github.io/handover-board/

![Workflow: add the day's open items, items carry forward, morning brief out](assets/workflow.svg)

![Preview of the tool: a board with open item rows and age badges](assets/preview.svg)

## What we built

We built this board for the moment every small team knows: the day ends, some work is done, and some work still needs a home for tomorrow. When open items live in memory, in chat threads, or on paper, the quiet ones get lost. Here every open item sits on one board, with an owner and an age, until the work closes with a note.

With this tool, we:

- Open on a **fictional demo business**, Verano Studio, whose day-end handover carries five open items in English, French and Spanish with owners, ages and due flags already showing, and two items already closed with their notes, under a plainly labelled banner, so the morning brief already has something to work on; one click clears the demo permanently and starts empty
- Add an **open item** in seconds: the text, the owner name, the date added, and an optional due date
- Record a **next step** for every open item: set it when the item is added, or set, change, or clear it later from the open list; the step shows on the board, is counted in a By next step view, travels with the JSON backup, and is printed on the item's line in the morning brief, so the person taking over starts from an action, not a topic
- Record a **confirmation of receipt** for every open item: the person taking over confirms by name from the open list, the board stores the name and the date on the item, a By confirmation view counts the confirmed and the still unconfirmed, and the morning brief prints the confirmation on the item's line, so a handover is complete only when someone has confirmed it, not when it was written
- Record a **priority** for every open item: high, normal, or low, set when the item is added or changed in place from the open list; the priority shows on the board, is counted in a By priority view, travels with the JSON backup, and is printed on the item's line in the morning brief, with a count of the high items, so the person taking over starts with what cannot wait instead of re-ranking the whole list from scratch
- Let open items **carry forward day to day automatically**: the board always shows every open item, with no daily copying and no new list to start each morning
- Show the **age of every open item in days**, grouped by badge: fresh items read plainly, older items stand out in stronger badges, and the oldest items cannot hide
- Read open items **by owner** in a By owner view: every owner named on the record with their open count and share, the age of their oldest open item, and their overdue and high-priority counts, sorted by open count and then by oldest item, with items carrying no owner shown apart under their own line, so work carried by one name for too long, and work carried by no name at all, are both numbers at the handover
- Group open items **by age** in a By age view: fresh at up to two days, carried at three to six days, and stale at seven days or more, with the morning brief counting the stale items, so an item carried across many handovers reads as the chronic problem it is, not as a fresh note
- Group open items **by due date** in a By due date view: overdue, due today, due in the next 7 days, due later, and no due date set, each with its count and share of open items, so the whole board is read back against the deadlines agreed for it, and an item carrying no deadline stands in its own group instead of drifting unseen
- Read closed items **by time to close** in a By time to close view: every closed item grouped by how long it stayed open, closed the same day, in one or two days, in three to six days, or after seven days or more, each group with its count and share of closed items, and the average time to close read from the dates on the record, so the board is measured by what closes and how fast, not by what was written
- Read closed items **by owner** in a Closed by owner view: every closed item grouped by the owner named on it, each owner with their closed count, share of closed items, and average time to close read from the dates on the record, with items carrying no owner shown apart, so who actually closed work, and how fast, is a number at the handover, not only who still carries it
- Read every item **by month** in a By month view: every item grouped by the month it was added, newest month first, each month with its items added, how many are still open and how many have closed, and its share of all items, with items carrying no usable date shown apart, so volume and closure over time are numbers at the handover, not a single total that flattens them
- Read every item **by weekday** in a By weekday view: every item grouped by the weekday it was added, Monday to Sunday in fixed order, each day with its items added, how many are still open and how many have closed, and its share of all items, with items carrying no usable date shown apart, so which day hands work forward, and which day closes it, are numbers at the handover, not a single figure for the whole week
- Read every item **by year** in a By year view: every item grouped by the calendar year it was added, newest year first, each year with its items added, how many are still open and how many have closed, and its share of all items, with items carrying no usable date shown apart, so how one year stood against the next is a number at the handover, not a total across every year that hides the year where volume rose or closure slipped
- Flag items **due today** and items **overdue**, read from the due date on the record, so urgency comes from the board and not from memory
- Close an item only with a **closing note**: the board asks for the note, refuses an empty one, and keeps the note and the closing date on the record
- Keep **closed items visible** in a closed list, with their closing notes and closing dates, so the reason an item left the board can always be read back
- Compose a **morning brief** from the record only: the open item count, the items due today, the overdue items, the oldest open item with its age, and the full open list with owners, their priorities, their next steps, and their confirmations, ready to copy into a message or read aloud
- Work in the full OVIA language set from one **76-language picker**, with the morning brief built in English, French, or Spanish, in the language selected
- Export and import a **JSON backup** of everything, so the record can move to another device or be kept as a snapshot

## Who we built it for

Small teams who hand work over at the end of the day: service teams, studios, shops, field crews, clinics, offices, and any team where a task started by one person may be finished by another, and where the morning needs a clear answer to one question, what is still open.

## Languages, properly

The interface carries the full OVIA language set: a **76-language picker**, English as the source, the French and Spanish interface wording written by hand, and the other 73 languages running through the same translate flow as the OVIA site. The morning brief stays written in **English, French, or Spanish**, in the hand-set language chosen for it. Every label, flag, closing prompt, and the brief wording in each of those three languages are written in that language, not passed through word-for-word machine translation. The board switches as a whole, so a team can run the handover in the language the day is worked in.

## How the moat works

- **Your data accumulates here.** Every item we add, age, and close with a note makes the record more valuable. That growing, structured history of what stayed open and why it closed is a switching cost no blank list can match.
- **Language depth is the niche.** Global task tools often add languages as a thin translation layer. We wrote the full workflow, closing prompts, and morning brief in English, French, and Spanish from the start, and the interface carries 76 languages.
- **Carry-forward is the habit.** A board that brings yesterday forward on its own sits in the daily rhythm: end the day, start the day. A tool that sits in that rhythm stays.
- **The closing note compounds.** Every closed item carries its note and its date, so patterns become visible over time: which kinds of items linger, which owners carry the oldest work, and which due dates keep slipping.
- **Age is honest.** An item cannot look new by being copied onto a fresh list. The age on the board is counted from the date added, on the record, every day.
- **Priority is part of the record.** What cannot wait is written on the item itself, in one of three levels the whole team reads the same way, not held in the outgoing person's head. The high items stay visible in the By priority view and on their brief lines, and an item with no priority set reads as exactly that, so the incoming side never has to guess which item matters most.
- **Confirmation closes the loop.** A written item is only sent; it is handed over when the incoming side confirms it. The confirming name and the date sit on the same record as the owner and the next step, and the items nobody has confirmed stay visible in the By confirmation view, so nothing depends on a reply in a chat thread to prove the handover landed.
- **The next step is part of the record.** An open item that only names a topic still depends on memory for what happens next. Here the action sits on the same record as the owner and the due date, and an item without one is visible as exactly that in the By next step view, so the board shows not only what is open, but what is actually ready to hand over.
- **Deadlines are read back, not remembered.** A due date written on one item is only a flag until the board reads them all back: the By due date view groups the whole board by the dates on the record, so how much is already overdue, how much lands this week, and how much carries no date at all are numbers at the handover, and an item with no deadline is visible as exactly that instead of ageing quietly.
- **Ownership is read back, not assumed.** The owner written on an item is only a label until the board reads it back: the By owner view counts what each name actually carries, how old its oldest item is, and how much of it is already overdue or marked high, and it keeps the items with no owner in their own line, so an overloaded owner and an unowned item are both visible before the day starts, not discovered after it ends.
- **Age groups make the chronic visible.** A single age on a row is easy to skim past; the By age view groups the whole board, so the stale group, the items open seven days or more, is a number the team reads every day, and a board with no stale items says so plainly.
- **Closure is measured, not assumed.** A board can look busy while nothing finishes. The By time to close view reads every closed item back against the dates on its own record, so how long work actually stayed open, and whether that time is shrinking, are numbers at the handover instead of impressions.
- **Throughput is read back, not assumed.** Open load shows who still carries work; it never shows who finished it. The Closed by owner view reads every closed item back by the owner on it, with that owner's average time to close, so a name carrying the oldest open items and a name closing fastest are both visible before the next day is assigned.
- **Time is read back, not totalled.** A single total says how much work the board has ever held; it never says when it arrived or whether it closed. The By month view reads every item back by the month it was added, with its open and closed counts, so a busy month, a quiet month and a month where closure slipped are visible as themselves, month against month.
- **The week is read back, not averaged.** A single figure for the whole week says how much work arrived; it never says which day brought it or what that day left open. The By weekday view reads every item back by the weekday it was added, Monday to Sunday, with its open and closed counts, so a Friday that hands work into the weekend, a weekend day that carries it, and a quiet Tuesday are visible as themselves, day against day.
- **Years are read back, not totalled.** A total across every year says how much work the board has ever held; it never says which year brought it or what that year left open. The By year view reads every item back by the calendar year it was added, newest year first, with its open and closed counts, so a year where volume rose and a year where closure slipped are visible as themselves, year against year, with the seasons stripped out.
- **The brief travels.** The morning brief is plain text built from the record, so the board reaches people through the message tools a team already uses, and new users discover the board through the brief itself.

## Local-first and private

There is no account and no server. Everything is stored only in the browser's local storage on the device where it is used. Nothing is sent anywhere. Export a backup regularly, and import it on another device whenever needed.

## Use it

Open the tool, add the day's open items with owners before the day ends, and build the morning brief at the start of the next day. Close items as the work lands, with a short note each time. No sign-up step stands in the way.

## The managed version: Run It From One Desk

We built Handover Board as the free front door to **Run It From One Desk**, the OVIA system for running the day from a single place. The board stays free either way, and the record stays yours. When the handover outgrows a single board, the managed system takes the same rhythm over: open items, owners, next steps, confirmations, due dates, ages, and closing notes kept on one desk, the morning brief ready before the day starts, and the wider day, messages, documents, and follow-ups, run from the same place. The system is simply there when the work is better handed over.

## Licence

MIT, see `LICENSE`.
