---
title: "From WhatsApp groups to structured shop floor updates"
description: "Move shop floor updates out of WhatsApp groups: sort the messages, give each update a fixed home, and keep chat only for talk. A simple four-week plan inside."
date: 2026-12-26
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-26
email_thread: "1a2aaf8e40f09b17"
last_reply_id: "1a2aaf8e40f09b17"
---

It is 6:40 in the evening. The plant head scrolls through the "Production Team" WhatsApp group to answer one question from a customer: has lot JC-7310 finished turning? There are hundreds of new messages since morning. Photos of job cards, voice notes, "ok sir", a birthday wish, a vendor's phone number, three messages about a different part. The answer is in there somewhere. Ten minutes later, the plant head calls the supervisor instead.

WhatsApp groups are fast and everyone already uses them. The problem is not the app. The problem is that one chat is doing many jobs at once: reporting production, raising problems, asking for material, sharing photos and making small talk. Updates that should become records end up as messages that scroll away.

This article explains how to move shop floor updates from WhatsApp groups to structured updates, step by step, without banning WhatsApp or upsetting the team.

## What goes wrong when updates live in a chat

- **Updates are hard to find later.** To know what happened on a lot, someone has to scroll, search and guess.
- **The same update is sent in different ways.** One supervisor sends a photo, another sends a voice note, a third writes "done".
- **Nothing adds up.** You cannot total pieces produced or count stops from a chat. Someone types it all into Excel at night, if at all.
- **Records leave with people.** When a supervisor changes their phone or leaves, their part of the history goes with them.
- **Nobody knows who has acted.** A problem is posted, five people read it, and each thinks someone else will handle it.

A chat was never built to be a production record. For a wider look at when Excel and chat stop being enough, see [signs your factory has outgrown Excel and WhatsApp]({{ '/blog/signs-factory-outgrown-excel-whatsapp/' | relative_url }}).

## Step 1: Sort one week of messages

Before changing anything, find out what the group is actually used for. Take one normal week of messages from your main production group. Go through them with a supervisor and put each message into one of these buckets:

1. **Production updates:** quantity done, stage finished, lot moved.
2. **Stops and problems:** breakdown, no material, waiting for setup, quality issue.
3. **Requests:** material, tools, gauges, an inspector, a forklift.
4. **Vendor and dispatch news:** material sent out, material back, truck arrived.
5. **Instructions:** change in priority, new job released, customer request.
6. **Talk:** questions, discussion, greetings, everything else.

You do not need exact counts. You need to see which kinds of updates repeat every day, because those should become records.

## Step 2: Give each repeating update a fixed home

For each bucket except "Talk", decide where that update should be recorded from now on, who records it, and when. Write it on one page.

| Update | Who records it | When | Where it goes |
|---|---|---|---|
| Quantity done at a stage | Operator | End of each job or shift | Job card or production entry |
| Machine stop and reason | Operator | When the stop starts and ends | Stop entry with a fixed reason list |
| Material or tool request | Operator or supervisor | When needed | Request list for stores or tool room |
| Material sent to or back from a vendor | Stores or planner | When the challan is made | Vendor stage record against the job card |
| Priority change | Planner | When it changes | Updated production plan |

The rule is simple: if an update will be needed later, to add up, to trace or to review, it needs a fixed home with a fixed format. A chat message is not a fixed home.

## Step 3: Keep WhatsApp for talk, not for records

Do not try to ban WhatsApp. It is still useful for quick talk. Instead, agree on clear rules:

- **Record first, then message if needed.** If a machine stops, the operator records the stop and reason first. A message to the supervisor can follow.
- **No production numbers in the group.** "Done 40 pieces" goes into the record, not the chat.
- **Photos support a record, they do not replace it.** A photo of a defect is fine, but the rejection must be recorded against the job card.
- **Urgent problems follow the escalation route.** Decide who is told first, and who next if nothing happens in a set time. See [how an escalation matrix makes delays reach the right person]({{ '/blog/escalation-matrix-delays-reach-right-person/' | relative_url }}).
- **One group, one purpose.** If you keep groups, give each a clear name and purpose, such as "Maintenance requests" or "Dispatch coordination".

## Step 4: Move one update type at a time

Change one habit at a time, starting with the update that causes the most scrolling. For most shop floors, that is production quantity or machine stops.

### A simple four-week plan

1. **Week 1:** Sort the messages and agree on the one-page table above with supervisors.
2. **Week 2:** Move production quantity updates to the job card or production entry. Supervisors stop asking for quantities on WhatsApp and check the record instead.
3. **Week 3:** Move machine stops and reasons. Keep the reason list short and in words operators use.
4. **Week 4:** Move vendor and dispatch updates. Review what is still being sent on the group, and decide if it needs a home.

The most important part is that **supervisors and managers stop asking in the chat**. If the plant head keeps asking "how many done?" on WhatsApp, operators will keep answering there. Leaders must look at the record first.

## Checklist: is the move working?

- [ ] Can you answer "where is lot X?" without opening WhatsApp?
- [ ] Are production quantities recorded in one format by every operator?
- [ ] Are machine stops recorded with a reason from a fixed list?
- [ ] Has the number of work messages in the group gone down?
- [ ] Do supervisors check records before asking questions?

## Example: one day's updates, before and after

*This is an example with sample data, not a real customer.*

For example, in a shop with eight CNC machines, a supervisor reviews one day's group messages about lot JC-7310, 120 flanges:

| Time | WhatsApp message | Where it should go |
|---|---|---|
| 09:15 | Photo of job card, "turning started" | Stage start on job card JC-7310 |
| 11:40 | "VMC-2 stopped, no insert" | Stop entry: VMC-2, reason "Tool not available" |
| 11:42 | "Send insert to VMC-2 pls" | Tool request to tool room |
| 14:30 | Voice note: "80 done, 2 reject" | Quantity entry: 80 good, 2 rejected, with reason |
| 17:05 | "Balance 38 tomorrow" | Remaining quantity shows from the record itself |

After the change, the same day produces three entries and one request. Next evening, when the customer asks about JC-7310, the plant head opens the job card and sees that 80 pieces have finished turning, 2 were rejected and 38 are still in progress. No calls are needed.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators record quantities, stops and tools on a computer in their production area, usually one computer shared by the operators of about four machines, with no IoT, sensors or new hardware. Stage-wise planning, the dispatch tracker, subcontracting and the escalation matrix give each kind of update a fixed home, and labels and stop reasons can be in your team's own language. Analytics and reports can be exported to Excel, so the planner no longer retypes the day from a chat.

## Your next step

This week, export or scroll through one week of your main production group and sort the messages into the six buckets above. It shows you which updates to move first. If you would like to see how Athena records these updates on the shop floor, [book a demo]({{ '/#demo' | relative_url }}).
