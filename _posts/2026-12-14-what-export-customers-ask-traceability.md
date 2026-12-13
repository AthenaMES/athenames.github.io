---
title: "What export customers usually ask for in traceability"
description: "What export customers usually ask for in traceability: material certificates, heat numbers, stage records and dispatch links, with a checklist to prepare."
date: 2026-12-14
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-14
email_thread: "1a26d2ceea2c633f"
last_reply_id: "1a26d2ceea2c633f"
---

The first export enquiry feels like a big step. The drawing is clear, the price is agreed, and the sample parts pass. Then the customer's quality team sends a supplier questionnaire. Half of it is about traceability: "How do you link each lot to its raw material? Show us a sample trace from dispatch back to the mill certificate."

For many machine shops in India and other developing economies, this is where the paper system shows its limits. The records exist, but they sit in four different registers, a file of challans and a supervisor's memory. Finding them takes two days. The customer expects the answer in two hours.

This article explains what export customers usually ask for in traceability, why they ask, and a checklist to get your shop floor records ready before the first audit.

## Why export customers care so much about traceability

An export customer is far away. They cannot walk onto your shop floor when a part fails. If a defect reaches their assembly line or their own customer, they need to know three things quickly: which other parts are affected, what caused it, and whether it can happen again.

Traceability answers the first question. Without it, they may have to reject a whole shipment instead of one lot.

Many buyers also work to quality management standards. [ISO 9001](https://www.iso.org/iso-9001-quality-management.html) includes requirements on identifying outputs and on traceability where it is required. Automotive buyers often work to [IATF 16949](https://www.iatfglobaloversight.org/), and many ask suppliers for a Production Part Approval Process (PPAP) package, described in the [AIAG PPAP manual](https://webstore.ansi.org/standards/aiag/aiagppap2006). What your customer or certification body expects in your case is something to confirm with them directly. The requests below are the ones that come up most often in supplier questionnaires and audits.

## What export customers usually ask for in traceability

### 1. Raw material link: heat number and mill certificate

Almost every customer asks: for this lot, which material was used? They want the heat number or batch number of the bar, forging or casting, and the mill test certificate that goes with it. Certificates for metallic products are often issued to [EN 10204](https://knowledge.bsigroup.com/products/metallic-products-types-of-inspection-documents?version=standard). Which certificate type you need is set by the customer or the drawing.

The hard part is not getting the certificate. It is proving which parts came from which heat, after cutting, splits and mixing on the floor. We covered this step by step in [heat number traceability from bar to dispatch]({{ '/blog/heat-number-traceability-bar-to-dispatch/' | relative_url }}).

### 2. Stage-wise production records

Customers want to see each stage the lot went through: which machine, which date and shift, which operator, how many good pieces and how many rejected. If a lot went to an alternate machine, or part of it was reworked, that must show too.

### 3. Inspection records by stage

First piece approval, in-process checks and final inspection records, linked to the same lot. If a dimension was out and the parts were reworked, the customer wants to see the rejection, the rework and the re-inspection, not just a final "OK".

### 4. Subcontracting records

Heat treatment, plating, grinding and other job work done outside. Customers ask which vendor did the work, when the material went out, when it came back, and the vendor's own certificate where one is issued. A gap here is common, because the challan often shows quantity but not lot.

### 5. Dispatch link

Finally, they want to go from their side to yours: from an invoice or packing list number to the lots inside that box. This is the link that lets them contain a problem quickly. Our article on [finished goods traceability and customer complaints]({{ '/blog/finished-goods-traceability-customer-complaint/' | relative_url }}) explains how to build it.

### 6. How long you keep records

Questionnaires usually ask how long records are kept and how fast you can retrieve them. The retention period is set by the customer or the standard they follow, so ask them and write it down.

## A checklist to prepare before the first export audit

Use this as a self-check with your quality head and production planner:

1. **Pick one finished lot from last month.** Try to trace it back to the mill certificate using only your records. Time how long it takes.
2. **Write down every break in the chain.** Where did you have to ask someone from memory? Those are your gaps.
3. **Give every lot one number that never changes.** The job card number is usually the best choice. Write it on the job card, the inspection report, the vendor challan and the packing list.
4. **Record splits as new child lots.** If 60 pieces become 40 and 20, both parts keep the parent number.
5. **Record heat number at cutting**, not later from memory.
6. **Add the lot number to every subcontracting challan**, going out and coming back.
7. **Link the packing list to the lots in each box.**
8. **Keep certificates where they can be found by lot**, not only by supplier and date.
9. **Repeat the trace test** after a month. It should take far less time.

## Example: a sample trace for an export lot

*This is an example with sample data, not a real customer.*

For example, a customer in Europe receives a box of 60 pinion shafts and finds a hardness problem on two pieces. They send the packing list number and ask for a full trace.

| Step | What the record should show |
|---|---|
| Packing list PL-1182 | Box 3 holds lot JC-2045, 60 pieces |
| Job card JC-2045 | Material: EN8 bar, heat number H-7731 |
| Cutting | 62 blanks cut on saw 2, 4 Nov, first shift |
| Turning | 61 good on CNC-4, 1 rejected for diameter |
| Hobbing | 60 good on hobbing machine 1 |
| Heat treatment | Sent to vendor A on challan 4410, 60 pieces, back on 12 Nov with hardness report |
| Final inspection | 60 accepted, 18 Nov |

With this chain, the plant can answer in an hour: the heat number, the vendor, the date of heat treatment, and the other lots that went in the same vendor batch. The customer can contain the problem to those lots instead of the whole order.

On paper, the same answer depends on finding the job card, the vendor challan register and the inspection file, and hoping the lot number was written on all three.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators and supervisors record each action on a computer in their production area, so every stage, inspection, rejection and rework is recorded against the job card as it happens. Semi-finished and finished goods traceability, subcontracting send and receive records, and the dispatch tracker are part of the same system, and splits, rework and alternate machines are recorded as steps. Reports can be exported to Excel when a customer asks for a trace. See all [Athena modules]({{ '/#modules' | relative_url }}).

## Your next step

This week, pick one dispatched lot and run the trace test in the checklist above, with a stopwatch. Write down every gap you find. That list is your plan for being export-ready. If you would like to see how the same trace looks in Athena, [book a demo]({{ '/#demo' | relative_url }}).
