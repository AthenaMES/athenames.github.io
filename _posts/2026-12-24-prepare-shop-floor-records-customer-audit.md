---
title: "Preparing shop floor records for a customer audit"
description: "Preparing shop floor records for a customer audit: what auditors usually ask to see, a two-week checklist, and how to run a mock trace before the audit day."
date: 2026-12-24
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-24
email_thread: "1a2a0a9b6cc47e88"
last_reply_id: "1a2a0a9b6cc47e88"
---

The email arrives on a Monday: "Our supplier quality team will visit your plant on the 15th for a process audit." The owner forwards it to the quality head. The quality head starts pulling files from cupboards. Job cards are in one room, inspection reports in another, vendor challans with accounts. By the night before the audit, three people are still sorting paper.

On audit day, the auditor picks one part number at random and says, "Show me this lot, from raw material to dispatch." It takes forty minutes and two phone calls. The auditor writes a finding.

Preparing shop floor records for a customer audit does not have to be a last-minute rush. Most of what auditors ask for comes from records you already keep. The work is making sure they are complete, linked to each other, and easy to find. This article explains what to prepare and how.

## What customer auditors usually ask to see

Every customer has their own checklist, and many base it on a quality management standard such as [ISO 9001](https://www.iso.org/iso-9001-quality-management.html). Confirm the scope with the customer before the visit. On the shop floor, auditors usually look at:

- **Traceability:** can you trace a finished lot back to its raw material, stages, machines and inspection results?
- **Process control:** are first piece approvals, in-process checks and final inspection done and recorded?
- **Nonconforming product:** how are rejections recorded, kept apart and decided (rework, scrap, use as is)?
- **Rework:** is reworked material re-inspected, and is the rework recorded against the lot?
- **Subcontracting:** how do you control outside processes such as heat treatment and plating?
- **Measuring equipment:** are gauges identified and calibrated?
- **Training:** are operators trained for the jobs they do?
- **Corrective action:** what happened with past complaints or returns?

You do not need a separate system for each. You need each record to carry the job card number, so they connect.

## A two-week plan to prepare shop floor records

### Week 1: find and fix the gaps

1. **Ask the customer for their checklist** or audit scope, and the part numbers they supply.
2. **Pick three recent lots** of the customer's parts, ideally one simple, one with a vendor stage and one with rework.
3. **Trace each lot from dispatch back to raw material** using only your records. Time it. Note every place where a link is missing.
4. **Check first piece and inspection records** for those lots. Are readings recorded, signed and dated?
5. **Check rejection and rework records.** Is each rejection linked to the job card? Was rework re-inspected?
6. **Check vendor stage records.** Do the challans show the lot or job card number going out and coming back?

### Week 2: organise and rehearse

1. **Fix what you can.** You cannot change old records, and you should not. But you can file them properly and fix the habit for new lots.
2. **Make one index** for each lot you might be asked about: where the job card, inspection reports, challans and dispatch documents are kept.
3. **Check gauge calibration status** on the shop floor and in the quality room.
4. **Brief supervisors and operators.** Auditors often ask operators directly: "What do you check on the first piece? What do you do if a part is rejected?" Operators should answer from their real routine.
5. **Run a mock trace** with someone who did not prepare the records. Pick a random lot and time how long it takes.

## Rules that make audits easier every time

- **Never fill in records after the fact.** An auditor can usually tell, and it damages trust far more than a gap.
- **Keep the job card number on every record**, from cutting to packing list.
- **Record splits, rework and alternate machines** as they happen, not in a notebook.
- **Keep rejected parts tagged and separated** in a marked area.
- **Close the loop on complaints.** Keep the action and the proof that it worked.

## Example: a sample mock trace before an audit

*This is an example with sample data, not a real customer or audit.*

For example, the quality head picks lot JC-8120, 100 pins dispatched last month, and asks the planner to trace it:

| Step | Record | Found in | Time taken |
|---|---|---|---|
| Dispatch | Packing list PL-3044 | Dispatch file | 2 min |
| Final inspection | Report for JC-8120 | Quality room | 5 min |
| Heat treatment | Challan 5512 out, 5530 in | Accounts file | 15 min, lot number missing on return challan |
| Grinding | Job card entries | Job card rack | 3 min |
| Turning | Job card entries, first piece readings | Job card rack | 3 min |
| Cutting | Heat number on cutting register | Stores | 10 min |
| Raw material | Mill certificate for the heat | Stores file | 5 min |

The trace works, but it takes over forty minutes, and the return challan does not show the lot number. Before the audit, the team files a copy of each vendor challan with the job card, and agrees with the heat treatment vendor to write the job card number on every return. A second mock trace on another lot takes much less time.

For what export customers usually add on top, see our article on [what export customers ask for in traceability]({{ '/blog/what-export-customers-ask-traceability/' | relative_url }}).

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Stages, inspection, rejections and rework are recorded against the job card on a computer in each production area, and the subcontracting module keeps send and receive records for vendor stages. Semi-finished and finished goods traceability link these records from material to dispatch, so a trace during an audit is a search, not a search party. Reports can be exported to Excel if the auditor wants a copy. Our guide on [first piece approval]({{ '/blog/first-piece-approval-routine-new-setup/' | relative_url }}) covers one of the records auditors check most often.

## Your next step

This week, pick one lot dispatched last month and run the mock trace above with a stopwatch. Write down where the trail breaks. If you would like to see how an audit trace looks in Athena, [book a demo]({{ '/#demo' | relative_url }}).
