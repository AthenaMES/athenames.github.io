---
title: "Shift handover notes that do not get lost between shifts"
description: "Shift handover notes that survive the change of shift: what to record, a simple five-line format, and how to make sure the next supervisor actually reads them."
date: 2026-12-19
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-19
email_thread: "1a286ea49774166d"
last_reply_id: "1a286ea49774166d"
---

The night shift supervisor knows that CNC-3 started making a strange noise at 4 AM. They tell the operator to slow the feed and keep running. At 7 AM they leave in a hurry. The day shift supervisor arrives, sees the machine running, and puts a rush job on it at full speed. By 10 AM the spindle bearing has failed.

Nobody did anything wrong on purpose. The information simply did not cross the change of shift. It was in one person's head, or on a scrap of paper on the machine, or in a WhatsApp message that scrolled out of sight.

Shift handover notes are one of the cheapest fixes on any shop floor. This article explains what a good handover note contains, a simple format your supervisors can use from tomorrow, and how to make sure the notes are read, not just written.

## Why shift handover notes get lost

Most factories already have some kind of handover. The trouble is how it happens:

- **It is spoken, not written.** The outgoing supervisor tells whoever is standing nearby. If the incoming supervisor is late, the message is lost.
- **It is written in the wrong place.** A note on a job card, a page in a personal diary, a message in a group chat. The next shift does not know where to look.
- **It is too long or too vague.** "All OK, some problem on VMC" tells the next supervisor nothing useful.
- **Nobody checks that it was read.** The note exists, but the morning team starts work without looking at it.

A good handover needs three things: the right content, one fixed place, and a habit of reading it before the shift starts.

## What a good shift handover note should contain

Keep it short. A supervisor at the end of a twelve-hour shift will not write an essay. Five headings are enough:

1. **Machines:** any machine that is down, running slow, or showing a problem, and what was done about it.
2. **Jobs:** jobs that are half-done at a stage, jobs waiting for material, fixtures, tools or inspection, and any job moved to an alternate machine.
3. **Quality:** rejections, rework sent or pending, first piece approvals still waiting, and any customer complaint that affects today's work.
4. **People and safety:** absent operators, new operators on a machine for the first time, and any safety issue.
5. **Open questions:** anything the next shift must decide or follow up, with a name next to it.

If a heading has nothing to report, write "Nothing". That one word tells the next shift the supervisor checked, rather than forgot.

## How to set up shift handover notes in five steps

### Step 1: Fix one place for the notes

Choose one place and stick to it: a bound register at the supervisor's desk, a shared sheet on the production area computer, or a handover screen in your shop floor system. Do not allow handover in personal chats. If it is not in the fixed place, it did not happen.

### Step 2: Give the format to every supervisor

Print the five headings at the top of each page, or set them up as fields. In multilingual plants, write the headings in the language supervisors read best.

### Step 3: Make the overlap time count

Most plants have a few minutes of overlap between shifts. Use it for a short handover at the machine or the supervisor's desk: the outgoing supervisor walks through the note, the incoming supervisor asks questions.

### Step 4: Ask the incoming supervisor to sign or tick

The incoming supervisor signs, ticks or marks the note as read before work starts. This small step changes behaviour on both sides: the writer knows it will be read, and the reader knows they are responsible from now on.

### Step 5: Review the notes in the daily meeting

Bring the night shift notes to the morning [daily production review]({{ '/blog/daily-production-review-meeting-15-minutes/' | relative_url }}). Look at open questions first. If the same machine or the same material shortage appears three nights running, it is no longer a handover item, it is a problem to solve. If an issue needs someone beyond the supervisor, use your [escalation matrix]({{ '/blog/escalation-matrix-delays-reach-right-person/' | relative_url }}) so it reaches the right person.

## A checklist for supervisors at the end of every shift

Before you leave the floor:

1. Walk past every machine in your area.
2. Note any machine that is down, slow or showing a problem.
3. Check every job left half-done at a stage, and write where it stands.
4. Note rejections, rework and pending inspections.
5. Note absent or new operators for the next shift.
6. Write down every open question with a name next to it.
7. Hand over in person if you can, and get the incoming supervisor's tick.

## Example: a sample handover note

*This is an example with sample data, not a real factory.*

For example, the night shift supervisor of a turning area writes this before leaving:

| Heading | Note |
|---|---|
| Machines | CNC-3: noise from spindle from 4 AM, feed reduced, maintenance informed. Do not run at full speed until checked. |
| Jobs | Job card JC-3310, 60 flanges: 40 turned, 20 waiting for inserts. Job JC-3315 moved from CNC-2 to CNC-5 because of a chuck problem. |
| Quality | 4 pieces of JC-3302 rejected for bore size, kept in red bin for quality head. First piece of JC-3320 waiting for approval. |
| People and safety | Operator on CNC-4 absent tonight. Nothing on safety. |
| Open questions | Maintenance to check CNC-3 spindle before 10 AM (day supervisor to follow up). Stores to issue inserts for JC-3310. |

The day supervisor reads this at 7 AM, ticks it, and moves the rush job to another machine until CNC-3 is checked. The quality head finds the red bin waiting. The 20 pieces of JC-3310 do not get forgotten.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators and supervisors record each action on a computer in their production area, so stops, splits, alternate machines, rejections and rework are already in the system when the next shift starts. The escalation matrix helps make sure delays reach the right person, and labels and messages can be set up in your team's own language. A written handover is still useful for the human side, but the next supervisor no longer has to rebuild the job status from memory.

## Your next step

Tomorrow, print the five headings and give one page to each supervisor at the end of their shift. Ask the incoming supervisor to tick it. After a week, look at the notes together in the daily review and ask what was caught that would have been missed. If you would like to see how shift-to-shift status looks in Athena, [book a demo]({{ '/#demo' | relative_url }}).
