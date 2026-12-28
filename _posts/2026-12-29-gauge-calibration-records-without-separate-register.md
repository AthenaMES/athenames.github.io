---
title: "Gauge calibration records without a separate register"
description: "Keep gauge and instrument calibration records simple: one master list, clear status labels, and the gauge ID on every inspection record, so audits are easy."
date: 2026-12-29
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-29
email_thread: "1a2ba6a670d4d784"
last_reply_id: "1a2ba6a670d4d784"
---

The customer's auditor picks up a micrometer from the inspection table and asks, "When was this calibrated?" The quality engineer goes to the cupboard and takes out the calibration register. It is a thick book with entries in three different handwritings. The micrometer is in there, but the last entry is fourteen months old. Nobody knows if it was sent again. And nobody can say which lots were checked with it since then.

Most machine shops know that gauges must be calibrated. The hard part is not knowing this. It is keeping track. A separate register sits in a cupboard, away from where gauges are used. It is updated when someone remembers. And it does not connect to the parts those gauges measured.

This article explains how to keep gauge and instrument calibration records simple and useful, without a separate register that nobody looks at.

## Why calibration records matter

Every measurement you record on an inspection report is only as good as the instrument that took it. If a gauge has drifted, good parts can be rejected, or worse, bad parts can be passed.

Quality management standards expect this to be controlled. Under ISO 9001 clause 7.1.5, for example, measuring resources must be suitable for the checks being made, maintained so they stay fit for purpose, and backed by documented evidence ([NQA, a certification body, explains the clause](https://www.nqa.com/en-gb/resources/blog/may-2020/iso-9001-clause-7-1-5)). In India, shops often use calibration laboratories accredited by [NABL](https://nabl-india.org/introduction/), the national accreditation board for testing and calibration laboratories. Your customer may also have its own rules, so check their quality manual.

## The problem with a separate calibration register

- **It is far from the gauges.** Operators and inspectors cannot see the status at the point of use.
- **It is updated late.** Instruments come back from the lab and go straight to use. The register waits.
- **It does not link to inspections.** If a gauge fails calibration, you cannot quickly find which lots it measured.
- **It depends on one person.** When that person is away, nobody knows what is due.

The answer is not a bigger register. It is to put calibration status where people already look.

## Step 1: Make one master list of every gauge

List every measuring instrument used for acceptance decisions: vernier calipers, micrometers, height gauges, bore gauges, plug and ring gauges, thread gauges, dial indicators, surface plates. For each, record:

1. **Gauge ID:** a unique number, marked or tagged on the instrument.
2. **Type and range:** for example, "Micrometer, 25 to 50 mm".
3. **Location:** which inspection table, machine or production area.
4. **Calibration interval:** how often it must be calibrated, based on use, the maker's advice and your customer's needs.
5. **Last calibration date and certificate number.**
6. **Next due date.**
7. **Status:** in use, due, out for calibration, or withdrawn.

Keep this list in one spreadsheet, not a book. Sort it by next due date, so the top of the list shows what needs attention.

## Step 2: Label every gauge with its status

Put a small label on each gauge, or on its box, with the gauge ID and the next due date. Anyone can check the status before using it. Add one simple rule for everyone:

- **If the due date has passed, do not use the gauge.** Hand it to quality.
- **If there is no label, do not use the gauge** for acceptance.
- **If a gauge is dropped or damaged,** stop using it and report it, even if it is within date.

## Step 3: Record the gauge ID on every inspection record

This is the step that removes the need for a separate register. Every time a measurement is recorded, on a first piece approval, an in-process check or a final inspection report, write the gauge ID next to the reading.

Now the inspection record itself shows which instrument was used. If a gauge later fails calibration, you can search the inspection records for its ID and find every lot it measured since its last good calibration. For more on first piece checks, see [first piece approval: a simple routine for every new setup]({{ '/blog/first-piece-approval-routine-new-setup/' | relative_url }}).

## Step 4: Plan calibration like any other job

- **Every month,** quality checks the master list for gauges due in the next 30 days.
- **Plan replacements** before sending gauges out, so inspection does not stop. Keep a spare for gauges that are used every day.
- **When a gauge comes back,** update the master list and the label the same day, and file the certificate by gauge ID.
- **If a gauge fails,** record the result, check the lots it measured, and decide with quality what to do.

## Checklist: are your calibration records audit-ready?

- [ ] Does every measuring instrument have a unique ID?
- [ ] Is there one master list, sorted by next due date?
- [ ] Does every gauge show its next due date on a label?
- [ ] Is the gauge ID written on inspection records?
- [ ] Are certificates filed by gauge ID and easy to find?
- [ ] Is there a written rule for overdue or damaged gauges?

For a wider list of what auditors check, see [preparing shop floor records for a customer audit]({{ '/blog/prepare-shop-floor-records-customer-audit/' | relative_url }}).

## Example: a sample gauge master list

*This is an example with sample data, not a real customer.*

For example, a shop keeps this master list for its final inspection table:

| Gauge ID | Type | Interval | Last calibrated | Next due | Status |
|---|---|---|---|---|---|
| MIC-07 | Micrometer, 25 to 50 mm | 12 months | 10 Jan | 10 Jan | Due soon |
| VC-12 | Vernier caliper, 0 to 150 mm | 12 months | 05 Jun | 05 Jun | In use |
| PG-21 | Plug gauge, 20 mm H7 | 6 months | 18 Aug | 18 Feb | In use |
| BG-03 | Bore gauge, 18 to 35 mm | 12 months | 02 Mar | 02 Mar | In use |

In December, quality sees MIC-07 near the top of the list, due in January. They take a spare micrometer of the same range, with its own ID and a valid label, and send MIC-07 out for calibration. When it returns, the certificate shows it is within limits, so no lots need to be checked again. If it had been out of limits, quality would search the inspection records for "MIC-07" to find every lot it measured.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its quality management and stage-wise traceability keep inspection results linked to the job card, the stage and the lot, so the lots checked at each stage are easy to find. Athena does not replace your calibration certificates or lab. Your gauge master list can stay in Excel, and Athena's reports export to Excel so both sit side by side.

## Your next step

This week, walk your inspection tables and machines and list every gauge used for acceptance. Give each one an ID and a due date label. If you would like to see how Athena links inspection results to each stage and lot, [book a demo]({{ '/#demo' | relative_url }}).
