---
title: "Comparing two heat treatment vendors with your own data"
description: "How to compare two heat treatment vendors with your own data: lead time, on-time delivery, hardness results and rejections, measured fairly on similar lots."
date: 2026-11-30
author: Athena team
published: false
hold: false
auto_publish_on: 2026-11-30
email_thread: "1a22511085b92950"
last_reply_id: "1a22511085b92950"
---

Most machine shops that send parts out for hardening use more than one vendor. One is close by and cheap. The other is further away but has a better furnace. When a lot goes wrong, someone says, "We should move everything to the other vendor." A month later, the other vendor has a bad week, and the talk starts again.

The trouble is not the vendors. It is that the comparison is made from memory. One bad lot is remembered for months. Ten good lots are forgotten the day they arrive.

Comparing two heat treatment vendors with your own data takes the emotion out of the decision. You already have most of the data: challans, receipt dates and inspection reports. This article shows what to compare, how to make the comparison fair, and how to read the result.

## Why heat treatment needs a careful comparison

Heat treatment is one of the hardest vendor stages to judge. Price is easy to see. The rest is not:

- **Time.** A furnace runs in batches. Your lot may wait for a full load, so lead time can swing a lot from lot to lot.
- **Quality you cannot see.** A hardened shaft looks the same whether the case depth is right or wrong. Only a test shows the difference.
- **Problems that appear later.** Distortion may only show at grinding. A soft spot may only show when the customer complains.

So a fair comparison must look at time, quality and cost together, on similar work, over enough lots.

## What to compare

Pick a small set of measures and use the same ones for both vendors:

1. **Average lead time:** days from the date a lot leaves your gate to the date it is received back.
2. **Slowest lot:** the longest lead time in the period. This tells the planner how much margin to keep.
3. **On-time delivery:** lots received on or before the due date, out of all lots due.
4. **In full:** lots where the full quantity came back.
5. **First-check pass:** lots where your incoming hardness check met the drawing on the first check, without re-treatment.
6. **Rejections after heat treatment:** pieces rejected for cracks, distortion or wrong hardness, found at incoming inspection or at the next stage.
7. **Re-treatment:** lots sent back to the vendor for a second cycle.
8. **Cost per piece or per kg:** the rate on the bill, plus transport if one vendor is further away.

Our article on [measuring vendor lead time and on-time delivery]({{ '/blog/measure-vendor-lead-time-on-time-delivery/' | relative_url }}) explains the first four measures in detail.

## Make the comparison fair

A comparison is only useful if both vendors are judged on the same kind of work.

- **Same process.** Compare case hardening with case hardening, not case hardening at one vendor with induction hardening at the other.
- **Similar parts.** A small pin and a large gear behave very differently in a furnace. Compare within a part family where you can.
- **Same specification.** Hardness and case depth requirements should match. Case depth is usually measured to a method named on the drawing, for example [ISO 2639](https://www.iso.org/standard/30695.html) for carburised and hardened cases. Check that both vendors report it the same way.
- **Same inspection at your end.** Use the same incoming check, the same instrument and the same sampling for both vendors.
- **Enough lots.** Two or three lots per vendor prove very little. Wait for at least one or two months of normal work.
- **Your own share of the blame.** Note lots that left your gate late, came with no due date, or were sent with unclear instructions. Do not count those against the vendor.

## How to compare two heat treatment vendors: step by step

1. **List every lot sent to either vendor** in the chosen period: job card, part, process, quantity, date sent, due date, date received and quantity received. A clean [send and receive record]({{ '/blog/track-material-subcontractors-challans-not-enough/' | relative_url }}) makes this easy.
2. **Add the incoming inspection result** for each lot: hardness passed or failed at first check, pieces rejected, and any re-treatment.
3. **Add rejections found at the next stage**, such as grinding, and link them back to the heat treatment lot.
4. **Remove the lots that are not comparable**, and write down why.
5. **Calculate the measures** for each vendor, side by side.
6. **Talk to both vendors** about their weak points before deciding. They may know the cause.
7. **Decide what to change**, and check the same table again next month.

## A worked example

For example, take a sample machine shop (not a real customer) that sends gear shafts for case hardening to two vendors, called Vendor A and Vendor B here. Each lot gets a due date when it leaves the gate. These are sample figures for three months, shown only to explain the method.

| Measure | Vendor A | Vendor B |
| --- | --- | --- |
| Lots sent | 10 | 8 |
| Pieces sent | 1,000 | 760 |
| Average lead time | 7.0 days | 5.5 days |
| Slowest lot | 9 days | 11 days |
| On time | 9 of 10 lots | 5 of 8 lots |
| In full | 10 of 10 lots | 7 of 8 lots |
| Hardness passed at first check | 8 of 10 lots | 8 of 8 lots |
| Pieces rejected after heat treatment | 12 | 3 |
| Lots re-treated | 2 | 0 |

What the team learns from this sample:

1. **Vendor B is faster on average, but less predictable.** Its average is 5.5 days, yet its slowest lot took 11 days and 3 of 8 lots were late. A planner using B must keep a wide margin.
2. **Vendor A is steady on time, but has a quality issue.** Two lots failed the hardness check and went back for re-treatment, and 12 pieces were rejected against 3 at B.
3. **Neither vendor is simply "better".** A is easier to plan around. B gives better hardness results and fewer rejections on this part.

The team does not move everything to one vendor. It shares the hardness results with Vendor A and asks for a review of its process for this part. It asks Vendor B to warn the planner when a lot will miss its due date. Both actions are checked in next month's table.

## Common mistakes

- **Comparing only price.** A cheaper rate can cost more once re-treatment, rejections and late jobs are added.
- **Judging on one bad lot.** Look at the full period.
- **Mixing part families or processes.** The averages will hide the real difference.
- **Losing the link between a rejection and its lot.** If a cracked piece at grinding cannot be traced back to its heat treatment lot, the comparison is incomplete.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Its subcontracting module gives each vendor stage its own due date and keeps send and receive records against every job card. Its quality management module records inspection, rejections and rework by stage, so a rejection can be linked to the heat treatment stage where it came from. The team can build its own reports from these records and export them to Excel to compare vendors side by side.

## Your next step

This week, take the last month of lots sent to your two heat treatment vendors and fill in the table above with your own figures. Even a rough first version will show where each vendor is strong, and what to discuss with them.

To see how vendor stages and stage-wise quality records work in Athena, [book a demo]({{ '/#demo' | relative_url }}).
