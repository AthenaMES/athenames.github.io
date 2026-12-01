---
title: "The six big losses on a machine shop floor, with examples"
description: "The six big losses on a machine shop floor, with examples: breakdowns, setups, small stops, slow cycles and rejections, and how to record them without sensors."
date: 2026-12-02
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-02
email_thread: "1a22f5e3a8ad7bc9"
last_reply_id: "1a22f5e3a8ad7bc9"
---

Every supervisor knows the feeling. The machine was "running all day", yet the shift ended short. A bit of time went to a setup, a bit to a tool, a bit to waiting, and some pieces went into the rejection bin.

The six big losses on a machine shop floor give you a simple way to sort that lost time into boxes. Once every lost minute has a box, you can add them up, see which box is biggest and fix that first, instead of arguing about the whole shift.

This article explains each of the six losses with machine shop examples, shows how to record them without sensors, and works through a sample week on one machine.

## Where the six big losses come from

The six big losses come from Total Productive Maintenance (TPM), and they sit underneath OEE. Each loss reduces one of the three parts of OEE: availability, performance or quality. A clear summary of the list is on [OEE.com](https://oee.com/oee-six-big-losses).

| OEE part | Loss | What it means on the shop floor |
| --- | --- | --- |
| Availability | 1. Breakdowns and unplanned stops | The machine stops when it was planned to run |
| Availability | 2. Setup and adjustments | Changeover from one job to the next |
| Performance | 3. Small stops and idling | Short stops of a minute or two, often not written down |
| Performance | 4. Reduced speed | The machine runs, but slower than the ideal cycle time |
| Quality | 5. Process rejections | Bad pieces made during normal running |
| Quality | 6. Start-up rejections | Bad pieces made while proving a new setup |

New to OEE? Start with our guide to [OEE from operator entries]({{ '/blog/oee-from-operator-entries-without-sensors/' | relative_url }}). This article goes one level deeper into the losses behind the number.

## The six losses, one by one

### 1. Breakdowns and unplanned stops

Examples: a coolant pump fails, a spindle alarm needs maintenance, a tool breaks and the holder is damaged, or the machine waits for material, a drawing, a crane or an operator.

Waiting is not a machine fault, but the machine was planned to run and did not. Record it here, with its own reason, so planning problems are not hidden inside "breakdown".

### 2. Setup and adjustments

Examples: removing the last job's fixture, loading the new program, setting tools and offsets, and adjusting until the first piece passes inspection.

In shops with many small batches, this is often a big loss. It is planned, so people stop seeing it as a loss.

### 3. Small stops and idling

Examples: clearing chips from the jaws, a door sensor trip, the operator walking away to fetch gauges, or the bar feeder jamming for a minute.

Nobody writes these down, but they show up as a gap between the time the machine "ran" and the work it actually did.

### 4. Reduced speed

Examples: feed override turned down because of chatter, a worn tool run slower to make it last, or an old program with cautious feeds that nobody has updated.

### 5. Process rejections

Examples: oversize diameters after the tool wears, burrs, wrong thread pitch from a program error, or face runout found at final inspection.

Count rework too. A piece that needs a second operation was not good the first time.

### 6. Start-up rejections

Examples: the first two pieces after a setup are scrapped while offsets are corrected, or the first pieces after a long break come out undersize because the machine was cold.

Keep these separate from process rejections. The fix is different: start-up rejections point to the setup method, process rejections point to tools, programs or material.

## How to record the six losses without sensors

The operator and the supervisor already know most of this. They need a fixed way of writing it down.

1. **Agree a stop limit**, for example 5 minutes. Every stop longer than the limit is recorded with start time, end time and a reason.
2. **Make a short list of stop reasons** and tag each one as loss 1 (unplanned) or loss 2 (setup). Our guide to [writing stop reasons that operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}) shows how.
3. **Record setup as a stop with its own reason**, from the last good piece of the old job to the first good piece of the new job.
4. **Record quantity made, rejected and sent for rework**, and mark whether each rejection was at start-up or during the run.
5. **Keep an ideal cycle time** for each part on each machine, from the process sheet or a proven good run.
6. **Calculate losses 3 and 4 together.** Without sensors you cannot split small stops from slow running, and that is fine. The gap between run time and ideal work time tells you how big they are together. Then ask the operator which one it was.
7. **Turn every loss into minutes.** Rejected pieces multiplied by the ideal cycle time gives the time lost to quality. Now all six losses use the same unit and can be compared.

## A worked example: one week on one machine

For example, take one vertical machining centre over five day shifts. This is sample data, not a real customer, shown only to explain the method.

- Planned production time: 450 minutes per shift, so 2,250 minutes for the week.
- Ideal cycle time: 3 minutes per piece.
- Pieces made: 560. Process rejections: 14. Start-up rejections: 10. Good pieces: 536.

| Loss | How it was found | Minutes lost |
| --- | --- | --- |
| 1. Breakdowns (coolant pump, spindle alarm) | Recorded stops | 95 |
| 1. Waiting for material | Recorded stops | 45 |
| 2. Setup and adjustments (6 setups) | Recorded stops | 210 |
| 3 and 4. Small stops and reduced speed | Run time 1,900 minus ideal work 1,680 | 220 |
| 5. Process rejections | 14 pieces × 3 minutes | 42 |
| 6. Start-up rejections | 10 pieces × 3 minutes | 30 |
| **Total lost** | | **642** |

Check: 2,250 minus 642 leaves 1,608 minutes of good work, and 536 good pieces × 3 minutes is also 1,608. The numbers agree, so OEE for the week is 1,608 / 2,250, about 71.5%.

What the supervisor learns:

1. **Setups and the speed gap are the two big boxes.** Together they are 430 of the 642 lost minutes. Breakdowns, which everyone talks about, are only 95.
2. **The 220-minute gap needs a conversation.** Suppose the operator says the feed override stays at 80% on one job because of chatter. That is reduced speed, and the fix is a fixture or tool change, not a faster operator.
3. **Six setups in five shifts is a planning question.** Grouping similar jobs on this machine could cut setups before anyone touches the setup method.
4. **Ten start-up rejections in six setups** suggests offsets are being found by trial. A setup sheet with proven offsets for repeat jobs is a cheap first step.

## Common mistakes

- **Counting only breakdowns.** Setups and slow running are often bigger, but they feel "normal".
- **Mixing start-up and process rejections.** They have different causes and different owners.
- **Comparing losses in different units.** Minutes of stops and number of rejected pieces cannot be ranked until both are in minutes.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. In its shop floor and OEE module, operators record quantity, stops and tools at the machine on a computer in their production area, and OEE is calculated from those entries, with no sensors or new hardware. Rejections and rework are recorded by stage in the quality module, and stop reasons can be set up in the team's own language. The team can build its own loss reports and export them to Excel.

## Your next step

Pick one machine this week. Tag each stop reason as unplanned or setup, record start-up rejections separately, and at the end of five shifts put all six losses into minutes in one table. Work on the biggest box first.

To see how Athena records stops, rejections and OEE from operator entries, [book a demo]({{ '/#demo' | relative_url }}).
