---
title: "Measuring operator output fairly, without blame"
description: "Measure operator output fairly: compare pieces with what was possible, remove lost time outside the operator's control, and review results without blame."
date: 2026-12-28
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-28
email_thread: "1a2b543626603f71"
last_reply_id: "1a2b543626603f71"
---

At the end of the week, the production manager puts a list on the notice board: pieces made by each operator. Two names are at the bottom. One of them spent most of Tuesday waiting for material. The other ran a new part with three setups in one shift. Neither had a bad week. But the list says they did, and by Monday both are upset, and the rest of the floor has learned one lesson: hide problems, or they will be counted against you.

Measuring operator output is useful. It helps you plan, find training needs and see where help is needed. But if it is done unfairly, it does more harm than good. Operators stop reporting stops honestly, and your data becomes less true than before.

This article explains how to measure operator output fairly, without blame, using records most shops already keep.

## Why "pieces per operator" is not fair on its own

A simple count of pieces ignores almost everything that decides how many pieces were possible:

- **Different parts take different time.** Fifty pieces of a long part can be more work than two hundred of a short one.
- **Setups take time.** An operator with three setups in a shift has less running time than one who ran the same part all day.
- **Waiting is often not the operator's fault.** No material, no tool, waiting for the inspector, waiting for the fitter.
- **Machines differ.** An older machine may run slower or stop more often.
- **Rejections may come from earlier stages.** A part can fail because of a problem at the stage before.

If you compare raw counts, you mostly measure which jobs and machines each person was given.

## Step 1: Measure against what was possible

Instead of counting pieces alone, compare pieces made with pieces that were possible in the time the machine was actually available to run.

1. **Start with the shift time**, minus planned breaks.
2. **Subtract time lost for reasons outside the operator's control**: waiting for material, waiting for a tool, breakdown, waiting for inspection, power cut.
3. **Subtract planned setup time** for the jobs given.
4. **Divide the remaining running time by the standard cycle time** for that part on that machine. This gives the pieces that were possible.
5. **Compare good pieces made with pieces possible.**

This needs a standard cycle time for each part on each machine. If you do not have one, start with your best agreed estimate and improve it over time. Write down where each number came from, so people trust it.

## Step 2: Record lost time honestly, with clear reasons

Step 1 only works if lost time is recorded. That depends on operators feeling safe to record it. Rules that help:

- **Use a short list of stop reasons** in words operators already use. See [stop reasons operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}).
- **Record stops when they happen**, not at the end of the shift from memory.
- **Never punish an operator for recording a stop.** If a recorded stop leads to blame, the next one will not be recorded.
- **Let the supervisor confirm long stops** the same day, so there is no argument later.

## Step 3: Separate the person from the process

When output is low, ask "what happened?" before "who is responsible?". Look at the pattern:

- **Low on one machine, for every operator:** likely a machine or process problem.
- **Low on one part, for every operator:** the standard time may be wrong, or the process needs work.
- **Low for one operator, on many machines and parts:** possibly a training need. Talk first.
- **Low on one shift:** check support on that shift, such as stores, tool room and inspection.

Often, low output turns out to be a process problem, not a people problem. A fair measure helps you see which one it is.

## Step 4: Review results with the operator, not about them

How you use the numbers matters as much as the numbers.

- **Share each operator's own results with them**, privately, with the reasons for lost time next to the count.
- **Ask what got in the way.** Operators often know exactly what slowed them down.
- **Agree one action**, such as faster material supply or a training session on a new setup.
- **Do not post ranked lists** on the notice board. They encourage hiding problems.
- **Recognise improvement**, not just the highest number.

## Checklist: is your output measure fair?

- [ ] Do you compare pieces made with pieces possible, not just raw counts?
- [ ] Are standard cycle times written down for each part and machine?
- [ ] Is lost time outside the operator's control taken out?
- [ ] Do operators record stops without fear?
- [ ] Do you check machine, part and shift patterns before blaming a person?
- [ ] Are results discussed privately, with one agreed action?

## Example: two operators, one fair comparison

*This is an example with sample data, not a real customer.*

For example, two operators work an 8-hour shift with 30 minutes of planned breaks, so each has 450 minutes. Both run turning jobs with a standard cycle time of 3 minutes per piece.

| | Operator A | Operator B |
|---|---|---|
| Available time | 450 min | 450 min |
| Setup time | 30 min | 90 min |
| Waiting for material | 0 min | 60 min |
| Running time left | 420 min | 300 min |
| Pieces possible (at 3 min) | 140 | 100 |
| Good pieces made | 126 | 95 |
| Good pieces / possible | 90% | 95% |

On a simple count, Operator B made 31 fewer pieces and looks worse. Measured fairly, Operator B did better with the time they had. The real issues are the extra setups and the hour lost waiting for material. The supervisor takes those to the planner and the stores, not to Operator B.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators record quantity, stops and stop reasons on a computer in their production area, with no IoT, sensors or new hardware, and OEE is calculated from those entries. Stop reasons and labels can be in your team's own language, so recording a stop is quick. Analytics and reports, with Excel export, put output and recorded lost time side by side, so you can look at the process before the person. For more on this, see [OEE from operator entries without sensors]({{ '/blog/oee-from-operator-entries-without-sensors/' | relative_url }}).

## Your next step

This week, take one shift's records for two or three operators and work out pieces possible, as in the example. Compare it with the raw count. If the two tell different stories, you have found where to look. If you would like to see how Athena shows output and lost time together, [book a demo]({{ '/#demo' | relative_url }}).
