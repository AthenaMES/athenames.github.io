---
title: "Keeping production records running through power cuts"
description: "Keeping production records running through power cuts: protect shop floor computers, set a paper fallback, and catch up entries correctly once power returns."
date: 2026-12-25
author: Athena team
published: false
hold: false
auto_publish_on: 2026-12-25
email_thread: "1a2a5d0561be3410"
last_reply_id: "1a2a5d0561be3410"
---

The power goes off at 11:20 in the morning. The machines stop. The generator takes a few minutes to start, and the CNCs come back one by one. But the computer in the production area does not come back. It was not on the UPS. When it finally starts, the operator has lost the entry they were making, and nobody remembers exactly when the machines stopped and started.

For many factories in India and other developing economies, power cuts are part of normal life. A shop floor system that only works when the power is perfect will fail in the first month. The good news is that keeping production records running through power cuts is mostly about simple planning: protecting the right equipment, having a short paper fallback, and catching up correctly.

## Why power cuts break shop floor records

Power cuts cause three different problems for records:

- **Lost entries.** A computer without backup power switches off in the middle of an entry. The operator has to start again, or forgets.
- **Wrong times.** Nobody notes when the machines stopped and restarted. Later, the stop is guessed, or not recorded at all.
- **Gaps that stay gaps.** Entries that should be made after power returns are skipped, because everyone is busy restarting machines.

Each of these makes the data less trustworthy. If OEE, stop reasons and job status are wrong after every power cut, planners stop relying on them.

## Step 1: Put the right equipment on backup power

Make a short list of everything the shop floor records depend on, and check each one:

1. **Production area computers.** Each one should be on a UPS that lasts long enough for the generator to start, or for the operator to save and shut down safely.
2. **Network equipment.** Switches, Wi-Fi access points and the internet router. If the computer stays on but the network goes off, entries still cannot be saved.
3. **The server**, if you use a local server. It needs its own UPS and a clean shutdown if power stays off for long.
4. **Printers or label printers**, if dispatch or stores depend on them.

Test each UPS every few months by switching off the mains for a few minutes. Batteries wear out, and a UPS that has not been tested may not work when you need it.

If you are still deciding where your shop floor software should run, our article on [local server or cloud for a factory with unreliable internet]({{ '/blog/local-server-or-cloud-unreliable-internet/' | relative_url }}) explains how power and internet affect that choice.

## Step 2: Record the power cut itself

A power cut is a stop, and it should be recorded like one. Add "Power cut" as a stop reason that operators can use. Ask operators to record:

- when the machine stopped;
- when power came back;
- when the machine was ready to run again (after homing, warm-up or re-setting).

The gap between power coming back and the machine being ready is often longer than people think, especially on CNC machines that need to re-reference or check tools. Recording it shows the real cost of each cut.

## Step 3: Keep a simple paper fallback

Even with good backup power, some cuts will be long, or the generator will fail. For those times, keep a one-page paper sheet at each production area computer:

| Machine | Job card | Time stopped | Time restarted | Good qty | Rejected qty | Operator |
|---|---|---|---|---|---|---|
| | | | | | | |

The rule is simple: if the computer is off, write on the sheet. When the computer is back, the sheet is entered and then marked "entered" with the time and initials. Do not let the sheet become a second register that lives forever.

## Step 4: Catch up correctly after power returns

When power is back and the computer is running:

1. **Enter the paper sheet first**, before new entries, so the order of events stays right.
2. **Use the actual times** from the sheet, not the time of entry.
3. **Check job cards that were in progress** during the cut: did any stage get skipped, or any piece get scrapped during the restart?
4. **Ask the supervisor to check** that all machines in the area have a stop recorded for the cut.

## A checklist for every production area

- Computer on a tested UPS.
- Network switch and Wi-Fi on backup power.
- "Power cut" available as a stop reason.
- Paper fallback sheet at the computer.
- Rule agreed: sheet first, then new entries.
- Supervisor checks after every cut.
- UPS tested every few months, with the date written on it.

## Example: a sample power cut record

*This is an example with sample data, not a real factory.*

For example, the turning area loses power from 11:20 to 11:35. The generator does not start, so the area runs on UPS for the computer and network only. The operators use the paper sheet:

| Machine | Job card | Stopped | Power back | Ready to run | Note |
|---|---|---|---|---|---|
| CNC-1 | JC-9011 | 11:20 | 11:35 | 11:48 | Re-reference and tool check |
| CNC-2 | JC-9015 | 11:20 | 11:35 | 11:42 | |
| CNC-3 | JC-9020 | 11:20 | 11:35 | 11:55 | 1 piece scrapped mid-cut |

At 12:00, the supervisor enters the sheet. The stop on each machine is recorded with the reason "Power cut", and the scrapped piece on CNC-3 is recorded as a rejection against JC-9020. In the weekly review, the planner sees that the 15-minute cut cost each machine more than 15 minutes, because of the restart time.

## Where Athena fits

Athena is shop floor software (MES) for machine shops, built by NMTG inside an operating factory. It needs no IoT, sensors or new hardware: operators record quantity, stops and tools on a computer in their production area, usually one computer per area shared by the operators of about four machines, so there are only a few computers to protect with backup power. Stop reasons, including power cuts, can be set up in your team's own language, and OEE is calculated from those entries. Whether Athena runs on a local server or in the cloud is decided together with each plant. For setting up those computers, see [one computer per production area]({{ '/blog/one-computer-per-production-area-setup/' | relative_url }}).

## Your next step

This week, walk each production area and check one thing: if the power goes off now, does the computer, the network switch and the Wi-Fi stay on? Write down every gap. If you would like to talk through how Athena works in plants with frequent power cuts, [book a demo]({{ '/#demo' | relative_url }}).
