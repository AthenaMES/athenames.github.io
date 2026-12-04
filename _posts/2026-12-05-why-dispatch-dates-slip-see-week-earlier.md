---
title: "Why dispatch dates slip, and how to see it a week earlier"
description: "Why dispatch dates slip in machine shops, and a simple weekly method to spot a late order a week early, using stage due dates and the job card's real position."
date: 2026-12-05
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-05
email_thread: "1a23ed0d39f001ec"
last_reply_id: "1a23ed0d39f001ec"
---

In most machine shops, a late dispatch is discovered on the day it was due. The customer calls, the sales person walks to the shop floor, and only then does someone find that the lot is still at the heat treatment vendor, or that 30 pieces are waiting for grinding.

The dispatch date did not slip on that day. It slipped a week or two earlier, at one stage, and nobody saw it. The job card was on a rack, the planner's sheet said "in progress", and the supervisor was busy with today's work.

This article explains why dispatch dates slip, where the delay usually starts, and a simple weekly method to see a late order about a week before the dispatch date, while there is still time to act.

## Why dispatch dates slip

A dispatch date is usually one date on the sales order. But the work behind it has many stages: cutting, turning, drilling, a vendor stage, grinding, inspection and packing. Each stage has its own small delays. When only the final date is watched, these small delays add up quietly.

The common reasons we see on shop floors:

- **No date for each stage.** If the only date is the dispatch date, every stage feels it has time. Our article on [stage-wise production planning]({{ '/blog/stage-wise-production-planning-one-due-date/' | relative_url }}) explains why one due date is not enough.
- **Vendor stages taken on trust.** Material goes out for heat treatment or plating, and the return date is a promise, not a record.
- **Short quantities found late.** Rejections and rework reduce the good quantity, but nobody compares it with the order quantity until packing.
- **Material and tools not ready.** The lot reaches a machine that is busy, or the right bar size or insert is not in stock.
- **Priorities changed by phone.** An urgent order jumps the queue, and the orders it pushed back are not re-planned.

## The idea: watch stages, not only the final date

Retail and consumer companies measure delivery as on-time, in-full (OTIF). McKinsey describes it as a check of whether shipments [arrive on time and in the quantity ordered](https://www.mckinsey.com/capabilities/operations/our-insights/defining-on-time-in-full-in-the-consumer-sector). The same two questions work inside a machine shop, but you ask them at every stage, not only at the gate:

1. Is this lot at the stage it should be at today?
2. Is the good quantity still enough to complete the order?

If the answer to either is "no" a week before dispatch, the order is already late. You just have not been told yet.

## How to see a late dispatch a week earlier: step by step

1. **Write a latest finish date for each stage.** Work backwards from the dispatch date. Packing finishes on the dispatch date, final inspection the day before, grinding before that, and so on. Use your normal time for each stage, and real vendor lead times for outside stages. Our guide to [planning vendor stages around real lead times]({{ '/blog/plan-vendor-stages-real-lead-times/' | relative_url }}) shows how.
2. **Record where each lot really is.** Every time a lot finishes a stage, the operator or supervisor records the date and the good, rejected and rework quantities against the job card. A lot at a vendor is recorded as sent, with the date.
3. **Compare the two every day, or at least twice a week.** For each open order, look at the stage the lot is at and the latest finish date of that stage. If today is past that date, the lot is behind.
4. **Check the quantity too.** Add up good pieces at the current stage plus pieces in rework. If that is less than the order quantity, the order will be short unless more blanks are started now.
5. **Make a "seven-day list".** Every Monday, list all orders due for dispatch in the next 7 to 10 days. Mark each one green (on track), amber (one stage behind) or red (behind by more than one stage, short in quantity, or stuck at a vendor).
6. **Act on amber and red the same day.** Choices include: move the lot to an alternate machine, call the vendor with the exact challan and quantity, start extra blanks, split the lot and dispatch part on time, or tell the customer early with a new date.
7. **Give each red order one owner.** One person follows it until it is green or the customer has agreed a new date.

## A worked example

For example, here is a sample order for 200 drive shafts, due for dispatch on day 20. This is made-up data to explain the method, not a real customer.

The planner works backwards and writes the latest finish date for each stage:

| Stage | Latest finish day | Actual position on day 13 |
| --- | --- | --- |
| Cutting | Day 3 | Done day 3, 200 good |
| CNC turning | Day 7 | Done day 8, 192 good, 8 rejected |
| Drilling | Day 9 | Done day 10, 192 good |
| Heat treatment (vendor) | Day 14 | Sent day 11, not back yet |
| Grinding | Day 17 | Not started |
| Final inspection | Day 19 | Not started |
| Packing and dispatch | Day 20 | Not started |

On day 13, the Monday review shows two warnings:

- The lot is one to two days behind since turning, and the vendor has had the material for two days with a return due on day 14.
- Only 192 good pieces remain for an order of 200, and grinding often has a few rejections of its own.

The order is marked red. That same day, the planner starts 10 more blanks for the 8 short pieces plus a small margin, the purchase person calls the vendor with the challan number to confirm the return date, and grinding time is booked for days 15 to 17. If the vendor cannot return by day 15, the customer is told on day 13 that 200 pieces will go on day 21 or 22, or that 190 can go on day 20 and the rest two days later.

Without the stage dates, the same order would look "in progress" until about day 19, when grinding finds itself short of both time and pieces.

## Common mistakes

- **Only the planner looks at the list.** The supervisor and purchase person must see it too, because they fix most red orders.
- **Updating positions once a week.** If the stage entries are written up on Friday from memory, the list is wrong on Monday. Record each stage when it finishes.
- **Ignoring quantity.** An order that is on time but short is still a late order.
- **Keeping the bad news inside.** Customers usually accept a new date given a week early far better than a phone call on the dispatch day.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its stage-wise planning gives each stage its own date, and operators and supervisors record each stage, with quantities, on a computer in their production area, with no sensors or new hardware. Vendor stages are recorded with due dates and send and receive records, and splits, rework and alternate machines are recorded as steps. The dispatch tracker and planning module, along with the escalation matrix, help the team see which orders are behind and make sure the delay reaches the right person. You can see all the modules on the [Athena home page]({{ '/#modules' | relative_url }}).

## Your next step

This Monday, take every order due for dispatch in the next 10 days. For each one, write the stage it should be at today and the stage it is really at, with the good quantity. Mark them green, amber or red, and act on the red ones before lunch.

To see how Athena shows stage-wise progress against dispatch dates, [book a demo]({{ '/#demo' | relative_url }}).
