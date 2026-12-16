---
title: "EASA's AI Concept Paper Issue 03 Is Now the Regulatory Ceiling That Every Cockpit AI Vendor Has to Build Under"
date: 2026-12-16
tags: ["easa", "aviation ai", "cockpit tools", "european aviation"]
summary: "EASA's Proposed Issue 03 of its AI Concept Paper — the final Roadmap 2.0 deliverable — adds Level 3 advanced automation and reinforcement learning to the certification framework, drawing the technical boundaries within which flight operations AI tools must earn regulatory legitimacy."
draft: false
---

EASA released Proposed Issue 03 of its AI Concept Paper in late November, opening a ten-week public consultation that closes in early February 2027. This is the final Concept Paper deliverable under the EASA AI Roadmap 2.0 — and what distinguishes Issue 03 from its predecessors is scope: where Issue 02 addressed Level 1 (human augmentation/assistance) and Level 2 (human-AI cooperation), Issue 03 completes the picture by adding Level 3, the advanced automation tier. It also broadens the framework's technical guidance to cover additional AI techniques, including reinforcement learning and symbolic AI.

Following the consultation, EASA's second Notice of Proposed Amendment under RMT.0742 is planned to integrate this general framework into domain-specific regulations covering flight operations, ATM, and maintenance. For EFB vendors and flight planning software companies currently building AI features, that timeline isn't abstract. The technical definitions EASA locks down in Issue 03 will constrain which AI architectures can be certified for use in European-registered operations — and the choices vendors make in product architecture today will either fit within that framework or require expensive redesign to comply.

## What Level 3 Actually Changes

The Level 1/Level 2 distinction was relatively well understood: Level 1 AI assists a pilot who remains fully in command of every decision; Level 2 AI begins genuine collaboration where the system's outputs shape operational choices in real time. Neither classification forced vendors to rethink fundamental product architecture — they were describing things the industry was broadly already building.

Level 3 is different. Advanced automation means a system that can initiate action with reduced or conditional human oversight, and certifying that class of AI in a safety-critical environment requires a substantially more rigorous assurance case. The roadmap's central notion of trustworthiness of AI becomes the structural load-bearing concept here — EASA isn't just asking what the AI does, but whether the conditions under which it operates without active human supervision can be bounded, monitored, and explained after the fact.

For the cockpit specifically, this matters because Level 3 is exactly where the most commercially attractive AI applications want to live. Automated trajectory re-optimization during cruise, in-flight weather rerouting that pushes a revised clearance suggestion without pilot initiation, or FMS-integrated performance recalculations that adjust target speeds mid-flight — all of these edge toward Level 3 architecture. The addition of reinforcement learning and symbolic AI to the guidance scope signals that EASA is anticipating these architectures being submitted for certification, and wants the concept paper's framework broad enough to handle them before vendors arrive with concrete applications.

## What This Means for the Vendor Community

From time spent on the product and delivery side of aviation software, the certification pathway question is almost always underestimated at the product design stage. Teams build to a feature spec and treat regulatory compliance as a downstream task — which works reasonably well for data display tools but starts to break down when the AI component is doing something the pilot hasn't explicitly requested.

EASA's AI Trustworthiness Framework is widely described as the first regulatory proposal of its kind in global aviation, and Europe is positioning itself to set the de facto global standard for certifying and overseeing AI in aviation. That means software vendors building cockpit AI tools for any airline with EASA-regulated operations — which covers most of Europe's major carriers and a significant share of the global fleet — will need to design to these requirements, not retrofit to them. EASA expects its AI policy to be finalized by 2028, which gives vendors roughly two years to align certification strategies before the rulemaking becomes binding on specific domains.

The consultation window that closes in February is actually useful for vendors who want to influence how terms like "adequate human oversight" or "operational monitoring" get defined at Level 3. These aren't settled definitions, and the concept paper's comment process is one of the few legitimate channels to shape them before they become regulatory text.

I'd expect the larger EFB platform vendors to engage seriously here, particularly those building agentic or model-based features. Smaller startups that don't participate now may find that the final rulemaking language was written around a problem definition they didn't contribute to — and that's a certification risk that surfaces well before any product launch.

## Sources

- [EASA Newsroom — "EASA releases latest issue of its Concept Paper on Artificial Intelligence for comment"](https://www.easa.europa.eu/en/newsroom-and-events/news/easa-releases-latest-issue-its-concept-paper-artificial-intelligence)
- [EASA AI Roadmap News Feed](https://www.easa.europa.eu/en/news-categories/research)
- [PilotCentral — EASA AI Concept Paper Issue 03 coverage](https://www.pilotcentral.co.uk/easa-releases-latest-issue-its-concept-paper-artificial-intelligence-comment/)
- [JDA Solutions — "Does EASA's AI initiative require immediate FAA response?"](https://jdasolutions.aero/blog/does-easas-ai-initiative-require-immediate-faa-response/)
- [IzSay — "AI in aviation: what the regulators say"](https://izsay.uz/en/news/ai-in-aviation-what-regulators-say/)
- [EASA AI Roadmap 2.0 (PDF)](https://www.easa.europa.eu/en/downloads/137919/en)
