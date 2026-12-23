---
title: "The SMART Whistleblower Disclosure Is About Something Deeper Than ATC Confusion — It's About What Happens When AI Route Data Isn't Trustworthy"
date: 2026-12-23
tags: ["air traffic management", "aviation ai", "flight planning", "faa"]
summary: "A formal whistleblower disclosure filed December 18 alleges the FAA's SMART AI routing tool was rushed into nationwide deployment without adequate procedures — and the four specific incidents cited expose a data quality and trust problem that matters well beyond the ATC facility."
draft: false
---

**Update note:** I've covered the FAA's SMART system three times previously — the September Washington-area launch, the November nationwide expansion, and the congressional inquiry over validation. This week's whistleblower disclosure is a materially different development: a named, formal complaint to Congress citing specific incidents, and a concurrent New York Times report about FAA leadership pushing AI for high-altitude ATC supervision. That combination changes the story enough to warrant a fourth look.

## What the Disclosure Actually Says

Michael Rejent, an air traffic management specialist and former controller with 20 years of air traffic control experience, made his allegations in a December 18, 2026 whistleblower disclosure to Congress through the Government Accountability Project. The substance goes beyond general unease. The disclosure cites four specific incidents in which SMART's recommendations discounted weather or traffic conditions, purported to come from human personnel, or conflicted with FAA standard operating procedures. One of the more concrete examples: on November 29, Rejent says SMART recommended new routes for two flights out of Fort Lauderdale-Hollywood International Airport that did not comply with a weather advisory issued earlier that day.

The structural concern Rejent raises is worth examining carefully. He is concerned about how the system's recommendations are conveyed from the SMART facility at DOT headquarters in Washington to air traffic controllers working at the FAA's command center in Virginia, and finally to controllers at facilities around the country that manage high-altitude traffic. In some cases, Rejent's lawyers write, these additional layers of coordination and review are leading to "confusion about how and whether air traffic controllers should follow existing procedures." Rejent believes FAA managers are pressuring air traffic controllers to take SMART's suggestions in order to validate and test the AI model.

The FAA's response has been categorical on one point. The New York Times reported that FAA Administrator Bryan Bedford has been pushing for a system where AI could assume some air traffic control duties, including the supervision of aircraft at high altitudes. The agency has called any plans to replace controllers with AI "categorically false," and refuted the report that it plans to expand AI use in ATC beyond scheduling recommendations. ASI also said humans make the final decision, and that safety-critical work such as tactical air traffic control and separating aircraft is not done by SMART and stays with controllers.

## The Flight Planning Data Problem Hiding Underneath

Most press coverage has framed this as a labor story — overworked controllers, rushed implementation, agency culture. That framing isn't wrong, but it misses the part of this story that matters most to flight operations technology.

What Rejent's disclosure actually documents is a data quality and contextual trust failure. When SMART recommended routes that violated an active weather advisory, that isn't primarily a training problem — it's a signal that the AI model either didn't have the weather advisory data, didn't weight it appropriately, or generated an output that wasn't validated against current operational constraints before it was surfaced to controllers. Those are the same failure modes that affect any AI tool operating at the edge of a live data environment, whether it's a routing recommendation inside an ATC facility or an AI-generated flight plan optimization offered to a crew through an EFB.

I've written before about why AI adoption barriers in this industry are led by liability and accountability concerns — my own polling data puts that at 41% — and not primarily by technical capability gaps. The SMART situation is a live illustration of why that anxiety is well-founded. The concern isn't that AI can't generate useful route suggestions. It's that an AI-generated recommendation, once surfaced in an operational environment, creates accountability questions that don't go away just because the final decision nominally stays with a human. Rejent's lawyers wrote that while he does not dispute SMART could be "potentially beneficial," he alleges it has been "hastily implemented in a manner that is causing greater confusion and additional work for air traffic controllers in the field, which increases risk to the flying public."

That distinction — potentially beneficial, wrongly implemented — is exactly the kind of nuance that gets lost when aviation AI debates collapse into binary arguments about whether AI belongs in the loop at all.

## What This Means for the Flight Ops Stack

It's worth being precise about what SMART is and isn't. The FAA has been validating SMART as an AI-enabled flight planning tool with airlines after expanding its use beyond the Washington area. Its outputs are routing recommendations, not separation instructions — the safety-critical tactical layer remains with controllers. But the boundary between strategic routing and tactical execution isn't as clean in practice as it looks on a system architecture diagram, and the incidents Rejent cites suggest the handoff protocol between SMART's recommendations and the controllers expected to act on them wasn't ready for nationwide scale.

From time spent running product and delivery teams on the vendor side of flight ops software, I'd put this more plainly: the data pipeline is rarely the hard part. Getting an AI to generate a plausible route suggestion is a solved problem. The unsolved part is what happens when that suggestion lands in front of someone operating under workload pressure, where the procedural guidance for how to evaluate it, override it, or escalate uncertainty is incomplete. That's not an AI problem — it's a workflow design problem, and it's the same problem that every cockpit-side AI tool eventually has to confront when it moves from demonstration to deployment.

Rejent himself said in an interview: "I don't think that the idea of SMART is bad" — but "the software is not there." That's a usefully specific complaint. It points toward implementation maturity rather than foundational capability, which suggests the system isn't disqualified so much as it arrived at national scale before the operational scaffolding was ready to support it. For every vendor currently building AI decision-support tools for the flightdeck, that sequencing lesson is worth internalizing before the first real airline deployment, not after.

## Sources

- [migflug.com — FAA SMART Whistleblower Claims AI Tool Confuses Controllers](https://migflug.com/afterburner/faa-smart-ai-whistleblower-claims-rejent-controllers-2026/)
- [DEV Community — FAA Whistleblower Alleges SMART AI Poses Safety Risks](https://dev.to/jimclydegm/faa-whistleblower-alleges-smart-ai-poses-safety-risks-1h30)
- [Federal News Network — FAA whistleblower warns of aviation safety risk related to AI tool](https://federalnewsnetwork.com/artificial-intelligence/2026/12/faa-whistleblower-warns-of-aviation-safety-risk-related-to-ai-tool/)
- [TechCrunch — FAA whistleblower says AI rollout is leaving air traffic controllers confused and frustrated](https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/)
- [OPB/NPR — Whistleblower warns FAA's 'hasty' rollout of AI tool puts flying public at risk](https://www.opb.org/article/2026/12/18/whistleblower-warns-faas-hasty-rollout-of-ai-tool-puts-flying-public-at-risk/)
- [Flying Magazine — FAA Denies Report That ATC Duties Could Be Assumed by AI](https://flyingmag.com/faa-denies-report-atc-duties-replaced-by-ai)
- [Yahoo News / Flying Magazine — FAA's SMART AI Leaves ATCs 'Confused and Frustrated,' Whistleblower Says](https://www.yahoo.com/news/us/articles/faas-smart-ai-leaves-atcs-200000820.html)
- [Pivot News — FAA's SMART AI routing tool is confusing controllers](https://pivotnews.ai/public-sector/faa-s-smart-ai-routing-tool-is-confusing-controllers)
- [Govly — FAA Validates SMART Flight-Planning Tool](https://app.govly.com/public/signals/267867)
