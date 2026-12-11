---
title: "Local server or cloud for a factory with unreliable internet"
description: "Local server or cloud for shop floor software when the internet drops often? A simple way to test your connection, compare both options and plan for outages."
date: 2026-12-12
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-12
email_thread: "1a262e511008ac8e"
last_reply_id: "1a262e511008ac8e"
---

The internet in the plant drops twice before lunch. The office says the line is fine. The shop floor says it is never fine. Now the owner wants to move job cards and production records onto software, and the first question in the meeting is simple: if the internet goes, does the shop floor stop?

It is a fair question for many factories in India and other developing economies. Choosing between a local server or cloud is not a question of which is more modern. It is a question of what keeps your shop floor records running on a bad day.

This article explains the difference, how to test your own connection, and a checklist to decide with your team.

## Local server or cloud: what each one means

**Cloud** means the software and the data sit in a data centre outside your factory. Your computers reach it over the internet. The US standards body NIST, in its [definition of cloud computing](https://csrc.nist.gov/pubs/sp/800/145/final), lists "broad network access" as one of the basic features of cloud: the service is reached over the network. In simple words, no network, no cloud.

**Local server** means one computer inside your factory runs the software and keeps the data. The computers in each production area connect to it over the factory's own network (cables or Wi-Fi). The outside internet is not needed for daily entries. It is needed only for remote support, off-site backups or access from home.

## Where each option can fail

**With cloud, the weak point is the internet line.** If it drops, operators cannot save entries until it comes back. Paper notes start again, to be typed in later. But you do not have to look after a server.

**With a local server, the weak point is the server and your own network.** The internet can drop and the shop floor keeps working. But if the server's disk fails, or the room has no power backup, everything stops. Someone in the plant must own the server, its power and its backups.

So the real question is: which do you trust more, your internet line or your ability to look after one server?

## Step 1: measure your internet for two weeks

Do not decide on feelings. Keep a simple log for two weeks:

1. Put a notebook or a one-sheet register next to a computer in a production area, not in the office.
2. Every time the internet stops working, write the date, the start time and the end time.
3. Write the shift, and what else was happening (power cut, rain, a nearby road digging).
4. Ask the night shift to keep the same log.

At the end of two weeks, add up the number of drops, the total minutes and the longest single drop. The longest drop matters most. Operators can wait five minutes. They cannot wait three hours.

## Step 2: check power and the network inside the plant

Many "internet problems" are really power or cabling problems inside the factory. Walk the floor with your maintenance person and check:

- Does the internet router have a UPS (battery backup)? If the power cuts, does the router go off too?
- Does each production area computer have a UPS?
- Does Wi-Fi reach every production area, or does it drop near the large machines?
- Is there a second internet line from a different provider, even a mobile data dongle, as a backup?

If you go for a local server, add one more question: is there a clean, dry, locked place for the server, with its own UPS?

## Step 3: plan your backups, whichever you choose

Production records are business records. The US cybersecurity agency CISA's [guidance on backing up business data](https://www.cisa.gov/back-business-data) suggests the 3-2-1 rule: three copies of important files, on two types of storage, with one copy kept away from your business location. It also suggests testing that you can actually restore the data.

For a factory, that means:

- **Local server:** an automatic daily backup to a second disk, plus a copy that leaves the building (cloud storage or a drive taken home by the owner each week).
- **Cloud:** ask your provider how often they back up, where the copies are kept, and how you can get your own export of the data.

## Step 4: decide with this checklist

Go through these questions with the owner, the plant head and whoever looks after computers. Also agree a paper fallback, because even good systems go down, and a backup you have never restored is only a hope.

1. How many internet drops did we log in two weeks, and how long was the longest one?
2. Do we have a second internet line or a backup connection?
3. Do our router and production area computers have UPS backup?
4. Is there a person in the plant who can own a server: power, updates, backups?
5. Is there a safe place to keep a server?
6. Do the owner or managers need to see records from outside the factory?

As a rough guide: if the longest drops are long and frequent, and you have someone who can look after a server, a local server is the safer start. If the line is mostly stable, you have a backup connection, and nobody in the plant can own a server, cloud is often simpler.

## A worked example

For example, imagine a forging and machining unit with three production areas: cutting, CNC turning and inspection. This is sample data to explain the method, not a real customer.

The supervisor kept the two-week internet log at the CNC area computer:

| Week | Drops logged | Total minutes down | Longest single drop | Main cause noted |
| --- | --- | --- | --- | --- |
| Week 1 | 6 | 140 | 70 minutes | Power cut, router had no UPS |
| Week 2 | 4 | 95 | 45 minutes | Provider line fault in rain |

The week 1 drops came mostly during power cuts, because the router had no battery backup, so they added a UPS to the router first. The provider faults remained, and a 70-minute drop in a busy shift means a stack of paper entries to type in later.

The plant had one person who already looked after the accounts computer and its backups. So they chose a local server in the office, on its own UPS, with a weekly copy of the backup taken off-site. They kept a one-page paper form at each production area for emergencies, with the same fields as the screen.

The decision came from a log, not from an argument.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. Operators and supervisors record each action on a computer in their production area, usually one computer shared by the operators of about four machines, with no sensors or new hardware. Whether Athena runs on a local server or in the cloud is decided together with each plant, as part of the proposal. Implementation starts with detailed process mapping of your shop floor, followed by setup, training and go-live zone by zone. If you are planning the computers themselves, read [one computer per production area]({{ '/blog/one-computer-per-production-area-setup/' | relative_url }}).

## Your next step

Start the two-week internet log tomorrow, at a production area computer, on every shift. Bring the totals and the longest drop to your next review meeting, and walk through the checklist above. If you are also deciding what the ERP and the shop floor system should each do, see [ERP vs MES: what each one should do]({{ '/blog/erp-vs-mes-what-each-should-do/' | relative_url }}).

To talk through local server or cloud for your own plant, [book a demo]({{ '/#demo' | relative_url }}).
