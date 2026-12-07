---
title: "Escalation matrix: making sure delays reach the right person"
description: "How to build a simple escalation matrix for a machine shop, so a machine stop, a missing tool or a late vendor lot reaches the right person in time to act."
date: 2026-12-08
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-08
email_thread: "1a24e43f244a70fd"
last_reply_id: "1a24e43f244a70fd"
---

A CNC machine stops at 10 in the morning because the insert has run out. The operator tells the setter. The setter looks for the store keeper, who is at lunch. By the time the supervisor hears about it, the machine has been idle for two hours, and the planner finds out the next day from the register.

Nobody did anything wrong. Each person passed the problem to the next person they could find. What was missing is a simple rule that says who must hear about a delay, and by when. That rule is called an escalation matrix.

This article explains what an escalation matrix is, why most factories already have one in their heads but not on paper, and how to set up a simple one for your shop floor in a week.

## What an escalation matrix is

An escalation matrix is a table. For each kind of problem, it says three things:

- **Who acts first.** The person closest to the problem, for example the setter or line supervisor.
- **How long they have.** A time limit, agreed in advance, for the problem to be solved or at least under control.
- **Who hears next.** If the time limit passes, the problem moves up one level: supervisor, then production head, then plant head or owner.

The idea is old. Many plants use andon, where an operator signals a problem so that help arrives quickly, and the [Lean Enterprise Institute](https://www.lean.org/the-lean-post/articles/how-and-where-should-i-start-using-andons/) has written about how to start with it. An escalation matrix is the written part of the same idea: it decides where the signal goes if the first person cannot fix it.

## Why delays do not reach the right person

In most machine shops, escalation already happens, but it depends on habit and memory:

- **Problems travel by mouth.** A stop is reported to whoever is nearby. If that person is busy, the message waits.
- **Nobody owns the clock.** There is no agreed time after which a problem must move up. So a two-hour stop and a ten-minute stop are reported the same way, if at all.
- **Seniors hear too much or too little.** Either every small issue reaches the plant head on WhatsApp, or the plant head hears about a big delay only when the customer calls.
- **Vendor and material delays sit outside the floor.** A lot late from the heat treatment vendor is known to purchase, but not to the planner who has promised a dispatch date.
- **Nothing is written down.** After the delay, nobody can tell when it started, who knew, and when action was taken.

A written matrix fixes most of this. It does not need software to start. It needs agreement.

## How to build an escalation matrix: step by step

1. **List the problems that cause most delays.** Sit with your supervisors and list the common ones. Use the same stop reasons your operators already record; if you do not have a clear list yet, see [writing stop reasons that operators will actually use]({{ '/blog/stop-reasons-operators-will-actually-use/' | relative_url }}). Keep it to 8 to 12 problem types to start.
2. **Group them by who can fix them.** Breakdowns go to maintenance. Tool shortages go to the tool room or stores. Quality holds go to quality. Material and vendor delays go to purchase or the planner.
3. **Name a person, not a department, for each level.** "Maintenance" does not answer a phone. Write the name and the shift: for example, the maintenance in-charge for the day shift.
4. **Agree the time limits together.** Each team sets its own limit for its own problems. The limits must be ones people can meet, or they will be ignored. Write them in minutes or hours, not words like "soon".
5. **Decide how the message travels.** A phone call, a message, a note on the board, or an entry in your shop floor system. Whatever you choose, the time the problem started must be written down.
6. **Keep a level for the owner, and use it rarely.** The top level is for delays that put a dispatch date at risk. If the owner hears about everything, they stop reading.
7. **Display the matrix at every production area.** One page, in the language the operators read, next to the machine or the data entry computer.
8. **Review it every week for the first month.** Look at which problems reached the top level, and why. Change names, limits or groups where the matrix did not work.

## A worked example

For example, here is a sample matrix for a small machine shop with turning, milling and grinding, and heat treatment done by a vendor. The names, problems and times are made up to explain the method. They are not from a real customer.

| Problem | Level 1 (acts first) | Time limit | Level 2 | Time limit | Level 3 |
| --- | --- | --- | --- | --- | --- |
| Machine breakdown | Maintenance in-charge | 30 min | Production head | 2 hours | Plant head |
| Tool or insert not available | Tool room in-charge | 20 min | Shift supervisor | 1 hour | Production head |
| First piece rejected | Quality inspector | 30 min | Quality head | 2 hours | Plant head |
| Raw material not issued | Store keeper | 30 min | Planner | 2 hours | Production head |
| Vendor lot late | Purchase executive | 1 day | Planner | 2 days | Plant head |

Now go back to the stopped CNC machine. The operator records "Tool not available" at 10:00. The tool room in-charge is told at once. At 10:20 the insert has still not arrived, so the shift supervisor is told. The supervisor moves a job with a different tool onto that machine, so the machine runs again while the insert is ordered. If it were still idle at 11:20, the production head would hear about it, and could decide whether the job's dispatch date is now at risk.

The same table shows that a late vendor lot has a longer clock. One day late is purchase's job. Two days late means the planner must check dispatch dates, which links to the weekly method in [why dispatch dates slip, and how to see it a week earlier]({{ '/blog/why-dispatch-dates-slip-see-week-earlier/' | relative_url }}).

## Common mistakes

- **Too many problem types.** A matrix with forty rows is never read. Start small and add rows only when a real delay shows a gap.
- **Time limits set by management alone.** If the maintenance team did not agree to 30 minutes, they will not treat it as a promise.
- **Escalation as blame.** If moving a problem up feels like a complaint against someone, people will hide problems. Make it clear that escalation is a request for help.
- **No record of the start time.** Without it, nobody knows when a limit was crossed, and the matrix becomes a poster on the wall.
- **Never reviewing it.** People change shifts and jobs. A matrix with old names sends messages to nobody.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators and supervisors record stops, quantities and tools on a computer in their production area, with no sensors or new hardware, so the time a problem started is written down when it happens. Athena includes an escalation matrix, alongside modules for shop floor and OEE, tool management, quality and subcontracting. Labels, stop reasons and messages can be set up in the team's own language.

## Your next step

This week, take your five most common delays and write a one-page matrix: who acts first, the time limit, and who hears next. Agree it with your supervisors, put it up at each production area, and check after seven days which delays crossed a limit.

To see how Athena records stops and works with an escalation matrix on the shop floor, [book a demo]({{ '/#demo' | relative_url }}).
