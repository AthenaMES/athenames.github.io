---
title: "Daily production review meetings that take 15 minutes"
description: "How to run a daily production review meeting in 15 minutes: a fixed agenda, the few numbers to bring, who attends, and how to leave with clear actions."
date: 2026-12-09
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-09
email_thread: "1a25369ddf7216fc"
last_reply_id: "1a25369ddf7216fc"
---

It is 9:30 in the morning and the daily production meeting started at 9:00. The planner is still reading out yesterday's figures from the register. The quality head is arguing about a rejection from last week. Two supervisors have left to attend to their machines, and nobody has written down who will do what today.

Most machine shops hold some kind of daily production review meeting. The problem is not the meeting. The problem is that it has no fixed shape, so it grows to fill the time, and people leave without clear actions.

This article shows how to run a daily production review meeting in 15 minutes: what to look at, in what order, who should attend, and how to make sure every problem leaves the room with a name and a time against it.

## Why daily production meetings run long

When the meeting runs for an hour, the causes are usually the same:

- **The numbers are not ready.** Someone has to collect them from registers and job cards during the meeting, so everyone waits.
- **There is no agenda.** The loudest problem of the day takes all the time, and the quiet ones are never raised.
- **Problems are solved in the room.** A detailed technical discussion between two people keeps ten others standing.
- **Old problems come back every day.** Without a written list of open actions, the same issue is discussed again tomorrow.
- **Nothing is written down.** The meeting ends, and by the afternoon each person remembers a different decision.

A short meeting is not about speaking faster. It is about preparing the facts before the meeting, and using the meeting only to decide.

## The shape of a 15-minute daily production review

Many lean plants use short daily meetings at different levels: first at the production area, then with area heads, then with the plant head. The [Lean Enterprise Institute](https://www.lean.org/the-lean-post/articles/how-we-improved-our-tiered-daily-huddles/) calls these tiered daily huddles. You do not need the full system to start. A single, well-run daily meeting is a good first step.

Here is a simple agenda. Keep the times strict, and keep the order the same every day.

| Minutes | Topic | Question to answer |
| --- | --- | --- |
| 0 to 2 | Safety and people | Any accident, near miss or absent key person? |
| 2 to 5 | Yesterday's plan vs actual | Which stages did not finish what was planned, and why? |
| 5 to 8 | Stops and quality | Which machines stopped longest, and what was rejected? |
| 8 to 11 | Dispatch risk | Which orders due this week are behind, and at which stage? |
| 11 to 14 | Actions | Who does what, by when? |
| 14 to 15 | Open actions from earlier | Which earlier actions are closed, and which are late? |

## How to set it up: step by step

1. **Fix the time and the place.** Same time every day, standing, near the shop floor or the planning board. Standing keeps the meeting short. Soon after the shift starts works well, because yesterday's figures are complete.
2. **Keep the attendee list small.** The planner, the shift supervisors, quality, maintenance and stores or tool room. The plant head can join a few days a week. Five to eight people is enough.
3. **Prepare one page before the meeting.** The planner prints or displays the same short sheet every day: planned vs actual by stage, the longest stops, rejections, and orders at risk this week. If the numbers come from job cards and stop entries, use the same stop reasons your operators already record. See [writing stop reasons that operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}).
4. **Talk only about exceptions.** Do not read out every machine. Only discuss what is behind plan, stopped for long, or rejected. Everything on track is skipped.
5. **Take detailed problems outside.** If a discussion needs more than two minutes, name the people who will solve it after the meeting, and move on.
6. **Write every action in one register.** Each action has three things: what, who and by when. Use one register or sheet for all days, not a new page each day.
7. **Review late actions once a week.** On one fixed day, spend the last few minutes on late actions only. If an action is late twice, it moves up, as described in [escalation matrix: making sure delays reach the right person]({{ '/blog/escalation-matrix-delays-reach-right-person/' | relative_url }}).
8. **End on time, even if something is left.** Ending on time is what makes people come back tomorrow.

## A worked example

For example, here is a sample one-page sheet for a machine shop with turning, milling, grinding and a heat treatment vendor. The figures are made up to explain the method. They are not from a real customer.

| Stage | Planned yesterday (pcs) | Actual (pcs) | Gap | Main reason |
| --- | --- | --- | --- | --- |
| Turning | 400 | 380 | 20 | Insert change took longer |
| Milling | 250 | 190 | 60 | Machine M3 breakdown, 2 hours |
| Grinding | 300 | 300 | 0 | On plan |
| Heat treatment (vendor) | 200 received | 120 received | 80 | Vendor lot late |

Orders at risk this week:

- Order for 200 gear shafts, due Friday: 80 pieces still at the heat treatment vendor.
- Order for 150 flanges, due Saturday: milling behind by 60 pieces.

In the meeting, the group skips grinding because it is on plan. It spends two minutes on milling: maintenance confirms M3 is running again, and the planner moves 30 flanges to another milling machine for today. It spends two minutes on the vendor lot: purchase will call the vendor and confirm a receipt time by 2 PM. Turning's 20-piece gap is small and can be recovered on today's shift, so it is noted but not discussed.

The actions written in the register are:

| Action | Who | By when |
| --- | --- | --- |
| Run 30 flanges on milling machine M5 | Milling supervisor | End of today's shift |
| Confirm heat treatment receipt time | Purchase executive | 2 PM today |
| Check if Friday dispatch is safe after vendor reply | Planner | 4 PM today |

That is the whole meeting. Three problems, three names, three times. If the vendor's answer puts Friday at risk, the planner can use the method in [why dispatch dates slip, and how to see it a week earlier]({{ '/blog/why-dispatch-dates-slip-see-week-earlier/' | relative_url }}).

## Common mistakes

- **Collecting the data in the meeting.** If the sheet is not ready at the start, the meeting is already late.
- **Making it a blame session.** If people are criticised in front of others, they will hide problems. Ask "what do we need?", not "whose fault is it?".
- **Too many numbers.** Four or five figures are enough. A sheet with twenty columns is not read.
- **Actions with no name.** "Maintenance will look into it" is not an action. Write the person's name.
- **Cancelling it on busy days.** Busy days are when the meeting matters most. Keep it, and keep it short.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators and supervisors record quantities, stops and tools on a computer in their production area, with no sensors or new hardware, so quantities by stage, stop reasons and rejections are already recorded before the meeting starts. Teams can build their own reports in Athena and export them to Excel, so the planner's one-page sheet can come from the same records each day. Athena also includes stage-wise planning, a dispatch tracker and an escalation matrix.

## Your next step

Tomorrow, try the six-part agenda above with a stopwatch. Prepare the one-page sheet before the meeting, discuss only exceptions, and write every action with a name and a time. After a week, ask the team whether the meeting is shorter and whether fewer problems come back.

To see how Athena gives your team the daily production figures without collecting them by hand, [book a demo]({{ '/#demo' | relative_url }}).
