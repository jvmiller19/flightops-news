---
title: "The IonQ–Honeywell Quantum Navigation MOU Is Really About What Happens to the Cockpit's Data Layer When GPS Can No Longer Be Trusted"
date: 2026-12-14
tags: ["navigation technology", "cockpit tools", "gnss resilience", "aviation software"]
summary: "IonQ and Honeywell Aerospace's December 2026 MOU to develop quantum inertial navigation systems is less a hardware story than a signal about the navigation data infrastructure the cockpit depends on — and how fragile that foundation has become."
draft: false
---

GPS spoofing and jamming have been creeping up the flight operations community's priority list for years, but they've mostly been treated as a situational nuisance — something that generates NOTAMs, complicates approach procedures in certain regions, and occasionally prompts a reroute. What the IonQ–Honeywell Aerospace MOU signed this week does, quietly, is reframe that nuisance as a structural infrastructure problem worth serious engineering investment.

IonQ and Honeywell Aerospace have signed a memorandum of understanding to expand their joint development of quantum inertial navigation systems for commercial and defense aircraft operating in GPS-denied, jammed, or spoofed environments. The MOU builds upon a multi-year technical relationship that includes the Quantum Inertial Experiment (QuIX) program, conducted in partnership with the Department of Defense's Defense Innovation Unit. Upcoming flight campaigns on Honeywell's Embraer 170 and military aircraft are planned for 2027.

## The GPS Problem Isn't New — The Framing Is

Commercial crews flying through parts of Eastern Europe, the Middle East, and increasingly contested regions near the South China Sea have been dealing with GNSS-unreliable environments for several years. The typical response has been procedural: increased monitoring, verbal position reports, awareness bulletins from EFB vendors. What's been missing is a conversation about what actually replaces GPS-derived position data at the navigation infrastructure level — not just as a backup mode, but as a co-equal capability.

By utilizing quantum inertial sensors — including quantum accelerometers and gyroscopes — the partnership seeks to provide a self-contained navigation solution that does not require external references to maintain accuracy over long-duration flights. A key focus of the expanded MOU is the reduction of drift, the phenomenon where inertial sensors lose accuracy over time. Quantum sensors are expected to reduce drift rates by several orders of magnitude, enabling aircraft to maintain their flight path for days or weeks without GPS updates.

That last claim deserves a moment of attention. Conventional inertial reference systems accumulate error over time — that's the fundamental reason they've always been treated as a cross-check rather than a primary source for extended operations. If quantum sensing genuinely compresses drift to the margins the partners are describing, it changes what an "independent" navigation source actually means. The cockpit's reliance on the GPS constellation — a dependency that has grown considerably as FMS and EFB platforms have leaned harder into satellite-derived position, timing, and approach capability — would have a credible backstop that doesn't require any external signal at all.

## What This Means for the Navigation Data Stack

Matt Picchetti, Vice President and General Manager of Navigation and Sensors at Honeywell Aerospace, stated that the investment in quantum navigation is intended to fill critical gaps created by the increasing prevalence of electronic warfare threats. That framing is honest about the driver: this is fundamentally a response to an adversarial environment that commercial aviation didn't used to have to care about and now increasingly does.

The implications for the software and data layer are worth thinking through carefully. The EFB platforms and flight planning systems that crews rely on for position correlation, terrain awareness, and approach data are all built on assumptions about position accuracy that trace back to GPS. For the commercial sector, the technology provides a redundant navigation layer for autonomous aircraft and long-haul logistics. But the same logic applies to any operation in a region where GNSS integrity can't be guaranteed — and the number of those regions is not shrinking.

From time spent working on navigation products, I've watched the industry treat inertial reference as the system you fall back to when GPS is unavailable, not the system you architect around. That hierarchy made sense when jamming was rare and spoofing was largely theoretical. It's a harder assumption to hold now.

## The Commercialization Path Is What Actually Matters

The companies indicated that the ultimate goal of the MOU is the commercialization of quantum Inertial Measurement Units (IMUs) that can be deployed across a wide range of defense and commercial aviation platforms. An MOU with flight tests planned for 2027 is not an imminent product launch — this is early-stage commercial development by any realistic measure, and a military-aircraft test and another test aboard Honeywell's E170 are under consideration for 2027; neither is described as confirmed, and the MOU includes no stated funding.

So the right read here isn't "quantum navigation is coming to your airline's FMS next year." It's that the two companies with the most credible track record in inertial navigation systems have now formally committed to solving the drift problem at the physics level. That's a signal, not a product. But in navigation technology, signals from Honeywell tend to show up in certified systems on a long enough timeline. The more immediate question for flight ops software vendors and EFB platform developers is whether they're thinking now about how their position-data assumptions would need to change if the underlying inertial reference source became dramatically more accurate — and dramatically less dependent on any external signal at all.

I don't think the EFB community is spending much time on that question yet. They probably should be.

## Sources

- [Quantum Computing Report — IonQ and Honeywell Aerospace Expand Quantum Inertial Navigation Partnership](https://quantumcomputingreport.com/ionq-and-honeywell-aerospace-expand-quantum-inertial-navigation-partnership-for-gps-denied-aviation-and-defense-missions/)
- [AirPro News — IonQ and Honeywell Aerospace Sign MOU on Quantum Navigation Sensors](https://airpronews.com/2026/12/11/ionq-and-honeywell-aerospace-sign-mou-on-quantum-navigation-sensors/)
- [Govly — IonQ and Honeywell Advance Quantum Navigation](https://app.govly.com/public/signals/273039)
- [Finexus — IonQ and Honeywell Aerospace Expand Partnership to Develop Quantum Navigation for GPS-Denied Environments](https://api.finexus.net/api/news/events/9bb2c873-e966-43db-9e52-a5b0c7a8a8fd/html)
- [Finexus — IonQ and Honeywell Aerospace Expand Partnership to Advance Quantum Navigation Systems](https://api.finexus.net/api/news/events/5589450a-e588-408b-85ee-7ec3e4310d84/html)
