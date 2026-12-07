---
title: "The 'Beyond the Tablet' Argument Is Really About What Kind of AI the EFB Can Actually Absorb"
date: 2026-12-07
tags: ["efb", "cockpit ai", "aviation software", "easa"]
summary: "A new EFB Admin Services white paper argues that generalized AI has no place in the cockpit — and the architectural logic behind that claim deserves a closer read than the headline suggests."
draft: false
---

A white paper published this week by Klaus Olsen, CEO of EFB Admin Services, opens with a line that should give EFB platform vendors pause: in 2026, many airline pilots are still using an EFB that looks remarkably similar to the one they carried eight years ago. That's not a complaint about innovation pace so much as it's a setup for a more pointed argument — that the EFB's next architectural shift won't come from adding more features, and it won't come from bolting on a general-purpose large language model. It'll come from deploying something narrower and more purposefully constrained.

## What the Paper Is Actually Arguing

Rather than relying on large, generalized AI systems capable of answering virtually any question, the paper argues that future operational EFB environments may utilize highly specialized and tightly controlled AI models designed to perform specific tasks within clearly defined boundaries. That's a genuinely consequential architectural bet, and it's worth sitting with the logic before accepting or dismissing it.

The reasoning starts from the right place. The modern cockpit does not suffer from a lack of information. The problem is curation and timing — getting the right data in front of the crew at the right phase of flight, without adding cognitive drag. An AI-assisted EFB might highlight operationally relevant NOTAMs while suppressing those with little impact on the flight — which is a deliberately modest example, but it's the right kind of example. NOTAM filtering is bounded, verifiable, and low-stakes enough to tolerate the occasional miss without creating safety risk. That's exactly the profile of problem where narrow AI earns its keep in the cockpit.

For operators working under EASA frameworks, this evolution will likely raise new considerations under guidance material such as AMC 20-25 and associated operational approval processes. That regulatory dimension matters more than the paper perhaps lets on. AMC 20-25 sets the bar for what an EFB can carry as an operational application, and any AI layer that meaningfully influences pilot decision-making will need to navigate that approval path. Specialized, bounded models are almost certainly easier to certify — or at least to get operational approval for — than general-purpose systems with unpredictable output ranges.

## The Architecture Argument Has Real Teeth

I think the narrow-AI-first thesis is correct, and not just for regulatory reasons. The harder problem has always been contextual presentation — getting data delivered at the right moment in the right workflow without muddying the primary purpose of the tool. That challenge doesn't get easier if the underlying model is more capable; if anything, more capable models create more surface area for unexpected outputs at inopportune moments. A model scoped specifically to, say, weather briefing interpretation or approach plate cross-checks has a failure surface you can reason about. A general assistant surfaced at the wrong phase of flight doesn't.

This connects to something the broader industry still underestimates: the EFB market is shifting from feature-count competition toward data quality and workflow integration competition. Artificial intelligence may fundamentally change the role of the EFB — but only if it's deployed in ways that fit the actual cognitive rhythm of a crew managing a turnaround or briefing a complex arrival. A general-purpose model dropped into an EFB interface doesn't do that by default. A narrowly scoped AI trained on certified aeronautical data and triggered at contextually appropriate moments has a real shot at changing behavior.

The paper's framing also aligns with something worth keeping an eye on in EASA's current work: the regulator has been moving toward clearer distinctions between AI that informs and AI that recommends, with different operational approval burdens for each. Vendors who build toward the narrower, more auditable end of the AI spectrum aren't just being cautious — they're building toward the product that will actually clear the approval gate faster.

## The Underlying Shift

What the "Beyond the Tablet" paper is really pointing at is a rethinking of what the EFB's job is. The first generation of EFB innovation focused on replacing paper. The second generation, mostly where the market sits today, focused on consolidating information onto a single device. The third generation — if the architecture argument holds — will be about actively filtering and sequencing that information in response to flight phase and crew workload context. AI is the enabler of that shift, but only the right kind of AI, deployed with real operational discipline.

That's a harder product problem than it sounds. The vendors most likely to get it right are the ones who already understand that integration into the broader EFB ecosystem is what produces durable adoption — not standalone capability, however impressive. The vendors most likely to get it wrong are the ones treating AI as a feature to ship rather than a workflow design problem to solve from the cockpit outward.

## Sources

- [AircraftIT — "Beyond the Tablet" white paper by Klaus Olsen, EFB Admin Services](https://www.aircraftit.com/articles/white-paper-beyond-the-tablet/)
- [avi-go.com — Aircraft Interface Devices Evolve Into Cockpit Data Hubs](https://avi-go.com/news/articles/515b96005350a050d23a4b5c30abad75)
