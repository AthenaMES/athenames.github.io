---
title: "Building your own production reports without waiting for IT"
description: "How to build your own production reports without waiting for IT: start from one question, keep clean records, and make simple daily and weekly reports in Excel."
date: 2026-12-10
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-10
email_thread: "1a2589037b1ec6cc"
last_reply_id: "1a2589037b1ec6cc"
---

The plant head wants to know which machine lost the most time last week. The planner has the job cards, the supervisor has the stop register, and the quality head has the rejection sheet. Somebody has to type it all into Excel, and the report arrives on Thursday, when it no longer matters.

In many factories, the answer to "can we get a report for this?" is "ask IT" or "ask the software vendor". Then the request waits in a queue, and by the time the report is ready, the question has changed. So people go back to phone calls and guesswork.

Building your own production reports is not a job for programmers. It needs three things: a clear question, clean records, and a simple layout that a supervisor can read in a minute. This article shows how to do it step by step, with tools most plants already have.

## Why production reports get stuck

Most report requests do not fail because the software is weak. They fail for simpler reasons:

- **The question is vague.** "Give me a production report" can mean fifty different tables. Nobody knows what to build, so nothing gets built.
- **The data is in too many places.** Quantities are in one register, stops in another, rejections in a third, and the three use different job numbers.
- **The records are not clean.** One supervisor writes "CNC-2", another writes "Cnc 2" and a third writes "Machine 2". A report cannot add these up.
- **Only one person knows how.** The report lives in one person's Excel file. When that person is on leave, the report stops.
- **Reports are built once and never used.** A report that nobody reads in a meeting soon disappears.

None of these needs IT to fix. They need a small amount of discipline from the people who own the shop floor.

## Start with the question, not the report

Before you open Excel, write the question in one sentence. Good report questions are short and lead to an action:

- Which three machines lost the most time to stops this week?
- Which jobs are behind their stage due date today?
- Which stage rejected the most pieces this month, and for what reason?
- How many pieces are waiting at each stage right now?

If you cannot name who will act on the answer, and when, the report is not needed yet.

## Keep your records report-ready

A report is only as good as the records under it. Microsoft's own guide to [creating a PivotTable in Excel](https://support.microsoft.com/office/18fb0032-b01a-4c99-9a5f-7ab09edde05a) asks for clean, tabular data: one header row with a unique name for each column, no merged cells, and one type of value in each column. The same rules work for any production report.

For shop floor records, that means:

1. **One row per event.** One row for each entry: a quantity produced, a stop, a rejection. Do not put a whole shift in one cell.
2. **Fixed names for machines, stages and reasons.** Keep one master list and choose from it. Never type a machine name freely.
3. **Dates and times in their own columns.** Not "Tuesday morning" or "after lunch".
4. **The job card number on every row.** This is what links quantity, stops, rejections and dispatch together.
5. **Numbers as numbers.** Write 40 in the quantity column, not "40 pcs" or "approx 40".

If your stop reasons are not yet a fixed list, start there; [writing stop reasons that operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}) explains how.

## How to build a production report: step by step

1. **Write the question and the reader.** For example: "Which machines lost the most time this week? For the Monday review."
2. **List the columns you need.** For this question: date, machine, stop reason, start time, end time, minutes lost. Nothing more.
3. **Collect one week of records in one table.** Copy or export the rows into a single sheet. Check the machine and reason names match the master list.
4. **Summarise with a PivotTable or a simple SUMIF.** Rows for machines, values as the sum of minutes lost. Then sort from largest to smallest.
5. **Add one breakdown, not five.** For the top machine, show minutes by stop reason. Stop there.
6. **Keep the layout fixed.** Same columns, same order, every week. People learn to read it in seconds.
7. **Use it in a meeting.** Put the report on the table at the daily or weekly review. If you run a short daily meeting, see [daily production review meetings that take 15 minutes]({{ '/blog/daily-production-review-meeting-15-minutes/' | relative_url }}).
8. **Write down who owns it.** One person refreshes it, one backup person knows how. Write the steps on one page.

## A worked example

For example, here is a sample stop report for a small machine shop with four CNC turning machines, for one week. The machine names, reasons and minutes are made up to explain the method. They are not from a real customer.

The supervisor's stop entries for the week, once cleaned, add up like this:

| Machine | Setup | Tool change | Waiting for material | Breakdown | Total minutes lost |
| --- | --- | --- | --- | --- | --- |
| CNC-1 | 180 | 60 | 30 | 0 | 270 |
| CNC-2 | 120 | 90 | 240 | 45 | 495 |
| CNC-3 | 150 | 40 | 0 | 120 | 310 |
| CNC-4 | 90 | 50 | 60 | 0 | 200 |

The question was "which machine lost the most time?" The answer is CNC-2, with 495 minutes. The breakdown shows why: 240 of those minutes were spent waiting for material, not on the machine itself.

That changes the action. Nobody needs to call maintenance. The planner and the store keeper need to look at how material is issued to CNC-2, perhaps because it runs many short jobs with different bar sizes. Next week, the same report, with the same layout, shows whether the waiting time came down.

Notice what the report does not have: no colours, no charts, no twenty columns. It answers one question, and it took a supervisor less time to read than to make.

## Common mistakes

- **Building the report before agreeing the question.** You end up with a large file that nobody uses.
- **Fixing bad data inside the report.** If you keep correcting "Cnc 2" to "CNC-2" in Excel every week, fix it at the source instead, with a fixed list.
- **Too many reports.** Five reports that are read are better than thirty that are not. Delete the ones nobody asks for.
- **Changing the layout every week.** People stop trusting a report when they have to learn it again each time.
- **Reports used for blame.** If a report is used to shout at an operator, the next week's entries will be less honest. Use it to find the cause.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators and supervisors record quantities, stops and tools on a computer in their production area, as the work happens, so the records are in one place from the start. Athena includes analytics and reports that the team builds itself, with Excel export, alongside modules for stage-wise planning, shop floor and OEE, quality and dispatch. It needs no sensors or new hardware. You can read more about the [modules]({{ '/#modules' | relative_url }}).

## Your next step

This week, write down the one production question your team asks most often. List the columns needed to answer it, collect one week of records in one clean table, and build a single summary with a PivotTable. Use it in your next review meeting and see if it leads to one clear action.

To see how Athena records shop floor data and lets your team build its own reports, [book a demo]({{ '/#demo' | relative_url }}).
