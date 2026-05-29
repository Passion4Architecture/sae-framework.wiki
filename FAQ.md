# FAQ

> **Status: Complete** · The fastest answers to the questions everyone asks first. Each links to the deep dive — and stays honest about what SAE is and isn't.

This page is the quick-reference. For the full treatment of the hard objections, see [Objections](Objections); for the limits, see [When Not to Use SAE](When-Not-to-Use-SAE).

---

## Is this just "vibe coding"?

No — it's the disciplined opposite. Vibe coding prompts, accepts, and ships on feel. SAE makes the **spec the source of truth**, measures preparation difficulty as [Context Entropy](Module-5-Project-Navigation-and-Metrics), and never lets the writer judge its own work — a fresh-context [Guardian](Module-3-The-Digital-Org-Chart) tries to *refute* the output. SAE competes on **discipline and measurement, not speed**. See [Objections](Objections).

## Do I have to work solo? Can a team use it?

A team can — and most should start there. Adopt the *practices* — [Spec-Driven Development](SDD-Spec-Template), vertical slices, AI hygiene, [adversarial verification](Module-3-The-Digital-Org-Chart) — without literally collapsing to one person. The N=1 [Architect-Engineer collapse](Module-1-The-Sovereign-Paradigm-Shifts) is the radical end of the spectrum, not the price of entry. The honest headline is **collapse the handoff, not the headcount**.

## Does "collapse the layers" mean skip QA and security?

No. It means absorb their *function* into the operator + Guardian loop and remove the **handoff latency** — not the concern. The [12 layers](The-12-Layers-of-Friction) are queues to strip while keeping every ounce of diligence. QA and security stay non-negotiable; see [Risks, Security, and Governance](Risks-Security-and-Governance).

## Is "bypass integration testing" literal?

No — it's shorthand, and a sloppy one. Single-shot vertical slicing removes the *cross-team integration seam* that integration testing used to police. You still test the **slice's behaviour** — edge cases, concurrency, auth, external failures. The Reality Check in [Module 2](Module-2-Core-Pillars-of-SAE-Architecture) says this plainly.

> **Reality check.** "Bypass testing" is the single most misread line in the framework. Read it as "the *handoff* that testing policed is gone," never "verification is optional."

## What about regulated industries?

Be careful. In health, finance, aviation, and government, layers like architect review and change sign-off are **legally mandated** — not optional friction. Keep the mandated gates; apply SAE *inside* them to remove latency, never the controls. See [When Not to Use SAE](When-Not-to-Use-SAE).

## Doesn't N=1 create bus-factor risk?

Yes — it's the framework's main structural cost, and SAE concedes it openly. The mitigation is **Spec-Driven Development**: if the `specs/` folder is authoritative and current, the project is legible to anyone who reads it. **The spec is the succession plan.** More in [Objections](Objections).

## Is vendor lock-in a problem with Zero-Ops?

It's a real trade-off. Favour tools with **standard exit formats** — plain Postgres, portable components — so Zero-Ops doesn't become zero-leverage. The vetting criteria live in the [Approved Zero-Ops Tooling List](Approved-Zero-Ops-Tooling-List) and [Module 4](Module-4-The-Lean-SAE-Tech-Stack).

## What's the #1 failure mode?

A **stale spec**. The moment code and spec disagree and the code wins silently, you've lost your source of truth and the whole thing degrades into ad-hoc AI coding. That's why SAE instruments **measured spec drift** — the discipline is catching divergence, not just writing a spec once. See [Best Practices](Best-Practices).

## What tools do I need?

Less than you think. A capable coding agent, a clean repo organized for [AI hygiene](Module-2-Core-Pillars-of-SAE-Architecture), and a [Zero-Ops stack](Module-4-The-Lean-SAE-Tech-Stack) (managed Postgres, managed hosting). The [Getting Started](Getting-Started) and [Agent Setup and Configuration](Agent-Setup-and-Configuration) pages walk the minimal setup.

## How is this different from SAFe / Agile?

SAFe and Agile coordinate **many humans** — they optimize the O(N²) communication problem with ceremonies, roles, and cadences. SAE collapses the coordination problem to O(1) by removing the handoff, then reinvests the freed energy into clarity and verification. They solve opposite halves of the cost equation. The lineage and what SAE inherits vs. rejects is in [Evolution and Positioning](Evolution-and-Positioning).

---

> **Bottom line.** SAE is **honest by construction** — every bold claim ships paired with a Reality Check. The boldest lines are targets, not literal instructions. Use the parts that fit; keep the gates that exist for good reason.

**See also:** [Objections](Objections) · [When Not to Use SAE](When-Not-to-Use-SAE) · [Evolution and Positioning](Evolution-and-Positioning) · [Risks, Security, and Governance](Risks-Security-and-Governance) · [First Principles](First-Principles) · [The SAE Manifesto](The-SAE-Manifesto) · [Framework at a Glance](Framework-at-a-Glance)
