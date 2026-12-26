---
title: "Machine maintenance logs: from notebook to digital"
description: "Move machine maintenance logs from a notebook to a simple digital record: what to log, who logs it, and how to use the history to plan and prevent breakdowns."
date: 2026-12-27
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-27
email_thread: "1a2b01cfb993d86a"
last_reply_id: "1a2b01cfb993d86a"
---

The spindle on VMC-4 starts making a noise again. The maintenance fitter says, "This happened before, maybe two or three months ago. We changed something." Nobody is sure what. The answer is in a notebook in the maintenance room, somewhere between oil stains and pages torn out for a phone number. By the time someone finds it, the machine has been down half a day.

Most machine shops keep some kind of maintenance log. Often it is a notebook, a register, or the memory of one experienced fitter. It works while the shop is small. As machines, shifts and people grow, the notebook stops answering the questions that matter: how often does this machine break down, what fixed it last time, and which machine needs attention before it fails?

This article explains how to move machine maintenance logs from notebook to digital, step by step, without buying a big system or changing how your maintenance team works overnight.

## Why the maintenance notebook stops working

- **History is hard to find.** To see what happened to one machine, someone reads page after page.
- **Entries are incomplete.** "Machine repaired" says nothing about the cause, the part changed or how long it took.
- **Production and maintenance tell different stories.** The operator records the machine as stopped for three hours. The fitter's notebook says one hour. Nobody records the waiting in between.
- **Planned work is forgotten.** Oil changes, filter cleaning and lubrication depend on someone remembering.
- **Knowledge stays with one person.** When the senior fitter is on leave, the team starts from zero.

A digital log does not fix machines. It makes the history easy to find, easy to add up and hard to lose.

## Step 1: Decide what every maintenance entry must record

Keep it short. A log that asks for twenty fields will not be filled. For each breakdown or repair, record:

1. **Machine:** the machine number as written on the machine.
2. **Date and time the problem started:** when the machine stopped or the problem was noticed.
3. **Problem seen:** in simple words, such as "spindle noise", "coolant leak", "alarm 2041".
4. **Cause found:** what was actually wrong, once known.
5. **Action taken:** what was done, and any part replaced.
6. **Time the repair started and ended.**
7. **Time the machine was back in production.**
8. **Who did the work.**

Items 2, 6 and 7 together show the full picture: how long the machine waited for maintenance, how long the repair took, and how long it took to restart production.

## Step 2: Link maintenance to production stops

The operator usually knows first that a machine has stopped. Make sure the stop is recorded on the production side with a clear reason, such as "Breakdown, mechanical" or "Breakdown, electrical". Then the maintenance entry can refer to the same stop.

When both sides record the same event, you can compare them. If production shows a three-hour stop and the repair took one hour, the other two hours went somewhere: waiting for the fitter, waiting for a spare part, or waiting for a setter to restart. That is useful to know. For more on choosing reasons that operators will use, see [stop reasons operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}).

## Step 3: Start with a simple digital format

You do not need special software to start. A shared spreadsheet with one row per event and the columns from Step 1 is enough for the first month. Rules that help:

- **One sheet for all machines**, with the machine number as a column, so you can filter.
- **Fixed lists where possible**, for machine numbers and problem types, so the same problem is not written five ways.
- **Entries made the same day**, not at the end of the week from memory.
- **One person checks the sheet daily**, usually the maintenance in-charge, and fills gaps while people still remember.

If the paper notebook is still used on the floor, that is fine at first. The rule is that every notebook entry is copied into the digital log the same day.

## Step 4: Add planned maintenance as a simple list

Breakdown entries tell you what went wrong. Planned maintenance stops some of it from happening. Make a list for each machine of the routine jobs the machine manual or your experience says are needed, such as:

- Daily: check oil and coolant levels, clean chips, check air pressure.
- Weekly: clean filters, check way lube, check for leaks.
- Monthly: check belts, check electrical panel fans, review alarms seen.

Add a column for "last done" and "next due". Each week, the maintenance in-charge looks at what is due and plans it with the production planner, so the machine is not taken in the middle of an urgent job.

## Step 5: Review the history every month

The real value of a digital log comes from looking back. Once a month, spend half an hour on these questions:

- [ ] Which machines had the most breakdowns this month?
- [ ] Which problems repeated on the same machine?
- [ ] Where was the waiting time longer than the repair time?
- [ ] Which spare parts were needed more than once? Should one be kept in stock?
- [ ] Were planned jobs done on time, or skipped?

Pick one or two actions from the review, not ten. Breakdowns are one of the main losses on a shop floor, and they are easier to reduce when you can see the pattern. See [the six big losses on a machine shop floor]({{ '/blog/six-big-losses-machine-shop-floor/' | relative_url }}).

## Example: a sample maintenance log for one machine

*This is an example with sample data, not a real customer.*

For example, a shop reviews the last quarter's digital log for VMC-4:

| Date | Problem seen | Cause found | Action taken | Waiting | Repair |
|---|---|---|---|---|---|
| 08 Oct | Spindle noise | Belt worn | Belt replaced | 2 h | 1 h |
| 14 Nov | Coolant leak | Hose cracked | Hose replaced | 30 min | 30 min |
| 19 Dec | Spindle noise | Belt worn | Belt replaced | 3 h | 1 h |

Two things stand out. The same belt failed twice in about ten weeks, and both times the machine waited longer for repair than the repair itself took, because no spare belt was in stock. The maintenance in-charge adds a belt check to the monthly list for VMC-4 and keeps one spare belt in stores.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. It is not a maintenance system, but it records the production side of every breakdown. Operators record stops and stop reasons on a computer in their production area, with no IoT, sensors or new hardware, and OEE is calculated from those entries. Stop reasons can be set up in your team's own language, the escalation matrix helps delays reach the right person, and reports can be exported to Excel to sit next to your maintenance log.

## Your next step

This week, pick your three most important machines and start a one-sheet digital log for them with the eight fields above. Copy in what you can find from the notebook for the last three months. If you would like to see how Athena records stops and reasons on the shop floor, [book a demo]({{ '/#demo' | relative_url }}).
