---
title: "Planning around breakdowns: using alternate machines well"
description: "When a machine breaks down, move jobs to alternate machines with a plan: know which machines can run which parts, check tools and programs, and record the move."
date: 2026-12-31
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-31
email_thread: "1a2c4b6dc3ec2fe7"
last_reply_id: "1a2c4b6dc3ec2fe7"
---

At 10 in the morning, VMC-2 stops with a spindle alarm. The fitter says it will take at least a day. The planner looks at the board: three jobs were loaded on VMC-2 this week, and one of them is due for dispatch on Friday. The supervisor says, "Put it on VMC-5." Two hours later, the operator on VMC-5 is still looking for the right fixture, the program is an old version, and the first piece fails inspection.

Breakdowns will happen in every machine shop. What decides the damage is not the breakdown itself, but how quickly and safely the work moves to another machine. Moving a job without a plan often creates a second problem on top of the first.

This article explains how to plan around machine breakdowns by using alternate machines well, so urgent jobs keep moving and quality stays under control.

## Why "just move it to another machine" goes wrong

- **The other machine cannot really do the job.** It may have a smaller travel, a different spindle taper or missing tool positions.
- **The fixture, tools or program are not ready.** Time is lost finding them, and the first pieces become trial pieces.
- **The other machine was already loaded.** Its own jobs now slip, and nobody tells the planner.
- **First piece approval is skipped** because everyone is in a hurry. Rejections follow.
- **The move is not recorded.** Later, nobody can say which lot ran on which machine.

## Step 1: Build an alternate machine list before you need it

The best time to decide on alternates is on a normal day, not during a breakdown. For each regular part, or each family of similar parts, write down:

1. **Main machine** for each stage.
2. **Approved alternate machines**, in order of preference.
3. **What changes on the alternate:** a different fixture, a different program, extra setup time, a slower cycle time.
4. **Who approved it:** usually the production head and quality together, after one successful trial.

Keep this list next to your machine-wise plan. If you plan by machine and cell, see [machine-wise planning for CNC cells: load, tools and setups]({{ '/blog/machine-wise-planning-cnc-cells-tools-setups/' | relative_url }}).

A part with no approved alternate is a risk. Mark it clearly, so the planner knows that a breakdown on that machine stops that part.

## Step 2: Keep alternates ready to run

An alternate machine on paper is only useful if it can start quickly. For each approved alternate:

- **Fixture:** is it stored, labelled and with the right locating parts?
- **Program:** is the approved program for the alternate machine saved and named clearly, with its revision?
- **Tools:** are the special tools or holders available, or shared with the main machine?
- **Setup sheet:** is there a setup sheet for the alternate, not just the main machine?

Check these once a quarter for your most important parts. It is a small job compared with a day lost during a breakdown.

## Step 3: When a breakdown happens, follow a short routine

1. **Record the stop** with the breakdown reason and time, so the lost time is visible.
2. **Get an honest repair estimate** from maintenance: hours, a day, or unknown.
3. **List the jobs affected** on the broken machine, with due dates.
4. **Decide which jobs to move.** Move only jobs that cannot wait for the repair. Jobs with spare time can stay.
5. **Check the alternate's current load.** Moving a job there may delay its own jobs. Decide which matters more, by due date.
6. **Prepare the alternate:** fixture, program, tools and setup sheet from Step 2.
7. **Do first piece approval** on the alternate, as for any new setup. See [first piece approval: a simple routine for every new setup]({{ '/blog/first-piece-approval-routine-new-setup/' | relative_url }}).
8. **Tell the people who need to know:** the planner, the supervisor of the other machine, and dispatch if a date will change.

## Step 4: Record the move as a step, not a note

When a job moves to an alternate machine, record it on the job card or production record, as a real step:

- Which pieces ran on the main machine, and how many.
- Which pieces ran on the alternate machine, with the date and operator.
- Any change in program, fixture or tool.
- The first piece approval result on the alternate.

This keeps traceability clean. If a customer complaint comes later, you can tell which pieces were made on which machine. It also shows how often each alternate is used, which helps when deciding where to invest.

## Checklist: are you ready for the next breakdown?

- [ ] Do your main parts have approved alternate machines written down?
- [ ] Are fixtures, programs and setup sheets ready for those alternates?
- [ ] Are parts with no alternate clearly marked as a risk?
- [ ] Does the team follow a short routine when a machine breaks down?
- [ ] Is first piece approval done on the alternate every time?
- [ ] Are moves recorded on the job card as steps?

## Example: one breakdown, planned well

*This is an example with sample data, not a real customer.*

For example, VMC-2 breaks down on Tuesday at 10:00. Maintenance expects the repair to take until Wednesday evening. The planner lists the jobs:

| Job card | Part | Due | Pieces left | Approved alternate | Decision |
|---|---|---|---|---|---|
| JC-5501 | Housing H-40 | Friday | 80 | VMC-5 | Move now |
| JC-5507 | Bracket B-12 | Next Tuesday | 150 | VMC-5 | Wait for repair |
| JC-5512 | Cover C-08 | Monday | 60 | None | Wait, tell customer service |

VMC-5 already has a job due next week with spare time, so the planner pauses it and moves JC-5501. The fixture and program for VMC-5 are ready from the alternate list. The first piece passes at 12:30. By Thursday, the job card shows 40 pieces done on VMC-2 before the breakdown and 80 on VMC-5 after. JC-5512 has no alternate, so the planner flags it as a risk for Monday and adds "find an alternate for C-08" to the improvement list.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its stage-wise planning lets you plan each stage, and it records alternate machines, splits and rework as real steps on the job, so you always know which pieces ran where. Operators record breakdowns with a stop reason on a computer in their production area, with no IoT, sensors or new hardware, and the escalation matrix helps delays reach the right person.

## Your next step

This week, pick your ten most important parts and write down one approved alternate machine for each main stage. Mark the parts that have none. If you would like to see how Athena records alternate machines as steps, [book a demo]({{ '/#demo' | relative_url }}).
