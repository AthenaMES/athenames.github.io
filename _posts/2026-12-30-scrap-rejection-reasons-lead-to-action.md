---
title: "Recording scrap and rejection reasons that lead to action"
description: "Record scrap and rejection reasons that lead to action: a short reason list, the stage where the defect started, a clear decision, and a weekly review habit."
date: 2026-12-30
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-30
email_thread: "1a2bf9042c4af974"
last_reply_id: "1a2bf9042c4af974"
---

Every month, the quality report says the same thing. "Rejections: a few hundred pieces. Reason: dimension not OK." The plant head reads it, sighs, and asks the team to be more careful. Next month, the number is about the same. Nothing changes, because nothing in the report tells anyone what to change.

Most shops record rejections in some way. A tick mark in a register, a number on the job card, a red tag on a bin. The count is usually there. What is missing is the information that leads to action: which defect, which stage created it, which machine, and what was decided.

This article explains how to record scrap and rejection reasons that lead to action, using simple records your team can keep every day.

## Why "dimension not OK" is not enough

A rejection reason is useful only if it points to a cause someone can fix. Common problems with rejection records:

- **Reasons are too broad.** "Dimension not OK" could mean a worn tool, a wrong offset, a bad fixture or a drawing mistake.
- **The stage that found it is recorded, not the stage that caused it.** A defect found at final inspection may have started at turning.
- **The decision is missing.** Was the part scrapped, reworked, accepted on concession or returned to the vendor?
- **Rejections are counted at month end.** By then, nobody remembers what happened on the 4th.
- **Nobody owns the action.** The report is read, but no one is asked to do anything.

## Step 1: Build a short reason list from real defects

Do not start with a long textbook list. Look at the last month or two of rejected parts and red tags, and group them with your quality head and supervisors. A typical list looks like this:

1. **Oversize or undersize** on a named feature, such as bore, OD or length.
2. **Surface finish not OK.**
3. **Burr or sharp edge.**
4. **Thread not OK.**
5. **Dent, damage or handling mark.**
6. **Material defect**, such as a crack, porosity or wrong grade.
7. **Setup piece**, scrapped while setting the machine.
8. **Vendor process defect**, such as plating or heat treatment not OK.
9. **Other**, with a short note.

Keep the list to about ten reasons. If "Other" is used often, look at the notes and add a reason. Write the reasons in the words your operators and inspectors already use. For more on making reason lists people will actually use, see [writing stop reasons that operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}).

## Step 2: Record six things for every rejection

Each rejection entry should answer six questions:

1. **Which job card and part?**
2. **How many pieces?**
3. **What is the defect?** From the reason list, with the feature if relevant, such as "Oversize, bore 20 H7".
4. **Where was it found?** The stage and inspection point.
5. **Where did it start?** The stage and machine that likely caused it. If unsure, write "to be checked" and update it after review.
6. **What was decided?** Scrap, rework, use as is on concession, or return to vendor.

Point 5 is often skipped, but it is the one that leads to action. A rejection found at final inspection and blamed on final inspection teaches nothing.

## Step 3: Record it when it happens, at the stage

Rejections should be recorded at the stage where they are found, on the same shift, against the job card. This keeps the count on the job card correct, so the next stage and dispatch know how many good pieces are really coming. It also keeps the details fresh: the operator still remembers the tool change, and the inspector still has the part in hand.

If a rejected part goes for rework, record the rework too, so no piece goes missing between stages. See [rework loops: recording them so no piece goes missing]({{ '/blog/rework-loops-record-no-piece-missing/' | relative_url }}).

Keep rejected parts tagged and in a separate marked area until the decision is made. A part without a tag is a part that may end up in the wrong bin.

## Step 4: Review weekly, and pick one action

Rejection records only help if someone looks at them while they are still fresh. Once a week, spend 20 minutes with the quality head, the production head and the supervisors:

- [ ] Sort the week's rejections by reason and count pieces for each.
- [ ] Look at the top two or three reasons only.
- [ ] For each, check which stage and machine they started at.
- [ ] Ask "what changed?" Tool, offset, operator, material lot, fixture, drawing revision.
- [ ] Agree one action for the top reason, with a name and a date.
- [ ] Next week, check whether that reason went down.

Write the actions in a simple list next to the rejection records: date, reason, action, owner, due date, result. When a customer asks how a complaint was followed up, this list is your answer.

## Example: a sample week of rejection records

*This is an example with sample data, not a real customer.*

For example, a shop reviews one week of rejection entries for flange part FL-220:

| Job card | Qty | Defect | Found at | Started at | Decision |
|---|---|---|---|---|---|
| JC-6101 | 6 | Oversize, bore | Final inspection | Boring, VMC-3 | Scrap |
| JC-6104 | 4 | Oversize, bore | Final inspection | Boring, VMC-3 | Scrap |
| JC-6104 | 3 | Burr | Final inspection | Drilling, Drill-2 | Rework |
| JC-6110 | 5 | Oversize, bore | In-process check | Boring, VMC-3 | Scrap |
| JC-6112 | 2 | Dent | Packing | Handling | Use as is, on concession |

Under the old way, this week would read "20 rejections, dimension not OK and others". Now the pattern is clear: 15 of the 20 pieces were oversize on the bore, and all of them started at boring on VMC-3. The team checks the boring tool and finds the insert was being used past its usual life. The action is to set a tool change interval for that insert, with the tool room in-charge as owner. The next week, the team checks whether bore rejections on VMC-3 have come down.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its quality management records rejections stage by stage against the job card, and rework is recorded as its own step, so counts stay correct as parts move. Tool management helps you keep track of tools used at each machine. Rejection reasons can be in your team's own language, and analytics and reports export to Excel for the weekly review.

## Your next step

This week, pull out the last month of rejection records and group them into no more than ten reasons. Then add one column to your rejection entries: "Where did it start?" If you would like to see how Athena records rejections and rework stage by stage, [book a demo]({{ '/#demo' | relative_url }}).
