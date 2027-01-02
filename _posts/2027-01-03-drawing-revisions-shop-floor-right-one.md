---
title: "Drawing revisions: making sure the floor uses the right one"
description: "Stop old drawings reaching the machine: one master list, the revision on every job card, a clear way to withdraw old copies, and a check at first piece."
date: 2027-01-03
author: Athena team
published: false
hold: false
auto_publish_on: 2027-01-03
email_thread: "1a2d429772d3a9ca"
last_reply_id: "1a2d429772d3a9ca"
---

The customer sends a revised drawing for a bracket. The bore tolerance is tighter, and a chamfer has been added. The engineer saves it, prints two copies, and gives one to the planner. A week later, 200 brackets are dispatched. The customer rejects all of them. The operator on the VMC had machined them from the old drawing, which was still pinned to the board next to the machine, with a coffee stain on the corner.

Nobody did anything unusual. The new drawing existed. It just did not reach the place where the part was made, and the old one was never taken away.

This article explains how to make sure the shop floor uses the right drawing revision, with simple steps that work on paper and on screen.

## Why the wrong revision reaches the machine

- **Old copies are not withdrawn.** A new print is issued, but the old one stays on the board, in a file or in the operator's drawer.
- **The job card does not show the revision.** The operator has no way to check which drawing is correct.
- **Copies are made from copies.** A photocopy of an old print travels from machine to machine.
- **Drawings arrive by email or WhatsApp.** The engineer has the new one on a phone, but the floor has the printout.
- **Revision changes mid-order.** Part of a lot is made to the old revision and part to the new, with no record of which is which.
- **Nobody checks the revision at first piece.** Inspection checks dimensions against the drawing in hand, even if it is the wrong one.

## Step 1: Keep one master list of current revisions

Make one list, owned by one person (usually engineering or quality), with a row for each part:

1. **Part number**
2. **Customer**
3. **Current drawing revision**, such as Rev C
4. **Date of revision**
5. **What changed**, in one line
6. **Where copies are issued**: which machines, inspection tables or vendors

Only this person updates the list. Everyone else checks it. Keep the electronic drawing files in one folder, named with part number and revision, and move old revisions to a separate "superseded" folder so they are not opened by mistake.

## Step 2: Put the revision on every job card

When a job card is made, write the drawing revision next to the part number. This is a small field, but it connects the job to the right drawing. For other details a job card should carry, see [what a job card should record at every stage: a checklist]({{ '/blog/what-job-card-should-record-every-stage/' | relative_url }}).

Now the operator and inspector can check: does the drawing in my hand match the revision on the job card? If not, stop and ask.

## Step 3: Control printed copies

If drawings are printed for the floor:

- **Stamp each issued copy** as "Controlled copy" with the revision and issue date.
- **Keep an issue list**: which machine or table has which copy.
- **When a revision changes, collect the old copies** from every place on the issue list, and replace them. Tick each one off.
- **Mark old copies clearly** as "Superseded" if you must keep them for reference, and store them away from the floor.
- **Do not allow photocopies** of controlled copies on the floor.

If drawings are shown on a screen at the machine, the same idea applies: only the current revision should be visible from the floor.

## Step 4: Check the revision at first piece approval

First piece approval is the natural place to catch a wrong drawing. Add one line to the first piece checklist:

- **Drawing revision checked:** the revision on the drawing matches the job card and the master list.

If the revisions do not match, the first piece is not approved, whatever the dimensions say. For the full routine, see [first piece approval: a simple routine for every new setup]({{ '/blog/first-piece-approval-routine-new-setup/' | relative_url }}).

## Step 5: Handle a revision change during an order

Sometimes a customer changes the drawing while parts are already in progress. Decide quickly and record the decision:

1. **Find every job card** for the part that is in progress, at a vendor or in stock.
2. **Agree with the customer** what to do with parts made to the old revision: finish as is, rework, or scrap.
3. **Record on each job card** which revision its pieces were made to.
4. **Split the lot** if some pieces are made to the old revision and some to the new, and record the split.
5. **Tell vendors** who do outside processes on the part.

## Checklist: are you protected from wrong revisions?

- [ ] Is there one master list of current drawing revisions?
- [ ] Is the revision written on every job card?
- [ ] Are printed copies stamped and listed?
- [ ] Are old copies collected when a revision changes?
- [ ] Is the revision checked at first piece approval?
- [ ] Is there a routine for revision changes during an order?

## Example: a sample revision change

*This is an example with sample data, not a real customer.*

For example, a customer issues Rev D of bracket BR-55 on Monday. The quality engineer updates the master list and checks the issue list:

| Location | Old copy | Action | Done |
|---|---|---|---|
| VMC-2 | Rev C | Replaced with Rev D | Yes |
| Drilling | Rev C | Replaced with Rev D | Yes |
| Final inspection | Rev C | Replaced with Rev D | Yes |
| Plating vendor | Rev C | Rev D emailed, old copy to be returned | Pending |

Two job cards are open. JC-3310 has finished turning, but no features from the change have been machined yet, so it continues to Rev D, and the job card is updated. JC-3305 is already complete at Rev C. The customer agrees to accept it for this order, and the job card records "Made to Rev C, accepted by customer". At the next first piece on VMC-2, the inspector checks the revision first and finds Rev D on the drawing and the job card.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. It does not manage drawing files, but it records each job stage by stage, with splits, rework and alternate machines as real steps. Its quality management keeps inspection results against the job card, and semi-finished and finished goods traceability helps you find which lots are affected when a revision changes. Job cards can come in from your ERP through Excel or CSV files.

## Your next step

This week, walk the floor and collect every drawing pinned near a machine. Check each one against your current revisions. If you find an old one, you have found your first action. If you would like to see how Athena traces lots stage by stage, [book a demo]({{ '/#demo' | relative_url }}).
