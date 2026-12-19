---
title: "Recording setup time at the machine: why it matters for planning"
description: "Recording setup time at the machine gives planners real numbers: what to record, when setup starts and ends, and how to use it in your weekly plan."
date: 2026-12-20
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-20
email_thread: "1a28c1079b14fd22"
last_reply_id: "1a28c1079b14fd22"
---

The planner's sheet says the job on VMC-2 will start at 10 AM and finish by the end of the shift. At 1 PM, the machine is still not cutting. The operator has been looking for a fixture, waiting for first piece approval, and changing three tools. Nobody planned for any of that, because nobody knew how long a setup really takes.

In many machine shops, setup time lives only in the operator's head. The job card records quantity and maybe the run time. The hours spent on changeover, trial pieces and adjustments disappear. On paper, the machine looks free. On the shop floor, it is busy all morning without making a single good piece.

Recording setup time at the machine is a small habit that changes how well you can plan. This article explains what to record, how to make it easy for operators, and how planners can use the numbers.

## Why setup time matters for planning

A machine's day has three parts: time spent making parts, time spent stopped, and time spent getting ready to make parts. That last part is setup. In a jobbing machine shop with many small batches, setups can happen several times a shift.

If setup time is not recorded, three things go wrong:

- **Plans are too optimistic.** The planner adds up run times and assumes the machine is free in between. Every job starts late, and nobody knows why.
- **Small batches look cheaper than they are.** A batch of 20 pieces may need the same setup as a batch of 500. Without setup data, you cannot see the real cost of splitting orders.
- **Improvement has no starting point.** You cannot reduce what you do not measure. If setups take too long, you need to know which machines, which parts and which steps.

Setup time is also one of the losses that pulls down machine availability.

## What to record for each setup

Keep the record simple. For every setup, the operator or supervisor records:

1. **Machine** and **job card number**.
2. **Setup start time:** when the last good piece of the previous job was made, or when the machine became free.
3. **Setup end time:** when the first good piece of the new job was approved.
4. **What delayed it**, if anything: waiting for fixture, tool, program, material, inspector or crane.

The important part is agreeing where setup starts and ends. Many plants use "last good piece to first good piece". It is easy to explain and it includes everything that keeps the machine from making good parts: removing the old fixture, loading the new one, changing tools, loading the program, trial cuts and first piece approval.

## How to start recording setup time in five steps

### Step 1: Agree the definition

Sit with supervisors and two or three experienced operators. Agree on when setup starts and ends, and write it on one page. If the definition changes from shift to shift, the numbers will be useless.

### Step 2: Add setup as a stop reason or a separate entry

If operators already record stops, add "Setup" as its own reason, with a few sub-reasons such as "waiting for fixture" or "waiting for first piece approval". See our guide on [stop reasons operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}). If you are still on paper, add two columns to the job card: setup start and setup end.

### Step 3: Make the entry at the machine, not later

Setup times written at the end of the shift are guesses. Ask operators to record the start and end when they happen. A computer in the production area, or a register kept at the machine, makes this easy.

### Step 4: Review the first two weeks together

After two weeks, sort the setups by machine and by part. Look for the longest ones and the ones with the most waiting. Ask the operators what happened. You will often find that the waiting, not the work, takes most of the time.

### Step 5: Put real setup times into the plan

Once you have a few weeks of data, use typical setup times for each machine and part family in your plan. Add setup time between jobs on the machine schedule, not just run time. Our article on [machine-wise planning for CNC cells]({{ '/blog/machine-wise-planning-cnc-cells-tools-setups/' | relative_url }}) shows how to lay this out.

## A quick checklist for supervisors

- Is "setup" clearly defined and written down?
- Does every setup have a start time, an end time and a job card number?
- Are waiting reasons recorded, not just total time?
- Are times recorded at the machine, as they happen?
- Does someone review the longest setups every week?
- Does the planner use setup time when loading machines?

## Example: a sample week of setup records

*This is an example with sample data, not a real factory.*

For example, a supervisor reviews one week of setups on VMC-2:

| Job card | Part | Setup time | Main delay |
|---|---|---|---|
| JC-4101 | Bracket A | 45 min | None |
| JC-4108 | Housing B | 2 h 10 min | Fixture not ready |
| JC-4112 | Bracket A | 50 min | None |
| JC-4115 | Cover C | 1 h 40 min | Waiting for first piece approval |
| JC-4120 | Housing B | 1 h 55 min | Tool not preset |

Two patterns stand out. Housing B setups are long every time, and the delay is preparation, not the changeover itself. If the fixture and tools were ready before the machine became free, those setups could be much shorter. The planner also learns to allow about two hours for Housing B on this machine instead of assuming it starts straight away.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. In the shop floor and OEE module, operators record quantity, stops and tools at the machine, on a computer in their production area, and OEE is calculated from those entries without sensors or new hardware. Stop reasons can be set up in your team's own language, so setup and its waiting reasons are recorded the way your operators describe them. Stage-wise planning and reports your team builds itself, with Excel export, help planners use that data in the next plan.

## Your next step

This week, agree a one-line definition of setup with your supervisors and add setup start and end to the job card for one machine. After two weeks, look at the longest three setups together. If you would like to see how setup and stop entries work in Athena, [book a demo]({{ '/#demo' | relative_url }}).
