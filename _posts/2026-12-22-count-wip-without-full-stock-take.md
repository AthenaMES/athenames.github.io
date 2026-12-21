---
title: "Counting work in progress without a full stock-take"
description: "Counting work in progress on the shop floor without a full stock-take: record WIP by job and stage, spot-check one area a day and find gaps before month-end."
date: 2026-12-22
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-22
email_thread: "1a2965d9dc1edd30"
last_reply_id: "1a2965d9dc1edd30"
---

It is the last day of the month. Accounts needs the work in progress figure by evening. The production planner, two supervisors and the stores in-charge walk the floor with clipboards, counting pieces in bins, on trolleys and next to machines. Half the plant slows down. By night, the count is done, but nobody fully trusts it. Next month, they will do it all again.

Counting work in progress (WIP) is hard in a machine shop. Parts sit at many stages, some are at vendors, some are waiting for inspection, and some lots have split into smaller lots. A full stock-take is slow, disruptive and still often wrong.

There is a better way. If WIP is recorded by job and stage as work moves, you only need small spot checks to keep it honest. This article explains how to set that up.

## Why counting work in progress is so difficult

WIP is not like finished goods in a warehouse. It moves every hour. A count taken at 10 AM is out of date by noon. Common problems include:

- **Parts without labels.** A bin of half-machined flanges with no job card number is hard to count against anything.
- **Split lots.** When 60 pieces become 40 and 20, the paper job card often shows only the original quantity.
- **Parts at vendors.** Material sent for heat treatment or plating is WIP too, but it is not on your floor to count.
- **Rejections and rework.** Pieces waiting for a rework decision are often forgotten, or counted twice.
- **Different units.** Bars in metres at cutting, blanks in pieces at turning. Converting by hand creates errors.

A full stock-take tries to solve all of this in one day. Recording WIP as it moves solves it a little at a time.

## The principle: WIP is the gap between stages

If every stage records how many good pieces it completed for each job, WIP at any moment is simple to work out:

**WIP at a stage = pieces received from the previous stage minus pieces completed, rejected or sent on.**

So instead of counting every bin, you need clean stage-wise entries. Then you only count to check that the entries match reality.

## How to count work in progress without a full stock-take

### Step 1: Make every lot identifiable

Every bin, trolley or pallet of parts carries its job card number or a lot tag. No tag, no movement. This one rule makes every later step possible.

### Step 2: Record quantities at every stage

At each stage, the operator records pieces received, good pieces completed, rejections and pieces sent for rework, against the job card. Do this at the machine, as work happens.

### Step 3: Record splits as new child lots

When a lot splits, record it as two lots that both point back to the parent job card. Our guide on [split lots]({{ '/blog/split-lots-track-40-of-60-pieces/' | relative_url }}) shows how. Without this, quantities will never add up.

### Step 4: Treat vendor stages as WIP locations

Record what went to each vendor, on which challan, and what came back. Material at a vendor stays in WIP under that vendor's name until it returns.

### Step 5: Spot-check one area a day

Instead of a monthly full count, pick one production area each day. The supervisor counts the physical pieces for each job in that area and compares with the recorded WIP. It takes a short time and does not stop the plant.

### Step 6: Investigate every difference

When the count and the record do not match, find out why the same day: a missed entry, an unrecorded split, a rejection kept in a corner. Fix the record and the habit. Over time, differences become rare.

## A daily WIP spot-check checklist

1. Pick one area from the rotation list.
2. Print or open the recorded WIP for that area, by job card.
3. Count physical pieces for each job, including bins waiting for inspection.
4. Check for untagged bins and tag them.
5. Note differences and their reasons.
6. Correct the records and tell the operators what went wrong.
7. Note the area as checked, and move to the next area tomorrow.

## Example: a sample WIP spot check

*This is an example with sample data, not a real factory.*

For example, a supervisor spot-checks the turning area on a Tuesday:

| Job card | Recorded WIP at turning | Physical count | Difference | Reason |
|---|---|---|---|---|
| JC-6012 | 40 | 40 | 0 | |
| JC-6015 | 60 | 52 | -8 | 8 pieces moved to drilling, not recorded |
| JC-6019 (child of JC-6011) | 20 | 20 | 0 | |
| JC-6021 | 35 | 38 | +3 | 3 reworked pieces returned, not recorded |

Two differences, both explained in a few minutes. The operator on turning records the 8 pieces sent to drilling. Quality records the 3 reworked pieces. Next week, the same area is checked again to see if the habit has stuck.

At month-end, the planner exports the recorded WIP by stage and by vendor. Because each area has been spot-checked during the month, accounts can use the figure with more confidence and far less disruption on the floor.

How WIP is valued in your accounts is set by accounting standards, such as the inventory standard [AS 2 published by the Institute of Chartered Accountants of India](https://kb.icai.org/pdfs/69232asb55316-as2.pdf), or Ind AS 2 for companies that follow Ind AS. Confirm the valuation method with your accountant. This article is only about getting the quantities right.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators record quantity at each stage against the job card, on a computer in their production area, and splits, rework and alternate machines are recorded as steps. Semi-finished goods traceability shows where every piece of every job is, and the subcontracting module keeps send and receive records for vendor stages. Your team can build its own WIP reports and export them to Excel. For more on following pieces between stages, read [semi-finished goods traceability, explained simply]({{ '/blog/semi-finished-goods-traceability-explained-simply/' | relative_url }}).

## Your next step

This week, pick one production area and do a ten-minute spot check against your current records, whatever they are. Write down every difference and its reason. That list shows you where your WIP records need work. If you would like to see stage-wise WIP in Athena, [book a demo]({{ '/#demo' | relative_url }}).
