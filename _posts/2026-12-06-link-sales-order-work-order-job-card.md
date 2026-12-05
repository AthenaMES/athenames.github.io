---
title: "Linking sales order, work order and job card in one view"
description: "How to link sales order, work order and job card in one view, so anyone can trace an order to the shop floor and see its real stage, quantity and dispatch risk."
date: 2026-12-06
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-06
email_thread: "1a243f723e677f9e"
last_reply_id: "1a243f723e677f9e"
---

A customer calls and asks, "Where is my order?" The sales person opens the sales order in the ERP. It shows the order quantity and the promised date, and nothing else. The planner has a work order sheet in Excel. The shop floor has job cards on a rack. Nobody can answer the question without walking to the machines.

The problem is not missing data. Each paper and file has part of the answer. The problem is that the sales order, the work order and the job card are not linked, so nobody can follow one order from the customer's request down to the pieces on a machine.

This article explains what each document does, why the link breaks, and how to build one simple view that connects sales order, work order and job card.

## Three documents, three different questions

Most machine shops use three documents for one order, even if they call them by different names:

- **Sales order.** The customer's request: part, quantity, price and dispatch date. It answers "what did we promise?"
- **Work order.** The plant's decision to make something: which part, how many, from which material, by when. It answers "what did we decide to make?" One sales order can create several work orders, and one work order can serve several sales orders.
- **Job card.** The lot that travels on the shop floor, stage by stage. It answers "what is really happening?" One work order is often split into more than one job card, for example by heat number or by machine.

The international standard [ISA-95](https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard) describes the same split at a larger scale: business planning (the ERP side) and manufacturing operations (the shop floor side) are separate layers, and the standard defines the information that should pass between them. In a small factory, the sales order sits on the business side, the job card on the shop floor side, and the work order is the bridge.

## Why the link breaks

The link usually breaks in quiet, everyday ways:

- **Different numbers in different places.** The ERP has SO-2381, the planner writes "Ravi's order" in Excel, and the job card says only the part number.
- **One work order, many sales orders.** The planner combines two orders for the same part into one batch to save setups. Later, nobody knows which pieces belong to which customer.
- **Lots split on the floor.** Forty pieces go ahead to the next stage and twenty wait for rework. The job card number stays the same, but now there are two lots.
- **Vendor stages.** Material goes out on a challan that carries the part number, not the sales order.
- **Changes by phone.** The customer changes the quantity or date, the ERP is updated, and the work order and job cards are not.

Together, these small breaks mean the answer depends on one person's memory.

## How to link sales order, work order and job card: step by step

1. **Agree one number for each document.** Use the ERP sales order number as it is. Give work orders and job cards their own simple series, for example WO-0412 and JC-1042. Never reuse a number.
2. **Write the parent number on every child.** Each work order carries its sales order number or numbers. Each job card carries its work order number. If you split a job card, the new card carries the parent job card number too.
3. **Record quantities at every link.** When a work order serves two sales orders, write how many pieces are for each. When a work order is split into job cards, write the quantity on each card. The totals must add up.
4. **Write the same numbers on challans and inspection reports.** This keeps the chain unbroken outside the machine shop.
5. **Keep one register or sheet that joins them.** One row per job card, with columns for sales order, work order, part, quantity, current stage, good quantity and dispatch date. This is the "one view".
6. **Update the current stage when a stage finishes, not at the end of the day.** A view that is a day old answers yesterday's question.
7. **When the customer changes an order, change it in one place and follow the chain.** Find every work order and job card linked to that sales order, and update the quantity or date on each.

## A worked example

For example, here is sample data for a plant making flange couplings. It is made up to explain the method and is not a real customer.

Two customers order the same part:

- SO-2381: 300 pieces, dispatch on 20 Dec.
- SO-2394: 200 pieces, dispatch on 27 Dec.

The planner combines them into one work order, WO-0412, for 500 pieces, to cut setups. The cutting stage splits WO-0412 into two job cards by bar heat number: JC-1042 with 300 pieces and JC-1043 with 200 pieces. Later, 20 pieces of JC-1042 go for rework and are tracked as JC-1042-R.

The one view looks like this:

| Job card | Work order | Sales order | Quantity | Current stage | Good so far | Dispatch date |
| --- | --- | --- | --- | --- | --- | --- |
| JC-1042 | WO-0412 | SO-2381 | 280 | Grinding | 280 | 20 Dec |
| JC-1042-R | WO-0412 | SO-2381 | 20 | Rework turning | 0 | 20 Dec |
| JC-1043 | WO-0412 | SO-2394 | 200 | Drilling | 196 | 27 Dec |

Now the sales person can answer both customers in one minute. SO-2381 has 280 pieces at grinding and 20 in rework, so the 20 Dec date depends on the rework lot. SO-2394 is at drilling with 4 rejected, so it is short by 4 pieces unless more blanks are started.

Without the link, the planner sees "WO-0412: 476 good" and thinks both orders are fine.

## Common mistakes

- **Linking only at the start.** The link is written when the work order is made, and then lost when the lot is split or sent to a vendor.
- **Mixing customers in one lot without quantities.** Combining orders is fine. Not writing how many pieces belong to each order is the problem.
- **Keeping the view with one person.** If only the planner can read the sheet, every question still goes through the planner.

When this view is in place, two other jobs become easier. Seeing a late dispatch early, as described in [why dispatch dates slip]({{ '/blog/why-dispatch-dates-slip-see-week-earlier/' | relative_url }}), starts from knowing which job cards belong to which order. And [finished goods traceability]({{ '/blog/finished-goods-traceability-customer-complaint/' | relative_url }}) depends on the same chain, read backwards from a complaint.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. It works alongside your ERP: job cards come in through Excel or CSV files today, and deeper links are reviewed during discovery. Operators and supervisors then record each stage on a computer in their production area, with no sensors or new hardware, and splits, rework, alternate machines and vendor delays are recorded as steps. The dispatch tracker and planning module, along with semi-finished and finished goods traceability, help the team follow each order from job card to dispatch.

## Your next step

Pick five open sales orders today. For each one, write down every work order and job card linked to it, with quantities. Where you cannot find the link, you have found the place where your chain breaks. Fix the numbering there first.

To see how Athena follows job cards from the shop floor to dispatch, [book a demo]({{ '/#demo' | relative_url }}).
