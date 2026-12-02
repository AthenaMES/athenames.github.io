---
title: "Stage-wise quality checks: catching rejections early"
description: "Stage-wise quality checks in plain steps: what to inspect after each stage, first-piece and patrol checks, and how to record rejections before they travel."
date: 2026-12-03
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-03
email_thread: "1a23484e5ea77e62"
last_reply_id: "1a23484e5ea77e62"
---

In many machine shops, the real quality check happens at the end. The parts go through cutting, turning, drilling, heat treatment and grinding, and then the final inspector finds that a bore is oversize. By then, every stage after the mistake has been done on a bad piece.

The problem is not the final inspector. The problem is that a rejection travelled through four or five stages before anyone looked. Each of those stages used machine time, tools, power and sometimes a vendor's charges, all on a piece that was already scrap.

Stage-wise quality checks fix this. The idea is simple: check the part right after the stage that can spoil it, record the result against the job card, and stop the bad pieces before they move on. This article explains which checks to put at each stage, how to record them, and how to use the records to catch rejections early.

## Why rejections found late cost more

Quality people talk about the cost of quality. The American Society for Quality groups it into prevention, appraisal, internal failure and external failure costs, and describes internal failure as the cost of fixing defects [found before the product reaches the customer](https://www.asq.org/quality-resources/cost-of-quality). Scrap and rework sit in that group.

On a shop floor, the logic is easy to see. A piece rejected at turning has used one stage. The same piece rejected at final inspection has used every stage in the route, and maybe a trip to the heat treatment vendor.

A late rejection also hides its cause. When the final inspector finds a bad bore, he has to guess which machine, which shift and which setup made it. When the turning operator finds it on the fifth piece, the cause is right in front of him.

## Stage-wise quality checks: what to check after each stage

Not every stage needs the same checks. Start by asking one question for each stage in the route: what can go wrong here that the next stage cannot fix?

A simple map for a typical machined part:

- **Raw material receiving:** grade, size and heat number against the purchase order and test certificate.
- **Cutting:** cut length and count of pieces.
- **Turning:** critical diameters, lengths and surface finish on the drawing.
- **Drilling or milling:** hole positions, sizes and depth.
- **Heat treatment (often a vendor stage):** hardness on a sample, and visible cracks or distortion on receipt.
- **Grinding:** final sizes and finish.
- **Final inspection:** a short check of the critical features, packing and labels. It should confirm good work, not discover bad work.

Keep the list short. A check nobody has time for gets ticked without being done.

## Three kinds of in-process checks

1. **First-piece check.** After every setup, the first piece is checked against the drawing before the batch runs. The supervisor or inspector signs it off. This catches wrong offsets, wrong tools and wrong drawings, common reasons for a whole batch going bad.
2. **Patrol check.** During the run, someone checks a piece at a fixed interval, for example every 20 pieces or every hour. This catches tool wear and drift. Agree the interval per stage, based on how fast the tool wears.
3. **Stage-end check.** When the lot finishes a stage, the operator or inspector records good, rejected and rework quantities before the lot moves. No lot moves without this entry.

## How to set it up, step by step

1. **List the stages of your top ten parts.** Use the routes you already have on job cards.
2. **Mark the critical features for each stage.** Take them from the drawing and the customer's requirements, and ask your senior operators which features usually go wrong.
3. **Decide who checks what.** Operators can do first-piece measurement with proper gauges; a supervisor or inspector signs it off.
4. **Fix the reasons for rejection.** A short list per stage, for example oversize, undersize, wrong position, poor finish, crack, material defect. Free text like "bad" cannot be added up.
5. **Record each check against the job card and the stage.** Write the quantity checked, good, rejected and sent for rework, the reason and the machine. Our checklist of [what a job card should record at every stage]({{ '/blog/what-job-card-should-record-every-stage/' | relative_url }}) covers the other fields.
6. **Keep rework visible.** A piece sent back for rework must come back to the same job card as a step, or it goes missing. Our article on [recording rework loops]({{ '/blog/rework-loops-record-no-piece-missing/' | relative_url }}) explains how.
7. **Review rejections by stage every week.** Look at which stage and which reason come up most. That is where to put the next improvement.

## A worked example

For example, here is a sample job card for 120 flange shafts. This is made-up data to explain the method, not a real customer.

The route is: cutting, CNC turning, drilling, heat treatment at a vendor, grinding, final inspection. During turning, the boring tool wears and the bore starts to grow oversize from around piece 70.

**Without stage-wise checks (only final inspection):**

| Stage | Pieces in | Rejected found here |
| --- | --- | --- |
| Cutting | 120 | 0 |
| CNC turning | 120 | 0 |
| Drilling | 120 | 0 |
| Heat treatment (vendor) | 120 | 0 |
| Grinding | 120 | 0 |
| Final inspection | 120 | 51 |

The 51 oversize pieces were drilled, heat treated and ground after the fault happened. That is three wasted stages on each, plus the vendor's charge, and the order is short by 51 pieces at the last moment.

**With a patrol check every 20 pieces at turning:**

| Stage | Pieces in | Rejected found here |
| --- | --- | --- |
| Cutting | 120 | 0 |
| CNC turning | 120 | 1 at the patrol check at piece 80 |
| Turning, sorting back to the last good check | | 10 more (pieces 70 to 79) |
| Drilling onwards | 109 | 0 |

At piece 80, the patrol check finds the bore oversize. The operator changes the insert, the supervisor sorts the pieces made since the last good check at piece 60, and 11 pieces are rejected at turning instead of 51 at the end. The 11 bad pieces never go to drilling, the vendor or grinding, and the planner knows on the same day that 11 more blanks are needed.

The pattern is what matters: the shorter the gap between the mistake and the check, the fewer pieces carry it forward.

## Common mistakes

- **Checking everything everywhere.** Too many checks slow the floor and get skipped. Check the features each stage can spoil.
- **Recording only the rejected quantity.** Without the quantity checked and the reason, you cannot see which stage is the problem.
- **Letting lots move before the stage-end entry.** Once a lot reaches the next machine, nobody goes back to fill in the old stage.
- **Using rejection data to blame.** If a reported rejection brings punishment, rejections will be hidden. Use the data to find causes.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its quality management module records inspection, rejections and rework by stage, against the job card, on a computer in each production area, with no sensors or new hardware. Rework loops are recorded as steps, so pieces sent back are not lost, and labels and messages can be set up in the team's own language. The team can build its own rejection reports by stage, reason or machine, and export them to Excel. You can see all the modules on the [Athena home page]({{ '/#modules' | relative_url }}).

## Your next step

This week, pick the part that gives you the most rejections at final inspection. Find the stage that causes most of them, and add a first-piece check after every setup and a patrol check at a fixed interval on that one stage. Record good, rejected and rework quantities for two weeks and compare.

To see how stage-wise inspection and rejections are recorded in Athena, [book a demo]({{ '/#demo' | relative_url }}).
