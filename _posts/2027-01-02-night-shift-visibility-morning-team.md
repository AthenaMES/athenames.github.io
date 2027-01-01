---
title: "Night shift visibility: what the morning team should see"
description: "Give the morning team a clear view of the night shift: one page with output against plan, stops, rejections and open problems, built from records, not memory."
date: 2027-01-02
author: Athena team
published: false
hold: false
auto_publish_on: 2027-01-02
email_thread: "1a2cf0327035fc40"
last_reply_id: "1a2cf0327035fc40"
---

At 8:15 in the morning, the production head walks onto the floor and asks the first question of the day: "How did the night go?" The day supervisor does not know yet. The night supervisor has already left. One operator says VMC-3 was down for a while. Another says a lot was rejected, but is not sure which one. By 10 o'clock, the picture is clearer, but two hours of the day shift have gone by without knowing what needs attention first.

Night shifts are common in machine shops that need more machine hours. They are also the shift that managers see least. The work happens while most decision makers are at home, and the morning team has to piece it together from notes, memory and phone calls.

This article explains what the morning team should see about the night shift at a glance, and how to build that view from simple records.

## Why the night shift is hard to see

- **Fewer people are on duty.** Often one supervisor covers the whole floor, with no planner, no stores and limited quality support.
- **Problems wait until morning.** A machine stops at 2 AM, and the person who can fix it arrives at 9.
- **Handover is rushed.** The night team is tired and wants to go home. The day team is just arriving.
- **Records are filled at the end.** Entries made at 6 AM from memory are less accurate.
- **The morning meeting starts with questions, not answers.**

A good shift handover helps. See [shift handover notes that do not get lost between shifts]({{ '/blog/shift-handover-notes-not-lost/' | relative_url }}). But handover notes are only half the answer. The morning team also needs a short, standard view of the facts.

## What the morning team should see at a glance

Keep it to one page or one screen. If it is longer, nobody reads it before the meeting. The view should answer six questions:

1. **Output against plan, by machine.** Which machines ran their planned jobs, and which fell short?
2. **Stops and reasons.** Which machines stopped, for how long, and why?
3. **Rejections.** Which job cards had rejections, how many pieces, and what defect?
4. **Jobs finished and ready.** Which lots finished a stage and are waiting for the next one, inspection or a vendor?
5. **Open problems.** What is still unresolved: a machine down, a tool missing, a quality hold?
6. **Anything that affects dispatch today.** Is any job due today or tomorrow now at risk?

Everything else can wait for the daily review.

## Step 1: Make night records reliable

The morning view is only as good as the records behind it. For the night shift:

- **Record quantities at the end of each job**, not only at the end of the shift.
- **Record stops when they happen**, with a reason from the fixed list, and the time.
- **Record rejections at the stage** against the job card, with the defect.
- **Give the night supervisor a short checklist** to confirm before leaving: all jobs updated, stops closed or marked open, rejected parts tagged.

## Step 2: Prepare the view before the day team arrives

Decide who prepares the morning view and when. One simple option is for the night supervisor to prepare it in the last half hour of the shift, from the records. If your records are digital, much of it can come straight from the entries.

Use the same format every day. A fixed format means people know where to look, and gaps are easy to spot.

## Step 3: Use it to start the day, not to blame the night

Start the daily production review with the night view on the table. For a simple way to run that meeting, see [daily production review meetings that take 15 minutes]({{ '/blog/daily-production-review-meeting-15-minutes/' | relative_url }}).

- **Look at open problems first.** They need action now.
- **Then look at dispatch risks.** Decide what to move or expedite.
- **Then look at stops and rejections.** Pick one to follow up.

Avoid using the view to blame the night team. If night output is low because there was no setter or no inspector, that is a support problem, and the fix is in planning, not in a lecture.

## Step 4: Give the night shift what it needs

A clear morning view often shows the same gaps again and again. Use it to improve the night shift itself:

- **Plan long runs for the night**, with setups done in the day shift where possible.
- **Issue material and tools before the day team leaves.**
- **Agree who the night supervisor can call** for a breakdown or quality hold, and when.
- **Do first piece approval before handover** for jobs that start at night, where you can.

## Checklist: does your morning team see the night shift clearly?

- [ ] Is there a one-page view of the night shift ready before the day starts?
- [ ] Does it show output against plan for each machine?
- [ ] Are stops shown with reasons and duration?
- [ ] Are rejections shown against job cards?
- [ ] Are open problems and dispatch risks listed first?
- [ ] Is the same format used every day?

## Example: a sample morning view

*This is an example with sample data, not a real customer.*

For example, the night supervisor prepares this view at 7:30 AM:

| Machine | Job card | Planned | Done | Stops | Rejections | Open issue |
|---|---|---|---|---|---|---|
| CNC-1 | JC-7201 | 120 | 118 | None | 2, burr | None |
| CNC-2 | JC-7205 | 90 | 90 | None | 0 | Lot ready for inspection |
| VMC-3 | JC-7210 | 60 | 35 | 2 h, tool not available | 0 | Insert still short |
| VMC-4 | JC-7212 | 80 | 80 | None | 0 | None |

The morning meeting starts with VMC-3. The tool room issues inserts by 8:30, and the planner checks that JC-7210 can still make its dispatch tomorrow. Quality picks up the JC-7205 lot for inspection first thing. The two burr rejections on CNC-1 are noted for the weekly rejection review. The whole discussion takes a few minutes, because the facts are already on one page.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators record quantities, stops and rejections on a computer in their production area during the shift, with no IoT, sensors or new hardware, and OEE is calculated from those entries. Stage-wise planning and the dispatch tracker help you compare work done with the plan, and the escalation matrix helps delays reach the right person. Analytics and reports, with Excel export, help the morning team see the night shift without waiting for phone calls.

## Your next step

This week, agree the six questions above with your supervisors and try a one-page night view for five mornings. Keep what helps and drop what nobody reads. If you would like to see how Athena shows each shift's work, [book a demo]({{ '/#demo' | relative_url }}).
