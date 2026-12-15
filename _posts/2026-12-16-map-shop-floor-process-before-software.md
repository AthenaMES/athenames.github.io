---
title: "Mapping your shop floor process before you buy software"
description: "Mapping your shop floor process before you buy software: a simple walk-the-floor method to record every stage, record and exception, with a sample map."
date: 2026-12-16
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-16
email_thread: "1a27776be3dbe46e"
last_reply_id: "1a27776be3dbe46e"
---

Most software projects in small factories start in the wrong place. The owner sees a demo, likes the screens, and asks, "Can it do our work?" The vendor says yes. Nobody has written down what "our work" actually is.

Then go-live week arrives. The software expects every job to follow the same path. On the shop floor, one job goes to an alternate machine, another comes back from the plater short by ten pieces, and a third needs rework after final inspection. The supervisor goes back to the register, and the software becomes an extra job.

Mapping your shop floor process before you buy software prevents this. It is not a consultant's exercise. It is a few days of walking the floor with a notebook, and it pays back in every vendor meeting that follows.

## Why mapping your shop floor process comes first

A process map is a plain picture of how a job moves through your plant: from the sales order to dispatch, stage by stage, with every record that is made along the way.

It helps in three ways:

- **You see your real process, not the one in the ISO manual.** Most plants find steps nobody wrote down: a deburring table, a re-inspection, a stores check before heat treatment.
- **You can test vendors properly.** Instead of a general demo, you hand them your map and ask them to show your exceptions.
- **Your team agrees on one version.** The planner, supervisor and quality head often describe the same job differently. The map makes those differences visible before they become software settings.

## What to capture for each stage

For every stage a job passes through, write down the same set of facts. A simple table works:

| Fact to capture | Why it matters |
|---|---|
| Stage name and machine or area | The basic step in the route |
| Who records it, and where | Operator, supervisor or stores; at the machine or in the office |
| What is recorded today | Job card, register, Excel, WhatsApp message |
| Quantity in, good, rejected | Where counts are taken and where they get lost |
| Inspection at this stage | First piece, in-process, final |
| What can go wrong | Split, rework, alternate machine, vendor delay, tool change |
| Who needs to know | Planner, quality, dispatch, owner |

The last two rows are the most important. Software handles the normal path easily. Your exceptions decide whether it fits.

## How to map your shop floor process in five steps

### Step 1: Pick two or three real jobs

Do not map "a typical job". Pick real job cards from this week: one simple, one with a vendor stage, and one that had a problem. Real jobs keep the map honest.

### Step 2: Walk the floor with the job card

Start at the stores or cutting, and follow each job stage by stage. At each stage, ask the operator or supervisor: "What do you write down here? Where? Who sees it next?" Take photos of registers and forms (with permission). Note every place a number is copied from one paper to another.

### Step 3: Write the stages in order

On a large sheet or whiteboard, write each stage as a box, left to right. Mark vendor stages in a different colour. Draw a loop for rework. Draw a branch where a lot can split. If a job can go to an alternate machine, show both.

### Step 4: Mark the records and the gaps

Under each box, write what record is made today. Then mark the gaps: places where nobody records anything, where a count is only in someone's head, or where information reaches the planner late. Our guide on [what a job card should record at every stage]({{ '/blog/what-job-card-should-record-every-stage/' | relative_url }}) is a useful checklist here.

### Step 5: Review the map with the team

Put the planner, supervisors, quality head and stores in one room for an hour. Walk through the map together. Correct it. Agree on one version and date it. This is the document you take to every vendor.

## A checklist before you take the map to vendors

1. Every stage of your two or three sample jobs is on the map.
2. Vendor stages show what goes out, what comes back and which challan is used.
3. Rework, splits and alternate machines are drawn, not just noted.
4. Each stage shows who records it and where.
5. Inspection points are marked.
6. Gaps are marked clearly in a different colour.
7. The planner, supervisors and quality head have agreed on the map.
8. You have a short list of the three exceptions that cause the most trouble.

## Example: a sample map for one job

*This is an example with sample data, not a real factory.*

For example, a job card for 60 flanges follows this route:

| Stage | Recorded today | Exception seen | Gap |
|---|---|---|---|
| Cutting (saw 1) | Cutting register | None | Heat number not written |
| Turning (CNC-2) | Job card, quantity only | Moved to CNC-5 on breakdown | Machine change not recorded |
| Drilling (VMC-1) | Job card | 40 pieces moved ahead, 20 waited for a fixture | Split not recorded, only total |
| Zinc plating (vendor) | Delivery challan | Came back two days late | Return date only on challan file |
| Final inspection | Inspection report | 3 pieces sent for rework | Rework not linked to job card |
| Dispatch | Packing list | None | Job card number not on packing list |

With this map, the team walks into each vendor demo with six specific questions. "Show us how the machine change from CNC-2 to CNC-5 is recorded." "Show us the 40 and 20 split." The answers say much more than a general demo.

Once you have the map, our guide on [how to choose shop floor software]({{ '/blog/choose-shop-floor-software-small-factory/' | relative_url }}) gives ten questions to ask alongside it.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Every Athena implementation starts with detailed process mapping of your shop floor, followed by setup and configuration, hands-on training role by role, and go-live zone by zone. Splits, rework, alternate machines and vendor delays are recorded as steps, so the exceptions on your map have a place in the system. If you have already mapped your process, bring the map to the first meeting.

## Your next step

This week, pick one job card with a vendor stage and one with a problem, and walk them through the floor with a notebook. Draw the stages on one sheet and mark the gaps. If you would like to go through your map with us, [book a demo]({{ '/#demo' | relative_url }}).
