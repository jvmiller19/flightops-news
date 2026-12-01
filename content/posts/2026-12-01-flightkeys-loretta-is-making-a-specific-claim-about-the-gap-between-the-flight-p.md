---
title: "FLIGHTKEYS' LORETTA Is Making a Specific Claim About the Gap Between the Flight Plan and the Flightdeck"
date: 2026-12-01
tags: ["flight planning", "efb", "cockpit tools", "european aviation"]
summary: "Austrian flight planning challenger FLIGHTKEYS is developing LORETTA, an EFB Electronic Flight Folder designed to close the persistent data handoff gap between the optimized flight plan in dispatch and what flight crews actually see on their tablets in the cockpit."
draft: false
---

The flight planning stack at most airlines is actually two separate systems with a seam between them — a seam that can cost time, accuracy, and in some cases, the value of whatever optimization the flight planning engine computed in the first place. On one side you have the route optimizer, running cost-index calculations, weather avoidance logic, track-system selection, and step climb profiles. On the other side, you have the pilot's EFB, displaying a flight folder assembled from some combination of ACARS datalink, ground-based PDF generation, and document management software. The connection between those two worlds has historically been less tight than the industry tends to admit.

Flightkeys, the Vienna-based flight planning challenger best known for its cloud-native FLIGHTKEYS 5D optimizer, is making a pointed argument about that gap with LORETTA — its EFB Electronic Flight Folder introduced at the Airline and Aerospace MRO & Flight Ops IT Conference. The pitch is direct: LORETTA is specifically designed to close the loop between dispatch and what flight crews actually work with in the cockpit. That framing matters because it's naming a problem the industry mostly papers over rather than treats as an architectural priority.

## Why the Dispatch-to-Cockpit Handoff Is Harder Than It Looks

The challenge isn't that airlines lack data — it's that the data doesn't always travel from where it's computed to where it needs to be used in a form the pilot can act on. <cite index="33-3,33-4">FLIGHTKEYS 5D calculates and re-optimizes each flight multiple times across the lifecycle, from long-term planning weeks before departure through pre-flight trajectory filing, in-flight re-optimization, and post-flight evaluation. That's a substantial amount of computation happening across a wide time horizon. The question LORETTA is implicitly asking is: how much of that optimization actually reaches the flightdeck in a usable form, at the right moment?

This isn't a theoretical concern. From time I've spent on the product and delivery side of flight ops software, the integration between a flight planning system and a pilot-facing EFB is rarely what it appears on a vendor feature sheet. The data feed can exist and still not deliver the right information at the right phase of flight without significant workflow design work on top of it. <cite index="32-8">LORETTA's positioning as an Electronic Flight Folder is explicitly about closing the loop between dispatch and what flight crews actually see and work with in the cockpit — which is a workflow claim, not just a data-transmission claim, and those two things are genuinely different.

## The Competitive Timing Is Interesting

Flightkeys is developing LORETTA at a moment when the broader flight planning market is in notable flux. <cite index="31-1,31-2">Lufthansa is exploring a sale of Lido and NetLine, the flagship software at its Lufthansa Systems subsidiary, in a deal the Financial Times put at close to €1 billion, with private equity seen as the likely buyer. <cite index="31-4">Lido plans the route and fuel for each flight, while NetLine handles scheduling, aircraft and crew assignment, and disruption recovery. That's a substantial installed base potentially facing ownership transition, and transitions like that create evaluation windows that challengers rarely get during normal commercial cycles.

<cite index="31-7,31-8">Flightkeys 5D is a cloud-based flight planning and optimization system founded in Vienna in 2015; Southwest Airlines moved its entire network of roughly 4,500 daily flights onto it between June and October 2024. The Southwest win established that FLIGHTKEYS 5D can operate at genuine scale. LORETTA is an attempt to extend that footprint into the cockpit itself, which would give Flightkeys a connected story from optimizer to flight folder — the kind of end-to-end architecture that makes switching costs stickier for airlines already running 5D.

## What Makes This a Deep Dive Worth Watching

The EFB Electronic Flight Folder is a product category that doesn't get nearly as much attention as EFB chart platforms or flight planning optimizers, but it's arguably the most direct cockpit-facing output of the entire flight planning process. It's where the OFP, NOTAMs, weather package, alternates, and fuel plan all land in front of the captain and first officer. If that document package is assembled from a system that doesn't have a live connection to the flight planning optimizer, the pilot is essentially flying with a snapshot taken at some earlier point in the planning cycle — not necessarily with the best available route or the most current fuel figures.

I think the architecturally honest version of a modern EFB folder is one that reflects the planning system's last optimization output, not a PDF generated from it hours earlier. That's what LORETTA appears to be attempting, at least directionally. <cite index="32-7">The product was introduced alongside a hands-on demonstration of FLIGHTKEYS 5D at the Miami conference, which suggests it's past concept stage, though a full commercial release timeline is still to be confirmed publicly.

The deeper operational question — how flight plan optimization actually reaches the pilot's hands in real time — is one the whole industry needs to answer better than it currently does. LORETTA is one attempt at a direct answer. It deserves watching as it moves toward launch.

## Sources

- [FLIGHTKEYS – Company Overview and Product Description](https://flightkeys.com/)
- [Leila Laidani / Flightkeys LinkedIn – LORETTA EFF introduction](https://www.linkedin.com/in/leila-laidani-89bb1616/)
- [Boston Warwick – Lufthansa Weighs Sale of Lido and NetLine Software](https://www.bostonwarwick.com/blog/lufthansa-systems-software-sale-lido-netline/)
- [nicepick.dev – Flight Planning Software landscape overview](https://nicepick.dev/tools/flight-planning-software)
