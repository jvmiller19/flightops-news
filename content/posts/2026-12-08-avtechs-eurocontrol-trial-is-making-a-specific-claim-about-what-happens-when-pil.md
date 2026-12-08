---
title: "AVTECH's EUROCONTROL Trial Is Making a Specific Claim About What Happens When Pilot-Tailored Flight Data Crosses Into ATC's Workspace"
date: 2026-12-08
tags: ["flight planning", "atm", "european aviation", "flight optimization"]
summary: "Swedish flight optimization startup AVTECH is running a live EUROCONTROL trial that shares airline-tailored trajectory and turbulence insights directly with air traffic controllers — and the architecture behind that data handoff deserves a closer look than the headline suggests."
draft: false
---

There's a specific operational frustration that anyone who has spent time thinking about flight profile optimization knows well: the airline's flight planning system might generate a genuinely efficient trajectory — optimal winds, smart level selection, turbulence avoidance built in — and then ATC modifies it anyway, because the controller working that sector has no visibility into what the aircraft is trying to do or why. The result is level-offs that cost fuel, vectoring that undoes routing decisions made hours earlier, and step climbs that arrive late or not at all. Swedish aviation software company AVTECH is running a live trial inside the EUROCONTROL network that takes a direct run at this problem, and the mechanism it's using is worth understanding in some detail.

## What ClearPath Actually Does — and What It Shares

AVTECH's ClearPath service generates flight-specific optimization and turbulence insights derived from aircraft data, performance models, and advanced weather — and with explicit airline permission, selected real-time decision data from that system is shared with ATC for participating flights. That last clause matters enormously. This isn't a unidirectional data push; it's a permissioned architecture where the airline decides what leaves its operational envelope and what doesn't. The practical output, according to AVTECH, is that controllers working participating flights gain access to the same trajectory logic the airline used to build the plan — which lets them understand why a specific flight level or lateral deviation matters to that specific aircraft at that specific moment in the cruise.

The goal is to reduce fuel burn and CO₂, improve punctuality, and enhance safety through proactive turbulence avoidance — while supporting smoother network flow with fewer vectoring events, step climbs, and unnecessary level-offs. Those are the precise failure modes that fall through the gap between a well-optimized flight plan and what actually happens in the cruise phase, and they're the ones that are hardest to address with better preflight planning alone, because they're driven by real-time ATC decision-making rather than by what the airline filed.

Live operational tests indicate more time at optimal flight levels and reduced radio communication. AVTECH's CEO David Rytter noted that since launching in early 2025 with two development airline customers, the company has seen how controller access to airline-tailored insights improves real-time decisions — with plans in 2026 to scale participation, publish case-study results, and progress toward operational controller-workstation integration.

## The Flight Planning Architecture Underneath It

It's worth pausing on what this trial reveals about how flight optimization actually works in practice, because the product architecture here is more layered than a typical fuel-efficiency story. AVTECH's products — including Aventus Full-Flight Winds, ClearPath, SIGMA, and ProFLIGHT — are embedded into airline workflows through ACARS, FMC, cockpit printers, and EFBs, allowing deployment without hardware modifications. That deployment footprint means the data feeding the EUROCONTROL trial isn't coming from a standalone analytics layer bolted onto the side of the operation — it's coming from services that already sit inside the flight planning chain and the cockpit workflow.

AVTECH sells data subscriptions to airlines built primarily on UK Met Office numerical weather prediction models, with its FLEET product integrated into flight planning workflows. The Met Office data carries an exclusive commercial licensing arrangement for certain NWP outputs, which means competitors can't simply replicate the product using publicly available data — and fuel savings from better weather routing are measurable enough that AVTECH can point to hard ROI in renewal conversations.

The EUROCONTROL collaboration extends that stack one step further, arguing that the value of airline-tailored weather and trajectory data doesn't end when the flight plan is filed — it compounds in real time if controllers can see it. In a parallel development, a major aircraft manufacturer selected AVTECH's Aventus Full-Flight Winds service for flight-test campaigns on next-generation aircraft systems, under an 18-month agreement that began in August 2026 — extending Aventus beyond daily airline operations into an environment where data quality and repeatability are especially critical.

## Why This Matters More Than Another Optimization Announcement

From time spent on the product and delivery side of flight planning tools, I've developed a consistent skepticism of optimization claims that don't address what happens between the flight plan and the cruise phase. The flight planning system does its job, the optimal route gets filed — and then ATC working that sector makes decisions based on traffic flow logic that has no connection to the airline's cost or turbulence model. The savings that looked achievable in the simulator evaporate in the actual airspace.

What AVTECH is testing here is whether giving controllers real-time access to that airline logic closes some of that gap. The architecture is sensible: permissioned sharing, working within the existing ATC workflow rather than trying to replace it, and building on data services already embedded in the airline's planning chain. The 2026 plan is to scale participation, publish case-study results, and progress toward operational controller-workstation integration — described by AVTECH as building practical foundations for Digital ATM.

That framing — "practical foundations for Digital ATM" — is the right level of ambition for something at this stage. The EUROCONTROL trial is a live operational test, not a deployed solution, and the gap between a promising trial and contracted controller-workstation integration across a network of sectors is substantial. But the question it's trying to answer is exactly the right one: not whether you can optimize a flight plan, but whether the optimization can survive the handoff into the airspace it has to actually fly through.

AVTECH's team has been meeting airlines facing the same fuel-margin challenge from Lisbon and Bangkok to New York and Shanghai, and was at the 19th Annual Flight Operations IT Conference at London Heathrow on December 2–3, continuing that conversation with European airline flight operations teams. The pipeline is active. The harder question, as with every ATM collaboration initiative, is how quickly the ANSP side can absorb a new data layer into controller workflows that are already dense and time-pressured — and whether the gains measured in the trial hold when the number of participating flights scales from two development customers to something approaching fleet-wide deployment.

## Sources

- [AVTECH — "Different parts of the world, the same challenge: the cost of fuel and how to mitigate" (December 2, 2026)](https://www.atc-network.com/atc-news/avtech/different-parts-of-the-world-the-same-challenge-the-cost-of-fuel-and-how-to-mitigate)
- [AVTECH — Real-time collaboration with ATC announcement (Inderes/AVTECH)](https://www.inderes.dk/en/releases/avtech-enables-realtime-collaboration-between-airlines-and-air-traffic-control-to-improve-flight-efficiency-and-airspace-performance)
- [AVTECH ProFLIGHT product page](https://proflight.avtech.aero/)
- [Stock Sentinel — AVTECH Sweden AB analysis](https://flash.stocksentinel.ai/stock/AVT-B.ST)
- [Substack — Avtech AB: A mission critical SaaS compounder](https://g1uravv.substack.com/p/avtech-ab-a-mission-critical-saas)
