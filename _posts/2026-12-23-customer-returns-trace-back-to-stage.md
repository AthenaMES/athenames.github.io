---
title: "Customer returns: tracing them back to the stage"
description: "Customer returns in a machine shop: how to record each return, trace it back to the stage, machine and lot that caused it, and stop the same defect coming back."
date: 2026-12-23
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-23
email_thread: "1a29b8398318c6ee"
last_reply_id: "1a29b8398318c6ee"
---

A box of 50 bushes comes back from a customer with a short note: "ID oversize, 12 pieces." The stores in-charge puts the box in a corner. The quality head is busy with an audit. A week later, the sales person asks if the replacement is ready. Nobody has even opened the box.

When it is finally checked, the next question is harder: where did this go wrong? Was it the boring operation on CNC-2, or the honing stage? Which shift? Which tool? Were other lots affected? Without good records, the answers are guesses, and the same defect can come back next month.

Customer returns are expensive, but they are also one of the most useful pieces of quality information a plant gets. This article explains how to record every return properly and trace it back to the stage that caused it.

## Why customer returns are often handled badly

Most plants handle returns the same way: replace the parts, apologise, and move on. The problem is in what is missing:

- **No single record.** The return is mentioned in an email, a phone call and a gate entry, but nowhere in one place.
- **No link to the original lot.** The returned parts are not connected to the job card, so nobody knows which stages they went through.
- **No check of other lots.** If one lot was bad, others made on the same machine, shift or material may be too.
- **No closure.** Without a clear owner and a due date, the investigation never finishes.

The fix is a simple routine, and records that let you trace a part back through its stages.

## How to record a customer return

Record every return the day it arrives, even before inspection. The record needs:

1. **Customer, part number and quantity returned.**
2. **The customer's complaint** in their own words.
3. **Dispatch reference:** invoice, packing list or delivery challan number.
4. **Lot or job card number**, from the label or the packing list.
5. **Date received** and who received it.
6. **Where the parts are kept**, in a marked, separate area, so they are not mixed with good stock.

If the parts arrive without a lot or job card number, note it clearly. That is a gap to fix in your dispatch labels, and our article on [finished goods traceability and customer complaints]({{ '/blog/finished-goods-traceability-customer-complaint/' | relative_url }}) explains how.

## How to trace a return back to the stage

### Step 1: Confirm the defect

Quality inspects the returned parts and confirms what is wrong, with measurements. Sometimes the complaint is not what it first seems: damage in transit, wrong part sent, or a dimension the customer measured differently.

### Step 2: Find the job card

Using the dispatch reference or the label, find the job card for the lot. If the lot was split during production, find the child lots too.

### Step 3: Walk back through the stages

For each stage on the job card, look at the records: machine, date, shift, operator, quantity, inspection results, rework and any stops. Ask at which stage this feature is made or changed. If the defect is in the bore, look at the stages that machine the bore.

### Step 4: Look for what was different

Compare the faulty lot with lots that were good. Common differences are: a different machine (alternate machine used during a breakdown), a tool change, a new operator, a skipped first piece approval, a rework loop, or a different material heat.

### Step 5: Check other lots at risk

If the cause is linked to a machine, tool, period or material, list every other lot made under the same conditions. Check stock in the plant and, if needed, inform the customer before more parts reach them.

### Step 6: Fix the cause and close the record

Agree the action, for example a change to the first piece checks or a tool life limit, with a name and date. Record it against the return. Close the return only when the action is done and the next lots are checked.

## A customer return checklist

- Return recorded on the day it arrives.
- Parts kept in a separate, marked area.
- Defect confirmed with measurements.
- Job card and any child lots found.
- Every stage reviewed for machine, shift, operator, tools and inspection.
- Other lots at risk listed and checked.
- Action agreed, with an owner and date.
- Return closed only after the action is verified.

## Example: tracing a sample return

*This is an example with sample data, not a real customer.*

For example, 12 of 50 bushes come back with the inside diameter oversize. The trace looks like this:

| Stage | Record found | Notes |
|---|---|---|
| Dispatch | Packing list PL-2210, lot JC-7034 | Lot identified from label |
| Final inspection | 50 accepted, sample check | Bore checked on sample only |
| Honing | 50 pieces, HN-1, day shift | No issue recorded |
| Boring | 30 on CNC-2, 20 on CNC-4 (alternate, CNC-2 stopped) | Split recorded as child lot JC-7034-B |
| Turning | 50 on CNC-1 | No issue recorded |

The quality head measures the returned parts and finds all 12 came from child lot JC-7034-B, bored on the alternate machine. On CNC-4, the first piece check after the machine change was not recorded. The tool offset on CNC-4 was set for a different part.

Actions: a first piece check after every machine change, made a required step; a list of other lots bored on CNC-4 that week, all checked; the customer informed that the cause is found and contained. The record is closed after the next three lots pass.

Split and alternate machine records made the difference. Without them, the plant would only know "lot JC-7034 was bad". See our guide on [split lots]({{ '/blog/split-lots-track-40-of-60-pieces/' | relative_url }}) for how to record these steps.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Finished goods traceability links dispatch to lots and job cards, and semi-finished goods traceability shows every stage each lot went through. Splits, rework, alternate machines and vendor delays are recorded as steps, and the quality management module records inspection, rejections and rework by stage. When a return comes in, the team can follow the lot back stage by stage instead of searching through registers.

## Your next step

Take the last customer return your plant received and try to trace it back to the stage using only your records. Note where the trail breaks. If you would like to see how a return is traced in Athena, [book a demo]({{ '/#demo' | relative_url }}).
