---
title: "OEE from operator entries: a practical guide without sensors"
description: "How to calculate OEE from operator entries without sensors: what operators record, the three simple formulas, a worked shift example and mistakes to avoid."
date: 2026-12-01
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-01
email_thread: "1a22a381fba070c1"
last_reply_id: "1a22a381fba070c1"
---

Many machine shop owners hear about OEE and assume it needs sensors on every machine, a network on the shop floor and a big budget. So they put it off. Meanwhile, the questions OEE answers keep coming up every day: why did this machine make only 150 pieces when it should make 200? Where did the shift go?

You do not need sensors to answer those questions. You can calculate OEE from operator entries: what the operator already knows about his machine, written down in a fixed way at the time it happens. It will not be as precise as a machine signal, but it is honest, cheap and much better than no number at all.

This guide explains what OEE means in plain words, what operators need to record, how to calculate it, and the mistakes that make the number useless.

## What OEE means, in plain words

OEE stands for Overall Equipment Effectiveness. It compares what a machine actually produced with what it could have produced in the time it was planned to run. It is built from three parts, as [Automation World explains](https://www.automationworld.com/factory/plant-maintenance/article/13309925/how-to-calculate-overall-equipment-effectiveness-a-practical-guide):

- **Availability:** of the time the machine was planned to run, how much time did it actually run? Breakdowns, setups and waiting for material reduce it.
- **Performance:** while it was running, did it run at its proper speed? Slow cycles and small stops nobody wrote down reduce it.
- **Quality:** of the pieces made, how many were good the first time? Rejections and rework reduce it.

OEE is the three multiplied together. A simple way to check it: good pieces multiplied by the ideal cycle time, divided by the planned production time.

## Why operator entries are enough to start

A sensor knows when the spindle turns. It does not know why it stopped. The operator does. He knows the stop was a tool change, or a missing drawing, or no crane. For improvement, the reason matters more than the exact second.

Operator entries also need no new hardware. One computer in the production area, shared by the operators of a few machines, is enough. Our article on [one computer per production area]({{ '/blog/one-computer-per-production-area-setup/' | relative_url }}) explains that setup.

Be honest about the limits. Operators will not record a 30-second stop. Those small losses will show up inside performance, not availability. That is acceptable, as long as everyone knows it.

## What operators need to record

For each machine, each shift, the operator records:

1. **Shift start and end time**, and planned breaks such as lunch and tea.
2. **The job card he is working on**, so the ideal cycle time of that part is known.
3. **Every stop above an agreed limit** (for example, 5 minutes): start time, end time and a reason from a fixed list.
4. **Quantity produced**, at least at the end of the job or the shift.
5. **Quantity rejected and quantity sent for rework**, with a reason.

The fixed list of stop reasons is the most important part. If operators write free text like "problem" or "maintenance", the data cannot be added up. Our guide to [writing stop reasons that operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}) shows how to build a short, clear list.

Two more numbers come from the office, not the operator:

- **Planned production time:** the shift length minus planned breaks. If a machine is not planned to run on a shift (no orders), leave that shift out.
- **Ideal cycle time** for each part on each machine: the time one piece should take when everything is right. Take it from the process sheet or a proven good run, not from the worst day.

## How to calculate OEE from operator entries: step by step

1. **Planned production time** = shift length minus planned breaks.
2. **Run time** = planned production time minus all recorded stops.
3. **Availability** = run time divided by planned production time.
4. **Performance** = (total pieces made multiplied by ideal cycle time) divided by run time.
5. **Quality** = good pieces divided by total pieces made.
6. **OEE** = availability multiplied by performance multiplied by quality.

Check your result: good pieces multiplied by ideal cycle time, divided by planned production time, should give the same OEE.

If performance comes out above 100%, something is wrong. Usually the ideal cycle time is too slow, or the quantity was entered twice. Fix the data before you trust the number.

## A worked example

For example, here is one CNC turning machine on one day shift. This is sample data, not a real customer, shown only to explain the method.

| Item | Value |
| --- | --- |
| Shift length | 480 minutes (8 hours) |
| Planned breaks | 30 minutes |
| Planned production time | 450 minutes |
| Setup (recorded stop) | 40 minutes |
| Tool change (recorded stop) | 15 minutes |
| Waiting for material (recorded stop) | 25 minutes |
| Total recorded stops | 80 minutes |
| Run time | 370 minutes |
| Ideal cycle time | 2 minutes per piece |
| Pieces made | 160 |
| Pieces rejected | 8 |
| Good pieces | 152 |

The calculation:

- **Availability** = 370 / 450 = 82.2%
- **Performance** = (160 × 2) / 370 = 320 / 370 = 86.5%
- **Quality** = 152 / 160 = 95.0%
- **OEE** = 82.2% × 86.5% × 95.0% = about 67.6%

Check: (152 × 2) / 450 = 304 / 450 = 67.6%. The two methods agree.

What the supervisor learns from this one shift:

1. **The biggest loss is availability.** 80 minutes of stops, and half of that was setup. A setup checklist, or grouping similar jobs, is the first thing to try.
2. **25 minutes waiting for material is a planning problem**, not a machine problem. It should be raised in the daily review.
3. **Performance at 86.5% hides about 50 minutes** of slow running or unrecorded small stops (370 minutes of run time, but only 320 minutes of ideal work). Ask the operator what happened before blaming the machine.

One shift tells a story. Two weeks of shifts tell you which story repeats.

## Common mistakes

- **Chasing a target number on day one.** First make the entries complete and honest. Improvement comes after.
- **Using OEE to punish operators.** If a low number brings blame, entries will become "creative". Use it to find causes.
- **Different rules on different machines.** Use the same stop limit, the same reason list and the same way of counting planned time everywhere.
- **Wrong ideal cycle times.** If every machine shows over 95% performance, the cycle times are probably too loose.
- **Entering everything at the end of the shift.** Stop times written from memory become guesses. Record each stop when it ends.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. In its shop floor and OEE module, operators record quantity, stops and tools at the machine, on a computer in their production area, and OEE is calculated from those entries. There are no sensors or new hardware, and stop reasons and labels can be set up in the team's own language. Rejections and rework are recorded by stage in the quality module, and the team can build its own reports with Excel export. You can see all the modules on the [Athena home page]({{ '/#modules' | relative_url }}).

## Your next step

This week, pick one machine. Agree a stop limit and a list of eight to ten stop reasons with its operators, and record every stop and every rejection for five shifts. Then calculate OEE for each shift using the steps above, and look at the biggest loss first.

To see how operator entries become OEE in Athena, [book a demo]({{ '/#demo' | relative_url }}).
