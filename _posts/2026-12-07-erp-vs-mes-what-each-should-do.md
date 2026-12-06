---
title: "ERP vs MES: what each one should do in a factory"
description: "ERP vs MES in plain words: what the ERP should hold, what the MES should record on the shop floor, and a simple five-step way to split the work between them."
date: 2026-12-07
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-07
email_thread: "1a2491dc83b0063c"
last_reply_id: "1a2491dc83b0063c"
---

Many machine shops bought an ERP a few years ago. Sales orders, purchase, stores, invoices and accounts now run on it. But when the owner asks "where is this order on the shop floor?", the answer still comes from a phone call, a register or a WhatsApp photo of a job card.

So the question comes up: ERP vs MES, do we need both? Should the ERP be stretched to cover the shop floor, or should a separate system do it? Both are called "software for the factory", so the confusion is understandable.

This article explains, in plain words, what each one should do in a factory, where the line between them sits, and how to decide which records belong where.

## ERP vs MES: the simple difference

An ERP (enterprise resource planning) system runs the business side of the factory: what the customer ordered, what we owe suppliers, what stock is in the stores, and what we invoiced this month.

An MES (manufacturing execution system) runs the shop floor side: which job card is on which machine, how many good pieces came off it, why the machine stopped, which lot is at the heat treatment vendor, and who inspected it.

The international standard for connecting these two worlds, ISA-95 (also published as IEC 62264), puts them on two separate levels. [According to ISA](https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard), level 4 is business planning and logistics, such as ERP, and level 3 is manufacturing operations management, such as MES. The standard mainly deals with the interface between those two levels: what information should pass from one to the other.

A useful way to remember it: the ERP thinks in days, orders and money. The MES thinks in shifts, stages and pieces.

## What the ERP should do

The ERP is the record of the business. In a typical machine shop, it should hold:

- Customer and supplier masters, item masters and prices.
- Sales orders with quantities and committed dispatch dates.
- Purchase orders, goods receipt and supplier bills.
- Stores stock: raw material, bought-out parts and finished goods.
- Work orders or production orders at the order level: what to make, how many, by when.
- Delivery notes, invoices, taxes and accounts.

## What the MES should do

The MES is the record of what really happened on the floor, stage by stage. It should hold:

- Job cards and their route: cutting, turning, drilling, vendor stages, grinding, inspection.
- A plan for each stage, with its own date, machine and operator.
- Quantities at every stage: good, rejected and sent for rework.
- Machine stops with reasons, and the time lost.
- Tools issued, returned and changed, with tool life.
- Material sent to and received from subcontractors, lot by lot.
- Inspection results and rejections at each stage.
- Splits, rework loops and moves to alternate machines.

These records change every hour and are made by operators and supervisors, not the accounts team. That is the main reason they sit badly inside most ERPs: the ERP expects clean, final transactions, while the shop floor produces many small, quick entries.

## Where the line usually sits

Here is a simple split that works for most machine shops:

| Question | Answered by |
| --- | --- |
| What did the customer order, and by when? | ERP |
| How much raw material is in the stores? | ERP |
| Which job cards were released for this order? | ERP creates, MES tracks |
| Where is lot 3 of this job card right now? | MES |
| How many good pieces came off turning today? | MES |
| Why did machine 4 stop for two hours? | MES |
| Is the plating vendor late on this lot? | MES |
| How many pieces are ready to dispatch? | MES reports, ERP invoices |
| What did we bill this month? | ERP |

The handover points matter most. The ERP releases the work order or job card to the floor. The MES tracks it through every stage. When finished goods are ready, the result goes back to the ERP for dispatch and invoicing. Our article on [linking sales order, work order and job card in one view]({{ '/blog/link-sales-order-work-order-job-card/' | relative_url }}) explains how to keep that chain unbroken.

## How to decide: a five-step check

1. **List your daily shop floor questions.** Ask the planner, supervisors and quality head what they ask each other every day. Write down 15 to 20 questions.
2. **Mark where each answer comes from today.** ERP screen, Excel, register, phone call or WhatsApp. Be honest.
3. **Sort them into business and floor questions.** Orders, stock and money go to the ERP column. Stages, pieces, stops, tools and vendors go to the MES column.
4. **Check who would make the entry.** If the entry has to be made by an operator at the machine, several times a shift, it belongs in a system built for that, with simple screens near the machine.
5. **Agree the handover points.** Decide where job cards come from, how finished quantities go back, and who owns each master record, so the same data is not typed twice.

If almost all your questions land in the ERP column, you may not need an MES yet. If most of them land in the MES column and are answered by phone calls today, that is the gap.

## A worked example

For example, take a sample order for 500 flanges, due in 15 days. This is made-up data to explain the split, not a real customer.

- **In the ERP:** the sales order for 500 flanges, the raw material stock of 520 blanks, and a work order for 500 pieces with the dispatch date.
- **Handover:** the work order comes to the shop floor as a job card, through an Excel file exported from the ERP.
- **In the MES:** cutting records 520 blanks done. CNC turning records 505 good and 15 rejected, with one stop of 90 minutes for a tool change. The lot is split: 300 pieces go to the plating vendor first, 205 follow two days later. Final inspection records 498 good.
- **Back to the ERP:** 498 finished flanges move to finished goods stock, and the delivery note and invoice are raised.

The ERP shows the order, the stock and the invoice. The MES explains why 498 came out of 520, why 205 pieces reached plating two days later, and which plating lot each flange came from. Neither record is complete without the other.

## Common mistakes

- **Forcing operators to use ERP screens.** Long forms with many fields lead to entries made later from memory, or not at all.
- **Building the shop floor in Excel next to the ERP.** It works until two people edit the same file, or the planner goes on leave.
- **Typing the same job card twice.** Agree one source for each record and one handover point.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. It works alongside your ERP: job cards come in through Excel or CSV files today, and deeper links are reviewed during discovery. On the floor, operators and supervisors record quantities, stops and tools on a computer in their production area, with no sensors or new hardware, and Athena covers stage-wise planning, traceability, subcontracting, quality and dispatch tracking. You can see the full list of modules on the [Athena home page]({{ '/#modules' | relative_url }}).

## Your next step

This week, sit with your planner and one supervisor for 30 minutes. Write down their 15 most common daily questions, and mark which system, register or phone call answers each one today. That list will tell you clearly where your ERP ends and where your shop floor gap begins. For more on that gap, read [why your ERP cannot see your shop floor]({{ '/blog/why-your-erp-cannot-see-your-shop-floor/' | relative_url }}).

To see how Athena works next to an ERP, [book a demo]({{ '/#demo' | relative_url }}).
