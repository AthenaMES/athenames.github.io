---
title: "First piece approval: a simple routine for every new setup"
description: "First piece approval in a machine shop: a simple routine for every new setup, what to check, who signs, what to record and how to avoid production delays."
date: 2026-12-21
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-21
email_thread: "1a29136b3c87abcc"
last_reply_id: "1a29136b3c87abcc"
---

The operator finishes the setup, runs one piece, measures two dimensions with a vernier and starts the batch. Two hours later, the inspector checks a sample and finds a bore out of tolerance. Forty pieces are already made. Some can be reworked. Some go to scrap.

The setup was not the problem. The check after the setup was. Nobody agreed what had to be measured on the first piece, who had to approve it, or what should happen before the batch started.

First piece approval is one of the simplest quality habits in a machine shop, and one of the most often skipped when the floor is busy. This article gives you a short routine you can use for every new setup, what to record, and how to stop it becoming a bottleneck.

## What first piece approval means

First piece approval (also called first article inspection or first-off approval in some plants) is a check on the first good piece after a setup, before the batch runs. The idea is simple: if the first piece is right, the setup is right, and the rest of the batch is likely to be right too. If it is wrong, you find out after one piece, not forty.

A first piece check is usually needed:

- after every new setup or changeover;
- after a tool change that affects a critical dimension;
- after a program change;
- after a machine breakdown or repair;
- when a job moves to an alternate machine.

Your customer's quality requirements may set rules for this too. Confirm with them what they expect for their parts.

## Why first piece approval gets skipped

Most plants agree that first piece approval matters. It still gets skipped, usually for one of these reasons:

- **The inspector is busy.** The operator waits, the supervisor gets impatient, and the batch starts "just this once".
- **Nobody knows what to check.** Without a clear list, the operator checks what is easy to measure, not what is critical.
- **The check is not recorded.** If there is no record, there is no way to know whether it happened.
- **Waiting is not visible.** The time a machine waits for approval is lost, but nobody sees it in any report.

A good routine solves all four.

## A simple first piece approval routine

### Step 1: Define the critical checks for each part

For every part, list the dimensions and features that must be checked on the first piece. Take them from the drawing and the control plan, if you have one. Keep the list short and clear: the critical diameters, lengths, threads, surface finish and any special characteristic marked on the drawing. Put the list with the job card or at the machine.

### Step 2: Operator checks first

After setup, the operator makes the first piece and checks it against the list with the right gauges. If anything is out, the operator corrects the setup and makes another piece. The operator does not call the inspector until their own check passes.

### Step 3: Inspector or supervisor approves

The inspector (or a trained supervisor, if your plant allows it) checks the same piece, records the readings and approves or rejects. Agree in advance who can approve, on each shift, so nobody waits for one person.

### Step 4: Record the approval against the job card

Record at least: job card number, machine, part, date and time, who checked, the readings or OK/not OK for each check, and the approval. The record must be linked to the job card, so that if a problem comes up later you can see that the setup was approved and what was measured.

### Step 5: Keep the approved piece, or its readings

Many plants keep the approved first piece at the machine until the batch is done, as a reference. If that is not practical, keep the readings. Either way, the operator can compare later pieces against it.

### Step 6: Record the waiting time

Record when the first piece was ready for approval and when it was approved. If machines often wait a long time for approval, that is a planning problem, not an operator problem. It also affects your setup time, as we explained in our article on [recording setup time at the machine]({{ '/blog/record-setup-time-machine-planning/' | relative_url }}).

## How to stop first piece approval becoming a bottleneck

- **Train more approvers.** If only one inspector can approve, every machine waits for that person. Train senior operators or supervisors on critical parts where your quality system allows it.
- **Plan setups across machines.** If three machines finish setup at the same time, two will wait. The planner can stagger setups.
- **Prepare gauges with the setup.** Keep the right gauges ready with the fixture and tools, so checks start straight away.
- **Make waiting visible.** Record waiting for approval as its own stop reason, so it shows up in the daily review.

## A first piece approval checklist

1. Is there a list of critical checks for this part?
2. Did the operator check the first piece before calling for approval?
3. Did an authorised person approve it?
4. Are readings recorded and linked to the job card?
5. Was the approval time recorded?
6. Was a new first piece check done after any tool change, program change, breakdown or machine change?

## Example: a sample first piece record

*This is an example with sample data, not a real factory.*

For example, after setting up job card JC-5210 for 80 shafts on CNC-6, the record looks like this:

| Check | Drawing limit | First piece reading | Result |
|---|---|---|---|
| Diameter A | 25.00 / 24.98 mm | 24.99 mm | OK |
| Length overall | 120.0 ± 0.1 mm | 120.05 mm | OK |
| Thread M16 | Go / No-go gauge | Go passes, no-go stops | OK |
| Surface finish on diameter A | Ra 1.6 max | Ra 1.2 | OK |

Ready for approval at 10:20, approved by the shift inspector at 10:35. The batch starts at 10:36. At 2 PM, a tool insert is changed on the finishing operation, so the operator checks diameter A and surface finish again before continuing, and records it.

If a customer later asks about this lot, the plant can show what was measured, by whom and when, at the start and after the tool change.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its quality management module records inspection, rejections and rework by stage, against the job card, on a computer in the production area. Stops such as waiting for approval can be recorded with their own reason, and tool issue, return and tool life are tracked in the tool management module. Our article on [stage-wise quality checks]({{ '/blog/stage-wise-quality-checks-catch-rejections-early/' | relative_url }}) explains how first piece checks fit with in-process and final inspection.

## Your next step

Pick your three most common parts and write the list of critical first piece checks for each, on one page. Put it at the machine with the right gauges. After a week, look at how long machines waited for approval. If you would like to see how inspection records work in Athena, [book a demo]({{ '/#demo' | relative_url }}).
