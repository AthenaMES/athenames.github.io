---
title: "Tool life tracking for small machine shops: a simple method"
description: "Tool life tracking for small machine shops: set a life per tool in pieces, record issue, change and return at the machine, and review edges that fail early."
date: 2026-12-04
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-04
email_thread: "1a239aaf40989bec"
last_reply_id: "1a239aaf40989bec"
---

In most small machine shops, tools are changed by feel. The operator hears a change in sound, sees a burr, or the inspector rejects a diameter, and only then is the insert indexed. Some edges are thrown away half used. Others run until they break.

Tool life tracking fixes this with a simple habit: decide how many pieces each tool should make, count them, and write down why every tool was changed. You do not need sensors or a tool presetter to start. A tool crib register, a machine-side record and one weekly review are enough.

This article shows how to set it up step by step, with a worked example from one CNC lathe.

## Why tool life tracking matters in a small shop

The cost of a tool is not only its price. A tool that fails early also costs:

- **Rejected or reworked pieces**, when the edge wears out mid-batch and sizes drift.
- **Machine time**, for the unplanned change, the new offsets and the first-piece check.
- **Damaged holders and fixtures**, when an insert breaks instead of being changed in time.

Without records, nobody can say whether a tool failed early because of the tool, the material, the program or the way it was set. Each problem is argued from memory.

Tool life tracking also feeds OEE. A tool change is a stop, and rejections from a worn tool are a quality loss. Our article on [the six big losses on a machine shop floor]({{ '/blog/six-big-losses-machine-shop-floor/' | relative_url }}) shows where these minutes go.

## What "tool life" means on the shop floor

In tool testing, tool life is the cutting time until the edge reaches an agreed wear limit. The standard [ISO 3685](https://www.iso.org/standard/9151.html) sets out how such tests are done for turning tools. A small shop does not need laboratory tests. It needs a practical life it can count.

Use the unit your operators already count:

- **Pieces per edge** for inserts on repeat jobs. This is the easiest to count.
- **Holes per drill or tap** for drilling and tapping.

Start with the number your best operator already trusts, and adjust it later from your records.

## How to set up tool life tracking: step by step

1. **Choose the tools to track first.** Start with costly tools, tools that cause rejections when worn, and tools on your busiest machines. Ten to fifteen are enough.
2. **Give every tracked tool an ID.** For inserts, the ID is the tool type and the machine position (for example, T03 finish turning on Lathe 2). For drills, taps and reamers, mark each tool with a number so it can be issued and returned.
3. **Set a planned life for each tool on each job.** Write it in pieces per edge or holes per tool. The same insert can have a different life on a different material, so set it per job or per material group.
4. **Record issue and return at the tool crib.** Note the date, tool ID, machine, job card and who took it. When it comes back, note whether it is reusable, for regrinding or scrap.
5. **Record every tool change at the machine.** The operator writes the tool ID, the piece count at the change and one reason from a short list.
6. **Keep the change reasons short and fixed.** For example: planned life reached, size drifting, poor finish, chipped edge, broken, wrong grade, setup error. Free text is hard to add up.
7. **Review once a week.** Compare actual life with planned life for each tool. Look at edges that failed early and ask why. Change the planned life only when the records support it.

## A simple tool life record: what to write

Each tool change needs only a few fields:

| Field | Example |
| --- | --- |
| Date and shift | 4 Dec, shift 1 |
| Machine and tool position | Lathe 2, T03 |
| Tool and grade | Finishing insert, grade as per process sheet |
| Job card and part | JC-1042, pinion shaft |
| Pieces made on this edge | 118 |
| Planned life | 120 pieces per edge |
| Reason for change | Planned life reached |
| Changed by | Operator name |

## A worked example: ten edges on one CNC lathe

For example, take a finishing insert on one CNC lathe machining a batch of shafts in one steel grade. This is sample data, not a real customer, shown only to explain the method. The planned life is 120 pieces per edge.

| Edge | Pieces made | Reason for change |
| --- | --- | --- |
| 1 | 120 | Planned life reached |
| 2 | 118 | Planned life reached |
| 3 | 72 | Size drifting |
| 4 | 120 | Planned life reached |
| 5 | 35 | Broken |
| 6 | 120 | Planned life reached |
| 7 | 80 | Size drifting |
| 8 | 120 | Planned life reached |
| 9 | 119 | Planned life reached |
| 10 | 76 | Size drifting |

The ten edges made 980 pieces, an average of 98 pieces per edge against a plan of 120. Here is what the supervisor learns:

1. **Six edges reached their planned life.** The planned life is realistic for this job, so the target is not the problem.
2. **Three edges failed early with size drifting**, at 72, 80 and 76 pieces. All three were on the night shift. That points to a difference in how the tool is set or how coolant is checked on that shift, not to the insert itself.
3. **One edge broke at 35 pieces.** The operator's note says a bar with a hard spot was loaded. The supervisor checks the heat number of that bar and the material certificate before blaming the tool.
4. **The job card link helps quality.** The team can check the pieces made just before each early change first.

Without records, the shop might have bought a costlier insert. With them, the first fix is a setting sheet and a coolant check for the night shift.

## Common mistakes to avoid

- **Tracking every tool from day one.** Operators stop writing when the list is too long. Start small and add tools once the habit is set.
- **Using free text for reasons.** "Tool bad" cannot be counted. Use the fixed list and add a short note only when needed.
- **Using the records to blame operators.** Early failures usually come from settings, material or programs. If operators fear blame, the records will stop being honest.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its tool management module records tool issue, return and tool life, and operators record quantity, stops and tools at the machine on a computer in their production area, with no sensors or new hardware. Rejections and rework are recorded by stage in the quality module, so a tool change can be checked against the pieces made around it. The team can build its own tool reports and export them to Excel. See all the [Athena modules]({{ '/#modules' | relative_url }}).

## Your next step

Pick five costly tools on your busiest machine. Give each one an ID, write a planned life in pieces, and ask operators to record the piece count and one reason at every change for two weeks. Then sit with the supervisor and look at every edge that failed early.

To see how Athena records tool issue, return and tool life at the machine, [book a demo]({{ '/#demo' | relative_url }}).
