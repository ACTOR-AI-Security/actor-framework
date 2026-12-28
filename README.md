# ACTOR AI Security Framework

**AI Controls for Trust, Oversight, and Resilience**

Website: [actor-ai-security.github.io/actor-framework](https://actor-ai-security.github.io/actor-framework/)

ACTOR is an open, tool-neutral security control framework for the full AI estate: agents, models, the data they learn from and read, AI platforms, and how people use AI.

Its premise is simple. AI is a new class of actor. An agent acts like a user but is not a person. A model runs like software but is not deterministic. Both can be manipulated by what they read, agents can act beyond their instructions, and both change over time. Existing frameworks secure people and conventional systems, and they remain essential. ACTOR adds the controls AI needs alongside them, and governs the people who use, build, and oversee it.

> **Status: v0.1.2 public draft for comment.** The comment period is open until **January 15, 2027**. Feedback received by then will shape v0.2. See [How to comment](#how-to-comment).

### [Read the full framework](FRAMEWORK.md)

[Control spreadsheet (CSV)](controls/actor-controls.csv) | [Control data (JSON)](controls/actor-controls.json) | [How to comment](#how-to-comment)

## What makes ACTOR different

- **Agents are security principals.** Every agent is identifiable as itself, with delegated authority and a human owner. Agents never sign in with a person's credentials.
- **Humans hold authority, agents hold capability.** High-impact actions need a human approval the agent cannot satisfy, up to hardware-bound approval for critical actions.
- **Assume manipulation and misbehavior.** Controls limit what a manipulated or misbehaving AI can do, not only whether it happens.
- **A loop, not a checklist.** A new tool, a model update, drift, or an incident sends a system back through the cycle.
- **An overlay, not a new program.** Most controls extend practices you already run, such as vendor risk, incident response, and identity management.
- **Works for vendor AI too.** Controls say how to meet them when a vendor runs the AI, through admin settings or vendor assurance, not only when you build it yourself.
- **Tiered and testable.** Foundational, Managed, and Advanced tiers let any organization start where it is, and every control is written so an auditor can test it.

## At a glance

135 controls across seven functions: 53 New (AI-specific) and 82 Extends (additions to practices you already run). By tier: 50 Foundational, 71 Managed, 14 Advanced.

| Function | Code | New | Extends | Total |
| --- | --- | --- | --- | --- |
| Govern | GVN | 2 | 20 | 22 |
| Inventory | INV | 2 | 7 | 9 |
| Delegate | DEL | 15 | 7 | 22 |
| Harden | HRD | 10 | 22 | 32 |
| Defend | DEF | 16 | 3 | 19 |
| Monitor | MTR | 6 | 13 | 19 |
| Respond | RSP | 2 | 10 | 12 |

## Two kinds of controls: New and Extends

Every ACTOR control is tagged as one of two kinds.

**Extends (82 controls).** These add AI scope to a security practice most organizations already run. Each one names the existing practice: identity and access management, data protection, incident response, logging and monitoring, third-party risk, secure development, and so on. You meet an Extends control by updating the policy, procedure, or technical control you already have, not by creating a parallel AI version of it. The evidence for the existing control, updated to show AI in scope, is the evidence for the ACTOR control.

For example, DEL-LC-02 extends offboarding. You do not write an AI offboarding procedure. You add agents, their tokens, their connectors, and their scheduled tasks to the leaver checklist you already use. MTR-LG-01 extends logging: agent actions and tool calls go into the log pipeline and SIEM you already run, with the acting identity recorded.

Extends controls are still specific. "Include AI in your IAM program" would not get an organization to agents holding no permission to change their own roles (DEL-LA-02) or to agents being unable to touch the logs that watch them (MTR-LG-05). Each Extends control states exactly what AI adds to the existing practice, so the person who owns that practice knows what to change.

**New (53 controls).** These are AI-specific work with no usual equivalent in an existing program: agent identity and delegation, action risk levels and human approval, untrusted content handling, behavior baselines for agents, halt mechanisms, and similar. These are the controls that make ACTOR a framework rather than a checklist of additions.

| Existing practice | Extends controls |
| --- | --- |
| Identity and access management | 9 |
| Data protection | 9 |
| Incident response | 8 |
| Logging and monitoring | 7 |
| Asset inventory | 5 |
| Third-party risk management | 5 |
| Software supply chain security | 5 |
| Secure development lifecycle | 5 |
| Risk management and exceptions | 4 |
| Secure configuration management | 4 |
| Twelve other practices | 21 |

For a Consumed organization, the split is 27 New controls and 67 extensions. Most of the work is updating what you have.

[FRAMEWORK.md](FRAMEWORK.md) is organized this way: [Part One](FRAMEWORK.md#part-one-ai-specific-controls) holds the 53 New controls by function, and [Part Two](FRAMEWORK.md#part-two-extensions-of-existing-practice) holds the 82 Extends controls grouped by practice, one table each, ready to hand to the person who owns that practice. The `relation` and `extends` fields in the control spreadsheet carry the same tags.

## Where to start

1. **Pick your deployment profile.** Consumed (you use vendor AI as delivered), Configured (you also build agents or assistants on vendor platforms), or Built (you also develop or host your own AI). Controls outside your profile do not apply.
2. **Start with the 18 ACTOR Essentials.** They address the most common real AI failures for organizations that mainly use vendor AI.
3. **Work through your tier.** Start with the New controls in Part One. Then hand each Part Two table to the owner of that practice to add AI scope to what they already run.

See [Adopting ACTOR](FRAMEWORK.md#adopting-actor-alongside-your-existing-program) for the Essentials list, profile counts, and the practices each control extends. The [control spreadsheet](controls/actor-controls.csv) can be filtered by profile, tier, and Essentials.

## How to comment

This is a draft, and practitioner feedback is the point of publishing it. Every comment is read.

- **Specific feedback on a control:** open an issue with the [Control change](../../issues/new/choose) template.
- **A risk ACTOR misses:** open an issue with the [Gap report](../../issues/new/choose) template.
- **Anything else:** open a General feedback issue, or start a conversation in [Discussions](../../discussions).
- **No GitHub account?** Contact Robert Fernandes on LinkedIn.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before commenting. It explains what makes feedback most useful and the terms that apply.

## Repository contents

| Path | What it is |
| --- | --- |
| [FRAMEWORK.md](FRAMEWORK.md) | The full framework: thesis, principles, definitions, all controls, tiers, adoption guidance, and mappings |
| [controls/actor-controls.csv](controls/actor-controls.csv) | Every control as a spreadsheet, ready for GRC tools |
| [controls/actor-controls.json](controls/actor-controls.json) | Every control as structured JSON |
| [controls/actor-crosswalk.csv](controls/actor-crosswalk.csv) | Control-level mapping to NIST CSF 2.0, SP 800-53, AI RMF, OWASP, and ISO/IEC 42001 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to comment and contribute |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Expected behavior in this project |
| [ROADMAP.md](ROADMAP.md) | What is planned for v0.2 and beyond |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| [TRADEMARK.md](TRADEMARK.md) | Use of the ACTOR name |
| [LICENSE](LICENSE) | CC BY 4.0 license |

## Companion book

*The AI Security and Governance Field Guide: Protecting Your Organization in the Age of AI* (Robert Fernandes, 2026) is based on ACTOR. It gives leaders checklists, templates, and a 90-day plan. Available in paperback and Kindle: [Buy on Amazon](https://www.amazon.com/dp/B0HRRT5Q2H). A Spanish edition, *Guía de seguridad y gobernanza de la IA*, is in preparation. Its Latin America reference table is maintained in [latam-authorities.md](latam-authorities.md).

## Citing ACTOR

Cite controls with the framework name before the ID, for example **ACTOR DEL-ID-01**. See [CITATION.cff](CITATION.cff) for a formal citation.

## License

The ACTOR framework text and control data are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may use, share, and adapt them, including commercially, as long as you give credit.

Suggested attribution: "ACTOR Framework by Robert Fernandes, licensed under CC BY 4.0."

The ACTOR name identifies the official framework. See [TRADEMARK.md](TRADEMARK.md).

## About the name

ACTOR (AI Controls for Trust, Oversight, and Resilience) was developed independently and first published in this repository in October 2026. It is not affiliated with other projects that use the ACTOR name.

Created by Robert Fernandes.
