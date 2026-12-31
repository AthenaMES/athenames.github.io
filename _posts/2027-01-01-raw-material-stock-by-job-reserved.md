---
title: "Bar and raw material stock by job: knowing what is reserved"
description: "Know what bar and raw material stock is free and what is reserved for each job: a simple reservation list, clear tags in the store, and a weekly check."
date: 2027-01-01
author: Athena team
published: false
hold: false
auto_publish_on: 2027-01-01
email_thread: "1a2c9dd01ce2b7b4"
last_reply_id: "1a2c9dd01ce2b7b4"
---

On Monday, the planner checks the stock sheet. It shows 40 metres of 50 mm EN8 bar, so the planner releases a new job for 300 shafts. On Tuesday, the cutting operator goes to the rack and finds only one bar of that size. The rest was cut last week for another job that is now waiting for its turning slot. Both jobs need the same bar. One customer will be late, and nobody planned it that way.

The problem is not missing stock. The stock sheet showed what was physically in the store, but not what was already promised to other jobs. In many shops, material is "taken" for a job only when it is cut, so the stock sheet looks healthy until the moment the bar is needed.

This article explains how to keep bar and raw material stock by job, so the planner knows what is free and what is reserved before releasing work.

## Why total stock is not enough

- **Stock is promised but not marked.** A job planned for next week needs the bar, but the sheet still shows it as free.
- **Cut pieces sit in the store without a tag.** Cut blanks are counted as bar, or not counted at all.
- **Two planners or supervisors use the same stock.** Each assumes the material is theirs.
- **Customer-supplied material is mixed with your own.** It may look like your stock, but you cannot use it for other jobs.
- **Small remnants are forgotten.** Short end pieces build up and nobody knows if they are useful.

The answer is to look at stock in two parts: what is physically there, and what is already reserved.

## Step 1: List stock by grade, size and heat number

Start with a simple list of what is in the store, using the same names your purchase and planning teams use:

1. **Material grade**, such as EN8, EN19, SS304 or brass.
2. **Size and shape**, such as 50 mm round bar or 40 x 20 mm flat.
3. **Heat number** or mill certificate number, if your customers need traceability.
4. **Quantity**, in the unit you buy in: metres, kg or number of bars.
5. **Location** in the store, such as rack and level.

If your stock is in the ERP, use it as the starting point. The key is that the list matches what is on the rack. Check a few items by hand the first time. For more on why heat numbers matter, see [heat number traceability from bar to dispatch, on a budget]({{ '/blog/heat-number-traceability-bar-to-dispatch/' | relative_url }}).

## Step 2: Reserve material when a job is planned, not when it is cut

This is the main change. When the planner releases a job, they work out how much material it needs and record a reservation:

- **Job card number**
- **Grade and size**
- **Quantity reserved**, including a fair allowance for cutting loss and setup pieces
- **Heat number**, if a specific heat must be used
- **Planned cutting date**

Now the stock list has three numbers for each item: **physical stock**, **reserved**, and **free** (physical minus reserved). The planner looks at the free column before releasing a new job. If you plan cutting by grade and size, this fits in naturally. See [how to plan cutting by material grade and size]({{ '/blog/plan-cutting-material-grade-size/' | relative_url }}).

## Step 3: Tag material in the store

Records alone are not enough if the rack tells a different story. Make the store match the reservations:

- **Tag reserved bars** with the job card number, or move them to a marked "reserved" area.
- **Tag cut blanks** with the job card number, quantity and heat number as soon as they are cut.
- **Keep customer-supplied material separate**, in its own marked area, with the customer's name and challan number.
- **Label useful remnants** with grade, size and length, so they can be used for small jobs.

A simple rule helps: no untagged material leaves the store for cutting.

## Step 4: Release reservations when they are no longer needed

Reservations go out of date. A job is cancelled, the quantity changes, or a different heat is used. Once a week:

- [ ] Check reservations for jobs that are cancelled, finished or on hold.
- [ ] Release any reserved material that is no longer needed.
- [ ] Compare the stock list with a quick count of fast-moving sizes.
- [ ] Check for jobs planned without a reservation.
- [ ] Note sizes where free stock is low, so purchase can act early.

This takes a short time each week and keeps the free column honest.

## Example: a sample stock and reservation sheet

*This is an example with sample data, not a real customer.*

For example, a shop keeps this sheet for one size of bar:

| Grade and size | Heat no. | Physical stock | Reserved for | Reserved qty | Free |
|---|---|---|---|---|---|
| EN8, 50 mm round | H-2211 | 42 m | JC-4810 (cutting Wed) | 30 m | 12 m |
| EN8, 50 mm round | H-2240 | 18 m | None | 0 m | 18 m |
| EN8, 50 mm round | Total | 60 m | | 30 m | 30 m |

The planner receives a new order for shafts that needs about 36 m of EN8 50 mm bar. The physical stock of 60 m looks like enough. But the free stock is only 30 m. Before releasing the job, the planner asks purchase for more bar of this size, and agrees a realistic delivery date with the customer. JC-4810's material stays safe on its tagged rack.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. It is not a stores or inventory system, and it works alongside your ERP through Excel or CSV files, so your stock list can stay where it is. Athena's stage-wise planning starts each job at the first stage, such as cutting, and its traceability links semi-finished and finished goods back through each stage of the job. Subcontracting keeps track of material that goes out to vendors and comes back.

## Your next step

This week, pick your five most used bar sizes and add two columns to your stock sheet: "Reserved for" and "Free". Fill them in for every job already planned. If you would like to see how Athena follows each job from cutting to dispatch, [book a demo]({{ '/#demo' | relative_url }}).
