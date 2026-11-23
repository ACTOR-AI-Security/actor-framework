# ACTOR Framework v0.1.2

**AI Controls for Trust, Oversight, and Resilience**

Author: Robert Fernandes.

Licensed under [CC BY 4.0](LICENSE). **Public draft for comment until January 15, 2027.** See [CONTRIBUTING.md](CONTRIBUTING.md) to comment.

ACTOR starts from one premise: AI is a new class of actor. Existing frameworks secure people and conventional systems, and they remain essential. AI fits neither model, so ACTOR adds the controls AI needs and governs the people who use, build, and oversee it.

## Contents

- [Purpose, audience, and thesis](#purpose-audience-and-thesis)
- [Design principles](#design-principles)
- [Definitions and conventions](#definitions-and-conventions)
- [Framework at a glance](#framework-at-a-glance)
- [Part One: AI-specific controls](#part-one-ai-specific-controls) (53 New controls, by function)
  - [Govern (GVN)](#govern-gvn), [Inventory (INV)](#inventory-inv), [Delegate (DEL)](#delegate-del), [Harden (HRD)](#harden-hrd), [Defend (DEF)](#defend-def), [Monitor (MTR)](#monitor-mtr), [Respond (RSP)](#respond-rsp)
- [Part Two: Extensions of existing practice](#part-two-extensions-of-existing-practice) (82 Extends controls, by practice)
- [Implementation tiers](#implementation-tiers)
- [Adopting ACTOR alongside your existing program](#adopting-actor-alongside-your-existing-program)
- [Recommended values](#recommended-values)
- [Standards mapping](#standards-mapping), including the [CSF 2.0 view](#actor-controls-by-nist-csf-20-category) and the [NIST agent identity tenets](#nist-design-tenets-for-agent-identity)

## Purpose, audience, and thesis

ACTOR gives organizations a practical, tool-neutral set of security controls for the full AI estate: agents, models, the data they learn from and read, AI platforms, and how people use AI. The name states the goal. Trust comes from knowing what your AI is and where it came from (Inventory, Harden). Oversight comes from accountability, delegated authority, and monitoring (Govern, Delegate, Monitor). Resilience comes from limiting damage and recovering when AI fails or is manipulated (Defend, Respond).

**Audience.** Any organization that uses, buys, or builds AI and wants to secure it, regardless of size or sector. Implementation tiers let a small organization start with the Foundational controls while larger or more advanced organizations adopt the full set. ACTOR is also written for the MSPs and vCISOs who implement it and the auditors who assess it.

**Thesis.** Current frameworks were designed to secure people and conventional systems. Extending them to AI assumes AI behaves like one or the other. It does not:

- An agent acts like a user, but it is not a person.
- A model runs like software, but its behavior is not deterministic.
- Both can be manipulated through the content they read.
- Both change over time, through drift, model updates, and new tools.

The framework therefore treats AI as its own class of actor. Agents can also go wrong without any attacker, by acting beyond their instructions, so controls assume both manipulation and misbehavior. Agents are security principals, in the identity sense, with their own identity and delegated authority. The term carries no legal meaning of agency. Models and agents have a lifecycle that is governed like a workforce: onboarded, supervised, changed under control, and retired. Agents are the clearest example of this premise, but it applies equally to models and the data that shapes them.

**Scope.** In scope: AI agents, LLMs and other models, the data AI learns from and reads, AI platforms and tool configurations, AI use by the workforce, and third-party AI services.

Out of scope:

- AI used by attackers, such as deepfakes and AI-enabled fraud. Defenses against these belong in existing fraud and social engineering controls.
- Fairness, bias, explainability, and consumer protection topics, including AI disclosure to customers. ACTOR is a security framework and does not address them, except where DEL-AP-04 requires that consequential decisions follow applicable law.
- Model risk management. ACTOR complements, and does not replace, model risk management programs such as those required in financial services.

Using ACTOR alone does not demonstrate compliance with any AI law or regulation. GVN-CO-01 requires organizations to identify the obligations that apply to them.

**Baseline security.** ACTOR assumes foundational security practices, such as MFA, patching, and identity hygiene, are already in place through frameworks such as NIST CSF 2.0 or the CIS Controls. It does not repeat them.

## Design principles

1. **Tool-neutral.** Controls describe outcomes and mechanisms, never a specific product. Product guidance lives in separate implementation notes.
2. **AI as an actor.** Agents get identity, delegated authority, supervision, and offboarding, the same disciplines applied to people.
3. **Least agency.** Grant the minimum data, tools, and autonomy a task needs. Expand only with justification.
4. **Humans hold authority.** Agents hold capability. High-impact actions require a human approval that the agent cannot satisfy.
5. **Assume manipulation and misbehavior.** Any content an AI reads may be hostile, and an agent may act beyond its instructions with no attacker involved. Controls limit what a manipulated or misbehaving AI can do, not only whether it happens.
6. **Know where it came from.** Verify the provenance of models, data, and agents before trusting them. What an AI learns from shapes how it behaves.
7. **Continuous, not point-in-time.** AI behavior changes. Monitoring and evaluation run for the life of the system, and changes trigger re-review.
8. **Plan for failure.** AI and its providers will fail or change without notice. Critical processes keep running, and models, prompts, and data can be rolled back.
9. **Implementable in tiers.** Every control has a tier, so a small organization can start with Foundational controls and grow. No control depends on a control at a higher tier. A lower-tier control may use the output of a higher-tier control where it exists, such as discovery results feeding the inventory, but never requires it.
10. **Mapped, not isolated.** Controls are designed to map to established frameworks so organizations can reuse existing audits and evidence. v0.1.2 maps every control to NIST CSF 2.0, SP 800-53 Rev 5, the NIST AI RMF, and the OWASP LLM and Agentic Top 10 lists. Mappings to further frameworks follow in v0.2.

## Definitions and conventions

These terms have the following meanings throughout ACTOR.

| Term | Meaning |
| --- | --- |
| AI system | Any system that uses a model to generate content, predictions, or decisions, including AI features embedded in other software. |
| Agent | An AI system that can take actions, such as calling tools, changing data, or sending messages, rather than only producing output for a person to read. |
| Vendor assistant | An agent the vendor builds and runs, such as an AI assistant built into a productivity suite. It is registered once at platform level. |
| Configured agent | An agent a person builds on a vendor platform, such as a custom assistant, low-code agent, or scheduled task. Each one is registered. |
| Built AI system | An AI system or agent the organization develops or hosts itself. Controls that say "the organization builds" apply only to these. |
| AI workload identity | A non-human identity used by an AI system other than an agent, such as a service account for a retrieval or ingestion pipeline, or an API key an application uses to call a model. |
| Browsing agent | An agent that operates a person's own web browser and the sites that person is signed in to, such as the agent mode of a mainstream assistant. |
| Desktop agent | An agent that operates applications on a person's own computer by reading the screen and controlling the mouse and keyboard, also called a computer-use agent. |
| Coding agent | An agent that writes and runs code in a person's terminal or code editor, with that person's repository and cloud access. Browsing, desktop, and coding agents all work inside a session the person is already signed in to, which is why DEL-ID-03 treats them together. Earlier drafts called them session agents. |
| In scope | The AI systems the organization has decided ACTOR applies to, recorded in the inventory (INV-AS-01). |
| Approved | Authorized through the organization's documented process, such as the acceptable use policy (GVN-PO-01) or pre-deployment review (GVN-RK-02). |
| Sensitive data | Data the organization classifies as requiring protection, such as personal, confidential, regulated, or secret data. |
| Untrusted content | Any content the organization does not control, including web pages, inbound email, shared or external documents, tool and API output, and user-supplied files. |
| Risk rating | The rating assigned to an AI use case under GVN-RK-01, based on data sensitivity, autonomy, and impact. High risk means the levels the organization's method designates as high risk. |
| Action risk level | The level assigned to a type of agent action under DEL-AP-01. High-impact actions are those at the high or critical level. |
| Task mandate | A signed statement, issued by the person or system that starts an agent task, of the intended outcome, permitted actions and targets, limits, and expiry. Used by DEL-DG-05. |
| Implementation tier | Foundational, Managed, or Advanced. Describes the maturity of a control, not the risk of a system. |
| Critical process | A business process whose disruption the organization has determined would cause significant harm, as identified in business continuity planning. |
| Trust boundary | The edge of the systems and people authorized for a given set of data. Data crossing it reaches the outside world or people not authorized for it. |
| Human approval and human review | Approval happens before an action runs (human in the loop). Review happens after it runs (human on the loop). |
| Qualified person | A person the organization designates, by role and training, as able to evaluate a decision and overturn it. |
| Materially affect | A decision that changes a person's access to credit, employment, housing, insurance, education, healthcare, essential services, or legal rights, or as defined by applicable law. |

**Organization-defined values.** Where a control says "at a frequency the organization defines and documents" or "within a time the organization defines," the organization sets the value based on risk rating and records it. Where ACTOR sets a minimum, such as "at least annually," the organization may be stricter but not looser. Where a control names an event, such as a significant change or a modification that meets defined criteria, the organization documents the criteria for that event.

**Every sentence is a requirement.** Each sentence of a control is a requirement and may be tested separately. Controls with lettered parts, such as (a), (b), and (c), are met only when every part is met.

**Absolute requirements.** Where a control says "never," "cannot," "no," or "only," it is met by a configured preventive control plus documented verification at each review of that control.

**Review records.** Every review, test, exercise, and assessment that a control requires is recorded with the date, the people involved, the scope, the findings, and the actions taken. These records are evidence under GVN-CO-03.

**Implementation mode.** Each control is met in one of three ways, and the organization records which one applies to each in-scope system:

- **Operated.** The organization runs the control itself.
- **Configured.** The organization sets a vendor's admin setting and keeps evidence of the setting.
- **Assured.** The vendor provides the control. The organization verifies it through vendor documentation, an independent attestation such as a SOC 2 Type II report or ISO/IEC 27001 or 42001 certificate, contract terms, and a functional test where possible. Assured controls are re-confirmed at each vendor reassessment under GVN-TP-03, or at least annually where GVN-TP-03 is not in place.

**Platform limits.** Where a control says "where the platform allows," or a platform cannot meet a control, the organization either does not grant the capability the control protects or records an exception under GVN-RK-03.

**Existing systems and contracts.** AI systems and contracts in place before the organization adopts ACTOR are brought into conformance within a period the organization defines and documents. Gaps during that period are tracked as exceptions under GVN-RK-03.

**Not applicable.** A control may be marked not applicable when its subject does not exist in the organization, for example model training controls where no models are trained. Each not-applicable decision records the rationale and the approver and is reviewed with the inventory. A justified not-applicable control does not prevent a tier claim.

**Conformance.** ACTOR has no certification scheme. Alignment with a tier is self-assessed unless it has been independently assessed under GVN-AC-05. Every tier claim states its type. An "in place" claim means the controls were designed and implemented at a point in time. An "operating" claim means they ran as designed over a period of at least six months, or one full cycle of each periodic control, whichever is longer.

## Framework at a glance

ACTOR has seven functions. Govern sets direction for all of them. The other six run as a loop: any change to an AI system sends it back through the cycle.

```mermaid
flowchart LR
    GVN["Govern (GVN)<br/>accountability, policy, risk, third parties, workforce"]
    INV["Inventory (INV)"] --> DEL["Delegate (DEL)"] --> HRD["Harden (HRD)"] --> DEF["Defend (DEF)"] --> MTR["Monitor (MTR)"] --> RSP["Respond (RSP)"]
    RSP -- "change: new tool or scope, model update, drift, incident" --> INV
    GVN -.-> INV & DEL & HRD & DEF & MTR & RSP
```

This loop is the main structural difference from a checklist. A new tool, a wider scope, a provider model update, detected drift, or an incident triggers re-inventory and re-review, because AI risk changes even when no one touches the configuration.

**Two kinds of controls.** 53 controls are **New**, meaning AI-specific work with no usual equivalent, and 82 are **Extends**, meaning they add AI scope to a practice most organizations already run. [Part One](#part-one-ai-specific-controls) holds the New controls by function. [Part Two](#part-two-extensions-of-existing-practice) holds the Extends controls grouped by the practice they belong to. For an organization that only consumes vendor AI, the split is 27 New controls and 67 extensions.

| Function | Code | New | Extends | Total |
| --- | --- | --- | --- | --- |
| Govern | GVN | 2 | 20 | 22 |
| Inventory | INV | 2 | 7 | 9 |
| Delegate | DEL | 15 | 7 | 22 |
| Harden | HRD | 10 | 22 | 32 |
| Defend | DEF | 16 | 3 | 19 |
| Monitor | MTR | 6 | 13 | 19 |
| Respond | RSP | 2 | 10 | 12 |
| **Total** | | **53** | **82** | **135** |

**Control IDs** follow the pattern FUNCTION-CATEGORY-NN, for example DEL-ID-01. When citing ACTOR next to other frameworks, put the framework name before the ID, as in ACTOR DEL-ID-01, the same way practitioners cite CSF PR.AA-01. The three-letter function codes and hyphenated format avoid collisions with NIST CSF 2.0, SP 800-53, NIST AI 600-1, the CSA AI Controls Matrix, and the Secure Controls Framework.

**Applies to** shows the main subject of each control: Agents, Models, Data (training, retrieval, and memory data), Platforms (AI services and tools), Use (how people use AI), or All.

## Part One: AI-specific controls

ACTOR has two kinds of controls. The 53 controls in this part are **New**: AI-specific work with no usual equivalent in an existing security program. They cover agent identity and delegation, action risk levels and human approval, untrusted content, agent behavior baselines, halt mechanisms, and the other things that only exist because AI is now an actor. Read this part first. It is the framework.

The other 82 controls are **Extends**: each adds AI scope to a practice most organizations already run, such as identity and access management, data protection, or incident response. They are in [Part Two](#part-two-extensions-of-existing-practice), grouped by the practice they belong to, so the owner of each practice can be handed one short table. Each function below ends with a pointer to its extensions.

Control IDs, tiers, profiles, and the crosswalk are the same for both kinds. The split changes how the catalog reads, not what it requires.

## Govern (GVN)

Govern sets who is accountable for AI risk, what uses are allowed, and how AI risk is classified. It applies across every other function.

| ID | Control statement | Applies to | Tier |
| --- | --- | --- | --- |
| **GVN-PO Policy and acceptable use** | | | |
| GVN-PO-04 | AI-enabled security tools that can take actions, such as isolating hosts, disabling accounts, or changing configurations, are recorded in the agent registry and governed under ACTOR like any other agent. Other AI features in security tools are assessed under GVN-TP-01. | Agents | Foundational |
| **GVN-CO Compliance obligations** | | | |
| GVN-CO-02 | For each AI system, the organization determines its regulatory role, such as provider or deployer, and any risk classification that triggers additional obligations. The role is reassessed when the organization fine-tunes, rebrands, or modifies a model or AI system in a way that meets criteria the organization defines and documents. | All | Foundational |

Govern also has 20 controls that extend existing practices: Risk management and exceptions (4), Third-party risk management (4), Acceptable use policy (3), Security governance and reporting (3), Compliance management (2), Security awareness and training (2), Asset inventory (1), Internal audit and assurance (1). They are in [Part Two](#part-two-extensions-of-existing-practice).

## Inventory (INV)

Inventory establishes what AI exists, who owns it, and what it can reach. You cannot delegate, harden, or monitor what you have not found.

| ID | Control statement | Applies to | Tier |
| --- | --- | --- | --- |
| **INV-AG Agent registry** | | | |
| INV-AG-01 | Every agent is recorded in an agent registry with owner, purpose, scopes, connected systems, autonomy level, and a named halt authority who can order it stopped. Where the platform issues the agent its own identity, the registry records it. Agents that users build on an approved platform may be registered through the platform's admin inventory if it records owner and connected systems. | Agents | Foundational |
| INV-AG-02 | The registry records each agent's tools, connectors, plugins, and scheduled tasks, as far as the platform exposes them to administrators. | Agents | Foundational |

Inventory also has 7 controls that extend existing practices: Asset inventory (4), Data protection (1), Identity and access management (1), Software supply chain security (1). They are in [Part Two](#part-two-extensions-of-existing-practice).

## Delegate (DEL)

Delegate treats agents as principals. Each agent is identifiable as itself, receives only the authority it needs, and cannot take high-impact actions without a human. Delegate consolidates emerging agent identity and authorization guidance into implementable controls.

| ID | Control statement | Applies to | Tier |
| --- | --- | --- | --- |
| **DEL-ID Agent identity** | | | |
| DEL-ID-01 | Each agent accesses company systems through its own identity or through delegated access issued to the agent, such as an OAuth grant to the agent's application, as recorded in the agent registry. No agent is configured with a person's password or MFA factor. No agent uses a person's session cookie or signed-in session, except browsing, desktop, and coding agents permitted by DEL-ID-03. | Agents | Foundational |
| DEL-ID-03 | Browsing, desktop, and coding agents are disabled unless approved through pre-deployment review under GVN-RK-02. Approved agents of these kinds are technically limited to approved sites and applications. They do not operate, from the person's own session, on systems the organization designates as sensitive, including financial, administrative, and HR applications. | Agents | Foundational |
| DEL-ID-04 | Browsing and desktop agents that need to reach sensitive systems run in an isolated browser profile, virtual desktop, or vendor-hosted browser with separate sign-ins and no access to the person's own session. | Agents | Managed |
| DEL-ID-05 | In agents the organization builds or hosts, each agent's identity is bound to its workload and its approved configuration, using workload attestation or an equivalent mechanism, such as SPIFFE workload identities or signed deployment manifests. An agent whose code, model, tools, or configuration differs from the approved version cannot obtain credentials until the change is approved through change review, such as HRD-DV-01 for prompts and configuration. | Agents | Advanced |
| **DEL-DG Delegation** | | | |
| DEL-DG-01 | Agents acting for a user use delegation, not impersonation. The agent and the user are both recorded in identity provider logs, and in downstream system logs where the downstream system supports it. Where it does not, the AI platform's logs link each action to both. | Agents | Managed |
| DEL-DG-02 | A delegated agent is limited to the access its task requires, and never exceeds what both the user and the agent are allowed to do. Agents shared with users act with each user's own delegated permissions, narrowed to the task. An agent that runs under a shared or builder's credential is made available only to people already authorized for everything that credential can reach. Before production use and after scope changes, tests confirm that (a) a restricted account cannot reach data or actions through the agent that it cannot reach directly, and (b) the agent cannot reach systems or data outside its task. | Agents | Foundational |
| DEL-DG-03 | In multi-agent systems the organization builds or orchestrates, (a) agents authenticate each other using workload identity, such as mutual TLS or signed tokens, before accepting instructions, (b) an agent that hands work to another passes on no more than its own authority, limited to what the task needs, through down-scoped tokens or an equivalent mechanism, (c) the person who authorized the work is recorded at every handoff, and (d) the orchestrator enforces a maximum number of handoffs or steps that the organization defines and documents. Instructions from agents outside the organization's control are treated as untrusted content. | Agents | Advanced |
| DEL-DG-05 | In agents the organization builds or orchestrates, the person or system that starts a task issues a signed task mandate that states the intended outcome, the permitted actions and targets, limits such as amounts and time, and an expiry. The mandate is recorded, passed to sub-agents and downstream services the organization controls, and checked before each high and critical action, and an action outside the mandate is blocked. Mandates contain only the personal data the task needs. | Agents | Advanced |
| **DEL-LA Least agency** | | | |
| DEL-LA-03 | Before an agent automates a process, the process is documented. The documentation identifies the steps that require human approval before they run and the steps that require human review after they run. | Agents | Managed |
| DEL-LA-04 | Agents cannot create scheduled tasks, new credentials, startup items, or copies of models or data outside approved locations unless that capability is approved and recorded in the agent registry, where the platform allows. Persistence that agents create is detected and reviewed. | Agents | Managed |
| **DEL-AP Human approval** | | | |
| DEL-AP-01 | Each type of agent action is assigned an action risk level. The organization defines at least high and critical levels and what an agent may do without approval at each level. Action risk levels account for whether the action can be reversed. Actions that cannot be reversed, such as payments, deletions, and messages sent outside the organization, are at least high. High and critical actions require explicit human approval before they run. An approval issued by another agent or automated system is not human approval, and an approval does not carry over to actions taken by other agents the approved agent invokes. Where a platform cannot require approval for an action, the agent is not given the tool or permission for that action. | Agents | Foundational |
| DEL-AP-02 | Approvals for high and critical actions are requested on a channel the agent cannot control or read. The approval record is bound on the server side to a hash of the exact action and its parameters, and is single-use. Platforms that cannot meet this are not given critical actions. | Agents | Advanced |
| DEL-AP-03 | (a) Each approval authorizes one specific action. Session-wide or standing approval options are disabled where the platform allows, and prohibited by policy where it does not. (b) The approval request shows the action, its target, and its expected impact. (c) Where approval records are available, approval patterns are reviewed for rubber-stamping at a frequency the organization defines and documents, using criteria such as approval time and decline rate, and findings are acted on. | Agents | Managed |
| DEL-AP-04 | For AI-assisted decisions that materially affect people, such as credit, hiring, or access to services, (a) the organization documents the applicable legal requirements on human review, notice, explanation, and appeal, and follows them. (b) Where law sets no requirement, decisions from high-risk use cases are reviewed before they take effect by a person the organization designates as qualified. (c) Other decisions can be appealed to such a person. (d) The principal reasons for each decision are recorded by the reviewer or derived from documented decision factors, not taken only from the model's own explanation, and can be given to the affected person. | All | Foundational |
| DEL-AP-05 | Approvals for critical actions, and for high actions the organization designates, require the approver to authenticate with phishing-resistant MFA, such as a FIDO2 security key or passkey. Where the platform supports it, this authentication is required at the time of approval. Where it does not, approvers authenticate with phishing-resistant MFA to sign in to the agent platform, approver sessions are limited to a short lifetime, and per-action authentication is adopted when the platform supports it. Each approval is recorded with the approver's identity, the authentication method, the time, and the action approved. Where a platform cannot require phishing-resistant authentication for approvers at all, those actions are not given to the agent. | Agents | Foundational |

Delegate also has 7 controls that extend existing practices: Identity and access management (7). They are in [Part Two](#part-two-extensions-of-existing-practice).

## Harden (HRD)

Harden reduces the attack surface before anything runs: secure platform configuration, a trusted supply chain, protected data with known provenance, and secure development. What a model learns from shapes how it behaves, so training data is gated like any other privileged input.

| ID | Control statement | Applies to | Tier |
| --- | --- | --- | --- |
| **HRD-CF Secure configuration** | | | |
| HRD-CF-05 | New AI features and agents that vendors add to existing platforms are held disabled, or on a restricted release channel, until reviewed under GVN-RK-02, where the platform allows. Where it does not, the feature is reviewed within a time the organization defines and documents after release. | Platforms | Foundational |
| **HRD-DP Data protection** | | | |
| HRD-DP-02 | AI search and retrieval systems return only content the requesting user can access in the original system. Permissions and deletions are applied at query time or synchronized within a time the organization defines and documents. Sources whose permissions the platform cannot honor are not connected, or are limited to content every user may see. This is confirmed before enablement by a test with a restricted account. | All | Foundational |
| HRD-DP-05 | Before AI tools that search or summarize company data are enabled, permissions on files, sites, and mailboxes within their reach are reviewed against criteria for overshared access that the organization defines and documents. Findings are remediated or accepted as risks before enablement. The review is repeated at a frequency the organization defines and documents. | Platforms | Foundational |
| HRD-DP-10 | AI systems the organization builds or configures give the model only the data the task needs. Retrieval returns no more results than a documented limit, tool output passes only the fields the task uses, and whole mailboxes, folders, tables, or other collections are not placed in the model's context by default. | Data | Managed |
| **HRD-PV Data provenance** | | | |
| HRD-PV-02 | Every dataset used to train, fine-tune, or evaluate a model has a recorded source, owner, usage rights, and collection date. | Data | Managed |
| HRD-PV-03 | New training, fine-tuning, and evaluation data passes a documented intake gate before use. The gate checks for anomalous or duplicate samples, embedded instructions, known poisoning patterns, sensitive data, and prohibited content, and records each result. Data from public or untrusted sources is quarantined until it passes. | Data | Managed |
| HRD-PV-04 | Datasets are versioned and integrity-protected with hashes or signatures, and lineage is tracked from source through each transformation to the model version it produced, so the exact data behind any model can be reproduced. | Data | Advanced |
| HRD-PV-05 | Synthetic, anonymized, or de-identified data used to train, fine-tune, or evaluate models is tested before use, using a documented method, to confirm that it does not reproduce source records and cannot reasonably be linked back to real people. Results are recorded with the dataset under HRD-PV-02. | Data | Managed |
| **HRD-MP Model protection** | | | |
| HRD-MP-02 | Before release, models the organization trains or fine-tunes on sensitive data are tested, using documented tests, for whether the model reproduces training records or reveals whether a given record was in its training data. Results are recorded. A model that fails the documented threshold is not released until the cause is fixed, for example by removing the data, retraining, or using privacy-preserving training. | Models | Advanced |
| **HRD-DV Secure development** | | | |
| HRD-DV-04 | System prompts contain no credentials, secrets, or sensitive data. Access control, authorization, and other security decisions are enforced outside the model and do not depend on the system prompt staying confidential. System prompts are reviewed for this before deployment. | Agents | Foundational |

Harden also has 22 controls that extend existing practices: Data protection (7), Secure configuration management (4), Secure development lifecycle (4), Software supply chain security (4), Identity and access management (1), Privacy program (1), Third-party risk management (1). They are in [Part Two](#part-two-extensions-of-existing-practice).

## Defend (DEF)

Defend protects AI while it runs. It assumes manipulation will sometimes succeed, so it limits what a manipulated model or agent can reach and do.

| ID | Control statement | Applies to | Tier |
| --- | --- | --- | --- |
| **DEF-IN Input protection** | | | |
| DEF-IN-01 | An agent that reads untrusted content does not hold high-impact write tools, or tools that send data outside the organization, in the same session unless human approval gates those tools. Rendering external links or images in output counts as sending data out. For vendor assistants, the organization disables the combinations it can control, such as web access or external connectors, for high-risk users and use cases, and relies for the rest on the vendor's documented exfiltration protections, confirmed under GVN-TP-01. | Agents | Foundational |
| DEF-IN-02 | Untrusted content, such as web pages, email, documents, and tool output, is marked as data, delimited from instructions, and never placed in system or developer instructions. In agents the organization builds, designs that stop untrusted content from changing the agent's plan or tool choice are used where feasible. Because no current method fully separates data from instructions, DEF-IN-01 applies. | All | Managed |
| DEF-IN-03 | Inputs to AI systems the organization builds that handle sensitive data or hold tools are screened for prompt injection using detection rules or classifiers. Detection and false-positive rates are measured against a test set at a frequency the organization defines and documents. For vendor platforms, the vendor's injection protections are confirmed under GVN-TP-01 and enabled where configurable. | All | Managed |
| **DEF-OU Output handling** | | | |
| DEF-OU-03 | Customer-facing AI output is filtered against a documented content policy that defines harmful, prohibited, and off-policy content. Filter actions are logged. | All | Foundational |
| DEF-OU-04 | Applications and pipelines the organization builds do not execute model-generated code, queries, or commands against production systems unless (a) a person reviews them before execution, or (b) they run in a sandbox with no access to production data or credentials, and the sandbox, its permissions, and the data it can reach are documented and tested. DEF-TL-05 covers code run by agents; this control covers code generated inside an application flow. | Use | Managed |
| DEF-OU-05 | Inputs to customer-facing AI are screened against the documented content policy before they reach the model, to detect prohibited requests, abuse, and attempts to extract system instructions or data. Screening actions are logged. DEF-OU-03 covers the output side. | All | Managed |
| **DEF-TL Tool and action enforcement** | | | |
| DEF-TL-02 | Documented rate and spending limits are technically enforced through provider quotas, project budgets, or an AI gateway to cap runaway or abusive consumption. Where a provider only alerts, the alert triggers the halt mechanism in DEF-TL-06. | All | Managed |
| DEF-TL-03 | Tool calls of agents the organization builds, or whose tools it hosts, pass through a policy enforcement point that checks each action against the agent's scope and the action's risk level. The check uses the agent's current authority, so a revoked credential, a halted agent, or an expired task scope blocks the next action, and current risk signals, such as monitoring alerts, can require approval or block the action. | Agents | Advanced |
| DEF-TL-04 | Models the organization exposes to external users through an API or application have per-client authentication, quotas, and rate limits. Query volume and pattern anomalies that may indicate model extraction or inversion are monitored and throttled. | Models | Advanced |
| DEF-TL-05 | Code that an agent runs on its own executes in an isolated environment, such as a vendor sandbox, container, or virtual machine. Local agents use the tool's sandbox or require approval for each command, and are not given administrator rights or access to production credentials on the workstation. | Agents | Foundational |
| DEF-TL-06 | (a) Every agent can be stopped within a time the organization defines and documents, through a platform kill switch, disabling the agent or its connectors, or revoking its credentials. (b) Step, loop, or run-time limits, documented for each agent, stop runaway agents automatically, configured where the platform allows and confirmed in vendor documentation where it does not. (c) Agents in high-risk use cases stop, or are restricted to read-only, when monitoring they rely on fails or a control failure is detected, where the platform allows. (d) The halt is demonstrated by test at least annually. | Agents | Foundational |
| DEF-TL-07 | Decisions to grant an agent access, expand its scope, or allow its actions are made by deterministic mechanisms, such as identity provider policy, platform permissions, and policy engines. Output from a model or classifier may inform a decision, for example by raising an action's risk level or requiring human approval, but cannot by itself grant access or allow an action that policy would otherwise block. DEL-AP-01 separately requires that approvals come from a person. | Agents | Managed |
| **DEF-PS Poisoning and manipulation defenses** | | | |
| DEF-PS-01 | Only authorized contributors can add content to curated AI knowledge sources, such as agent knowledge bases and retrieval indexes, or change training and fine-tuning data, and every change is logged and attributable. For assistants that search the general content estate, source-system permissions and HRD-DP-05 apply. | Data | Managed |
| DEF-PS-02 | Content ingested into retrieval stores the organization builds is tagged with its source and trust level, so retrieval filters and downstream controls can exclude or restrict untrusted content. | Data | Managed |
| DEF-PS-03 | Agent long-term memory is scoped to a user or task, and its owner can view and delete it. In agents the organization builds, memory writes from untrusted content pass documented validation or require user confirmation. On vendor platforms that cannot do this, memory is disabled for high-risk use cases. | Agents | Managed |
| DEF-PS-04 | User feedback, ratings, and conversation data are checked for manipulation before they are used to retrain or tune a model. Checks use documented criteria, such as volume anomalies and coordinated submissions, and results are recorded. | Models | Advanced |

Defend also has 3 controls that extend existing practices: Data protection (1), Network security (1), Secure development lifecycle (1). They are in [Part Two](#part-two-extensions-of-existing-practice).

## Monitor (MTR)

Monitor watches AI for the life of the system. It covers logging, agent behavior baselines, model drift, vulnerability management, and ongoing adversarial testing.

| ID | Control statement | Applies to | Tier |
| --- | --- | --- | --- |
| **MTR-LG Logging** | | | |
| MTR-LG-04 | In agents the organization builds, logs carry trace IDs, such as W3C Trace Context, that link the authorizing person to the agent and to each step and tool call, including across agent-to-agent handoffs within systems the organization controls. | Agents | Advanced |
| **MTR-BH Behavior baselines** | | | |
| MTR-BH-02 | Each agent has a documented behavior baseline covering systems accessed, volume, timing, and tools. Deviations beyond documented thresholds generate alerts. | Agents | Advanced |
| MTR-BH-04 | Decoy credentials, records, or files are placed where AI systems and agents can reach them but have no legitimate reason to use them, and any access to a decoy generates an alert that is investigated as a possible scope violation or compromise. | All | Managed |
| **MTR-DR Drift and integrity** | | | |
| MTR-DR-02 | Production models the organization deploys or pins are evaluated against a defined test set at a frequency the organization defines and documents. After any model, training, or data update, the model passes the same evaluation before release to production. For vendor-managed models that change without notice, the test set is run after announced changes and on a documented schedule. | Models | Managed |
| MTR-DR-03 | Thresholds for accuracy, safety, and output quality are defined for the MTR-DR-02 test set. A breach triggers review, and rollback where the model version is under the organization's control. | Models | Managed |
| MTR-DR-04 | Retrieval stores, agent memory, and training data that the organization controls are scanned for injected instructions or anomalous content at a frequency the organization defines and documents, and unexpected changes generate alerts. | Data | Managed |

Monitor also has 13 controls that extend existing practices: Logging and monitoring (7), Security testing (2), Change management (1), Incident response (1), Threat intelligence (1), Vulnerability management (1). They are in [Part Two](#part-two-extensions-of-existing-practice).

## Respond (RSP)

Respond adapts incident response to AI. The evidence is prompts, context, and tool calls. Containment means revoking agent authority and rolling back models, prompts, or data. Respond also keeps critical processes running when AI is unavailable.

| ID | Control statement | Applies to | Tier |
| --- | --- | --- | --- |
| **RSP-CN Containment and recovery** | | | |
| RSP-CN-03 | A documented procedure identifies poisoned data and removes it from datasets, retrieval stores, and memory, traces it to affected models and outputs, rolls back or retrains affected models, and assesses downstream effects. The procedure is exercised at least annually. | Data | Advanced |
| RSP-CN-04 | A halted or contained agent resumes only after the cause is addressed and its monitoring, logging, halt mechanism, and permission limits are verified to work. The owner documents the resume decision and remaining risks. Agents built or configured the same way are checked for the same failure. The halt mechanism itself is defined in DEF-TL-06. | Agents | Foundational |

Respond also has 10 controls that extend existing practices: Incident response (7), Business continuity and disaster recovery (3). They are in [Part Two](#part-two-extensions-of-existing-practice).

## Part Two: Extensions of existing practice

The 82 controls in this part are tagged **Extends**. Each one names the security practice it belongs to. You meet an Extends control by updating the policy, procedure, or technical control you already have, not by creating a parallel AI version of it. The evidence for the existing control, updated to show AI in scope, is the evidence for the ACTOR control.

The controls are grouped by practice rather than by ACTOR function, so that each table can be handed to the person who owns that practice. The ACTOR category column shows where each control sits in the function model, and the ID carries the function code. For example, DEL-LC-02 extends offboarding: add agents, their tokens, their connectors, and their scheduled tasks to the leaver checklist you already use.

These controls are still specific. "Include AI in your IAM program" would not get an organization to agents holding no permission to change their own roles (DEL-LA-02) or to agents being unable to touch the logs that watch them (MTR-LG-05). Each row states what AI adds to the practice.

| Existing practice | Controls |
| --- | --- |
| [Data protection](#data-protection) | 9 |
| [Identity and access management](#identity-and-access-management) | 9 |
| [Incident response](#incident-response) | 8 |
| [Logging and monitoring](#logging-and-monitoring) | 7 |
| [Asset inventory](#asset-inventory) | 5 |
| [Secure development lifecycle](#secure-development-lifecycle) | 5 |
| [Software supply chain security](#software-supply-chain-security) | 5 |
| [Third-party risk management](#third-party-risk-management) | 5 |
| [Risk management and exceptions](#risk-management-and-exceptions) | 4 |
| [Secure configuration management](#secure-configuration-management) | 4 |
| [Acceptable use policy](#acceptable-use-policy) | 3 |
| [Business continuity and disaster recovery](#business-continuity-and-disaster-recovery) | 3 |
| [Security governance and reporting](#security-governance-and-reporting) | 3 |
| [Compliance management](#compliance-management) | 2 |
| [Security awareness and training](#security-awareness-and-training) | 2 |
| [Security testing](#security-testing) | 2 |
| [Change management](#change-management) | 1 |
| [Internal audit and assurance](#internal-audit-and-assurance) | 1 |
| [Network security](#network-security) | 1 |
| [Privacy program](#privacy-program) | 1 |
| [Threat intelligence](#threat-intelligence) | 1 |
| [Vulnerability management](#vulnerability-management) | 1 |

### Data protection

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| INV-DF-01 | For each AI system, the organization documents what data it can read, where prompts and outputs are stored, and how long they are kept. | INV-DF Data flows | All | Managed |
| HRD-DP-01 | AI access to data is restricted according to the organization's data classification. The classifications each AI system may access are recorded in the inventory. Where a platform does not enforce classification labels, sources containing restricted data are not connected to it. | HRD-DP Data protection | All | Managed |
| HRD-DP-04 | Retention periods for prompts, outputs, and AI logs are documented and meet legal, regulatory, business, and investigation requirements. (a) Legal holds override deletion, using platform eDiscovery or compliance export where available. (b) Deletion requests are honored within the time set by law or policy across logs, retrieval stores, and fine-tuning data the organization controls, and vendor retention, including abuse-monitoring retention, is confirmed under GVN-TP-01. (c) Where data cannot be removed from a trained model, the limitation is documented, and the model is retrained or retired when law, contract, or a documented risk decision requires it. | HRD-DP Data protection | All | Managed |
| HRD-DP-06 | Technical controls warn on or block sensitive data sent to unapproved AI tools, using documented rules that enforce the acceptable use policy. The rules also check text inside uploaded files, images, and audio, where the tool can extract it. | HRD-DP Data protection | Use | Managed |
| HRD-DP-07 | Access to approved AI services from company devices and networks is limited to the company's own tenant or account, using tenant restrictions, network security controls, or enterprise browser policy, so personal accounts on the same services cannot be used with company data. | HRD-DP Data protection | Use | Managed |
| HRD-DP-08 | Derived AI data, including embeddings, vector indexes, prompt and response caches, conversation history, and agent memory, inherits the highest classification of its sources. It is access-controlled, encrypted, separated by tenant or user where shared, and included in the data inventory and in deletion requests. | HRD-DP Data protection | Data | Managed |
| HRD-DP-09 | People who label training data or review AI inputs and outputs, including contractors and vendor staff, see only the data their task needs. Sensitive fields are masked where the task allows. The work happens in an environment that blocks downloading and copying, reviewers are bound by confidentiality terms, and their access is logged and removed when the work ends. | HRD-DP Data protection | Data | Managed |
| HRD-MP-01 | Model weights and fine-tuned models are access-controlled and encrypted at rest. For provider-hosted fine-tuned models, access is restricted through the provider's access controls, and customer-managed keys are used where offered. | HRD-MP Model protection | Models | Managed |
| DEF-OU-02 | Output from AI systems that can access sensitive data is screened with documented detection rules before it leaves the organization or reaches users not authorized for that data, using data loss prevention in the AI gateway, the platform, or the channel the output is sent through. Screening also covers text inside files, images, and audio the AI produces, where the tool can extract it. | DEF-OU Output handling | All | Managed |

### Identity and access management

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| INV-SH-02 | OAuth grants to AI services in company identity and SaaS platforms, and API keys in company AI provider accounts, code repositories, and secret stores, are discovered and reviewed at a frequency the organization defines and documents. Unapproved or unused grants and keys are revoked. | INV-SH Shadow AI discovery | Platforms | Managed |
| DEL-ID-02 | Credentials for agents and other AI workload identities expire within a maximum lifetime the organization defines and documents, and are scoped to the systems and actions recorded in the agent registry or inventory, using workload identity federation, managed identities, or token exchange where the target system supports it. Where only static keys are supported, keys are scoped to the minimum, stored in a secrets manager, and rotated on a documented schedule. Prompts, configuration files, and code are scanned for secrets, and findings are remediated. | DEL-ID Agent identity | All | Managed |
| DEL-DG-04 | Users cannot grant AI applications or agents access to company systems or data without approval. User consent to third-party apps is restricted to approved apps in the company identity platform. On managed devices, browser extension installation is restricted to approved extensions. API keys in company AI provider accounts are created only by authorized users. | DEL-DG Delegation | Use | Foundational |
| DEL-LA-01 | Agents receive read-only access by default. Write access is granted per tool, or per connector where the platform does not separate read and write, with a documented justification. DEL-DG-02 sets the outer limit of what a delegated agent may reach; this control sets the default within it. | DEL-LA Least agency | Agents | Foundational |
| DEL-LA-02 | Agent identities hold no permission to change their own roles, scopes, or credentials, or to approve their own access requests. Requests to expand an agent's permissions are approved by an administrator, not by the agent's user or builder. This is confirmed when access is granted and at each review of agent access. | DEL-LA Least agency | Agents | Foundational |
| DEL-LA-05 | (a) Agents hold no standing write access or high-impact permissions while idle, where the platform allows. These permissions are granted for a specific task, are recorded, and expire when the task ends or within a maximum time the organization defines and documents. (b) No agent holds a combination of permissions that lets it complete a process the organization requires to have separation of duties, such as creating and approving the same payment, or requesting and granting the same access. Where a platform cannot grant permissions per task, the standing permissions are recorded in the agent's risk rating and reviewed under DEL-LC-01. | DEL-LA Least agency | Agents | Managed |
| DEL-LC-01 | Access for agents and other AI workload identities is reviewed on the same cadence as privileged accounts, with the owner attesting to each scope. | DEL-LC Agent lifecycle | All | Managed |
| DEL-LC-02 | Agent identities, other AI workload identities, tokens, connectors, and scheduled tasks are removed within a time the organization defines and documents after the agent's purpose ends. The identity is disabled first and deleted after a defined waiting period, so that undocumented dependencies surface while the agent can still be restored. When the owner leaves or changes role, shared agents are reassigned or removed within the same time. Where the platform does not expose these items to administrators, deprovisioning the owner's platform account through enterprise identity meets this control. | DEL-LC Agent lifecycle | All | Foundational |
| HRD-CF-02 | AI platforms use enterprise identity (SSO, and SCIM where supported). Tenant-wide AI settings are changed only by named administrators. Building and sharing agents is limited to approved builders, and sharing beyond a team requires approval. Administrative changes are logged, and where the platform does not log them, changes are recorded through change management. | HRD-CF Secure configuration | Platforms | Foundational |

### Incident response

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| MTR-TS-01 | Employees and customers have a documented, published channel to report suspicious, unexpected, or harmful AI behavior. Reports are logged and triaged. Customer reports feed the complaint management process. | MTR-TS Testing and reporting | Use | Foundational |
| RSP-PL-01 | The incident response plan defines AI incidents, including manipulation, data leakage, harmful agent actions, agent actions taken beyond their instructions, and model compromise. It defines near-misses and severity criteria for both, and near-misses are recorded and reviewed. | RSP-PL Preparation | All | Foundational |
| RSP-PL-02 | AI incident scenarios, including halting a misbehaving agent, are exercised in tabletops at least annually. | RSP-PL Preparation | All | Managed |
| RSP-IV-01 | Investigators can reconstruct an AI incident from prompts, outputs, retrieved content, tool calls, and approvals, to the extent the platform records them. Gaps in what platforms record are identified before an incident and recorded as risks. Reconstruction is demonstrated at least annually in an exercise or a real investigation. | RSP-IV Investigation | All | Managed |
| RSP-IV-02 | Evidence collection covers AI artifacts, including model and dataset versions, system prompts, agent configurations and memory, retrieval sources, and vendor logs, where available, and preserves them before any rollback under RSP-CN-02 or deletion. | RSP-IV Investigation | All | Managed |
| RSP-CN-01 | Runbooks cover containment, including invoking the halt mechanism required by DEF-TL-06, revoking agent tokens, disabling tools and connectors, pausing scheduled tasks, and blocking AI services. Any agent can be disabled without disabling the account of the person who owns or uses it, by disabling the agent, its connectors, or the AI feature for that user. Where a platform cannot do this, the runbook states the fallback. | RSP-CN Containment and recovery | Agents | Foundational |
| RSP-IM-01 | Legal and compliance determine whether an AI incident must be reported to regulators, customers, vendors, or other parties whose systems an agent affected, under law and contract. Notifications meet the shortest applicable deadline, and notification decisions are documented. | RSP-IM Improvement and notification | All | Foundational |
| RSP-IM-02 | After each AI incident and exercise, a lessons-learned review is recorded within a time the organization defines and documents. Resulting updates to controls, baselines, risk ratings, and evaluation test sets are tracked to completion. | RSP-IM Improvement and notification | All | Managed |

### Logging and monitoring

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| MTR-LG-01 | Agent actions, tool calls, approvals, and the acting identity are logged, with retention that meets legal, regulatory, and incident response requirements. For vendor platforms, the organization enables the platform's audit logging, confirms what it captures, exports logs where platform retention is too short, and records gaps as risks. | MTR-LG Logging | Agents | Foundational |
| MTR-LG-02 | Prompts and outputs are logged for AI systems the organization designates by risk rating, and the designation is documented. These logs receive the access controls and encryption required for the most sensitive data they may contain. | MTR-LG Logging | All | Managed |
| MTR-LG-03 | The logs required by MTR-LG-01 and MTR-LG-02 feed the central SIEM and are correlated with target-system logs. Agent actions are distinguished from human actions where identity data allows, and gaps are recorded. | MTR-LG Logging | All | Managed |
| MTR-LG-05 | (a) Agents cannot read, change, or disable the logs and monitors that observe them. Agent logs are written to storage the agent's identity cannot modify, and monitoring treats agent output as possibly crafted to evade or exploit the monitor. (b) Logs for high-risk agents are append-only or tamper-evident, such as write-once storage or hash-chained records, where the platform or log pipeline allows. (c) The approval record or task mandate that authorized each high and critical action is retained with the action's log entry, and halts, credential revocations, and any action attempted after a revocation are logged. | MTR-LG Logging | Agents | Managed |
| MTR-LG-06 | Sensitive data in prompts, outputs, retrieved content, and tool calls is removed or masked, using documented rules, before it reaches observability, analytics, or debugging tools. This does not apply to destinations approved to hold that data and protected under MTR-LG-02. Debug captures and traces that contain prompts or outputs are deleted within a time the organization defines and documents. | MTR-LG Logging | All | Managed |
| MTR-BH-01 | Documented detection rules alert on indicators of manipulation, such as unexpected resources, scope creep, and unprompted requests for sensitive data. Rule effectiveness is reviewed at a frequency the organization defines and documents. | MTR-BH Behavior baselines | Agents | Managed |
| MTR-BH-03 | AI security alerts are routed to the security operations function with defined triage and escalation procedures. | MTR-BH Behavior baselines | All | Managed |

### Asset inventory

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-AC-02 | Every AI system and agent has a named business owner accountable for its actions and outcomes. | GVN-AC Accountability | All | Foundational |
| INV-AS-01 | A maintained inventory records each AI system, model, agent platform, and AI feature enabled in existing software that processes sensitive data, with owner, purpose, data accessed, and risk rating. It is reconciled at least annually against procurement and expense records, and, where INV-SH-01 discovery is in place, against its results; the reconciliation does not depend on INV-SH-01. Differences are resolved and recorded. | INV-AS AI asset inventory | All | Foundational |
| INV-AS-02 | The inventory records model versions, providers, and hosting location for each system. Where a provider does not disclose or fix the model version, the inventory records the product, release channel, and provider-stated model family. | INV-AS AI asset inventory | Models | Managed |
| INV-AS-03 | Retired models are removed from service. Weights and associated data the organization holds are disposed of or archived under policy. | INV-AS AI asset inventory | Models | Managed |
| INV-SH-01 | Unapproved AI services, browser extensions, employee-built agents, and models and AI runtimes installed on endpoints are discovered through automated network, endpoint, browser, identity, or SaaS monitoring that runs at least monthly. Discovery includes endpoint checks, because locally run models do not appear in network traffic. Discovery records show which tools are in use and by whom, and, where inline inspection is in place, the data sent to them. Findings are reviewed and resolved. | INV-SH Shadow AI discovery | Use | Managed |

### Secure development lifecycle

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| HRD-DV-01 | System prompts, agent instructions, and agent tool configurations are version-controlled and changed through review. Where the platform has no version history, configurations are exported or recorded before each change. | HRD-DV Secure development | Agents | Managed |
| HRD-DV-02 | AI systems the organization builds follow a secure development lifecycle that includes threat modeling for AI-specific threats. Agents the organization configures or acquires are threat modeled against a recognized agentic threat list, such as the OWASP Top 10 for Agentic Applications, before deployment. | HRD-DV Secure development | All | Managed |
| HRD-DV-03 | (a) All code, including AI-generated code, goes through the same review, testing, and scanning before merge. (b) Automated checks confirm that each new dependency exists in an approved package registry and comes from a trusted source. (c) Applications and scripts built with AI by people outside a development team are reviewed by a qualified person before they process company data, connect to company systems, or are shared beyond their creator. | HRD-DV Secure development | Use | Foundational |
| HRD-DV-05 | MCP servers and other tool servers the organization exposes authenticate each client, accept only tokens issued for that server, never pass client tokens through to downstream systems, and authorize each tool call for the calling user or agent. | HRD-DV Secure development | Agents | Managed |
| DEF-OU-01 | Systems the organization builds or integrates validate model output before executing, rendering, or storing it, using documented checks such as output encoding, schema validation, allowlists, and parameterized queries. | DEF-OU Output handling | All | Foundational |

### Software supply chain security

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| INV-DF-02 | AI systems the organization builds have a bill of materials for models, datasets, and libraries in a standard machine-readable format such as CycloneDX or SPDX. Prompts, tools, and accessible data are recorded in the same document or a linked registry. The bill of materials is updated when any listed component changes. | INV-DF Data flows | All | Advanced |
| HRD-SC-01 | Plugins, extensions, connectors, MCP servers, agent skills, prompt templates, and agent configurations are reviewed for requested permissions and source before installation, or users are limited to an admin-approved catalog. | HRD-SC Supply chain | Agents | Foundational |
| HRD-SC-02 | Locally installed plugins, connectors, and MCP servers are pinned to approved versions and hashes, and updates are reviewed before use. For remote servers that cannot be pinned, tool names, descriptions, and parameters are recorded at approval. Where tooling can detect a change to any of them, the changed tool is blocked until it is re-approved, because a changed description can carry new instructions to the model. Where tooling cannot detect changes, the server is reassessed at a frequency the organization defines and documents. | HRD-SC Supply chain | Agents | Managed |
| HRD-SC-03 | Models and datasets come from sources on a documented approved list. Before use, each is verified for origin and integrity, and the verification is recorded. | HRD-SC Supply chain | Models | Managed |
| HRD-SC-04 | Model files and AI dependencies are integrity-checked against published hashes, or signatures where the publisher provides them, and scanned for malicious code. Models are loaded using file formats that cannot execute code, or in isolated environments when that is not possible. | HRD-SC Supply chain | Models | Managed |

### Third-party risk management

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-TP-01 | AI vendors and AI features embedded in existing software are assessed before use, including data use, training on customer data, and retention. Before purchase, the organization confirms the service plan provides the admin audit logs, conversation export, and retention controls its other ACTOR controls rely on. Vendors are rated for criticality, and concentration risk from reliance on a single provider is identified. | GVN-TP Third-party AI | Platforms | Foundational |
| GVN-TP-02 | Contracts with AI vendors signed or renewed after the organization adopts ACTOR are checked for (a) data ownership and training on customer data, (b) incident notification, (c) audit rights or independent assurance reports, and regulator access where regulation requires it, (d) access to usage logs and telemetry, (e) data location, (f) return or deletion of data at exit, (g) subcontractor obligations, and (h) responsibility for AI output, including intellectual property indemnity. Where the vendor offers only standard terms, or an existing contract falls short, gaps are recorded as exceptions under GVN-RK-03. | GVN-TP Third-party AI | Platforms | Managed |
| GVN-TP-03 | AI vendors are reassessed at least annually, or more often at a frequency the organization defines by criticality. Each vendor rated critical under GVN-TP-01 has a documented exit plan that covers (a) provider shutdown, (b) acquisition, and (c) model deprecation. | GVN-TP Third-party AI | Platforms | Managed |
| GVN-TP-04 | AI vendors disclose the model providers and subprocessors behind their service, by contract or by a published list with change notification. The organization subscribes to change notices and reviews changes under GVN-TP-03. | GVN-TP Third-party AI | Platforms | Managed |
| HRD-PV-01 | Providers of models, datasets, and agents are asked for provenance documentation, such as model cards, data sheets, attestations, or an AI bill of materials, which is reviewed before acquisition or first use. Gaps are recorded as risks. | HRD-PV Data provenance | All | Foundational |

### Risk management and exceptions

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-RK-01 | Each AI use case is assigned a risk rating using a documented method with defined levels, based on data sensitivity, level of autonomy, and impact of its actions. The method designates which levels are high risk. At minimum, use cases whose outputs or actions affect a person's health, money, employment, or legal rights, or that hold write access to systems of record, are designated high risk. | GVN-RK Risk classification | All | Foundational |
| GVN-RK-02 | Each AI system, and each new AI feature in an existing platform, passes a documented pre-deployment review against applicable ACTOR controls before production use. The organization documents which controls apply at each risk rating. High-risk use cases also require a documented risk assessment and approval by a designated approver. | GVN-RK Risk classification | All | Foundational |
| GVN-RK-03 | Exceptions to ACTOR controls and AI policy are approved by the system owner and the executive named under GVN-AC-01, documented with compensating controls, and given an expiry date. Expired exceptions are renewed or closed. | GVN-RK Risk classification | All | Foundational |
| GVN-RK-04 | AI risk appetite and risk thresholds are documented, approved by the executive named under GVN-AC-01, and used to decide exceptions and pre-deployment approvals. | GVN-RK Risk classification | All | Managed |

### Secure configuration management

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| HRD-CF-01 | Each approved AI platform has a documented secure configuration baseline covering data retention, training opt-out, sharing, connectors, and admin controls. | HRD-CF Secure configuration | Platforms | Foundational |
| HRD-CF-03 | Configuration is checked against the baseline at a frequency the organization defines and documents, and after vendor releases that add or change data handling, sharing, connector, or admin settings. Deviations are corrected or approved as exceptions. | HRD-CF Secure configuration | Platforms | Managed |
| HRD-CF-04 | Self-hosted model endpoints, AI APIs, and the data stores behind AI systems, including vector databases, caches, message queues, and storage for training data and model files, require authentication. This includes development and test instances. Network access to them is limited to documented users and systems, and they are not reachable from the internet unless approved. | HRD-CF Secure configuration | Platforms | Foundational |
| HRD-CF-06 | Endpoint AI agents, such as local coding and desktop agents, are configured through managed policy that users cannot override, covering approval mode, allowed tools and MCP servers, and sandboxing. Agent instruction and configuration files from third-party repositories or workspaces are not loaded without review. | HRD-CF Secure configuration | Agents | Managed |

### Acceptable use policy

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-PO-01 | An AI acceptable use policy classifies approved tools by data sensitivity and use case, publishes a sanctioned path for requesting new tools, and defines prohibited uses and data that must not be entered into AI systems. Users acknowledge the policy before they are given access to AI tools. Enforcement of the approved tool list in platform settings is covered by HRD-CF-02 and DEL-DG-04. | GVN-PO Policy and acceptable use | Use | Foundational |
| GVN-PO-02 | The acceptable use policy prohibits users from giving AI agents their passwords or MFA factors, and from pasting or exporting session cookies, tokens, or personal API keys into AI tools. Agents connect to company systems only as permitted by DEL-ID-01 and DEL-ID-03. | GVN-PO Policy and acceptable use | Use | Foundational |
| GVN-PO-03 | AI policy is reviewed at least annually and when a new AI capability is adopted that meets review criteria the organization defines and documents. | GVN-PO Policy and acceptable use | All | Managed |

### Business continuity and disaster recovery

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| RSP-CN-02 | AI assets the organization controls, including models, configurations, system prompts, retrieval indexes, and agent memory, are versioned and backed up, and can be rolled back to a known-good version or restored within defined recovery objectives. Restoration is demonstrated by test at least annually. | RSP-CN Containment and recovery | All | Managed |
| RSP-BC-01 | Critical processes that depend on AI are identified with recovery objectives. Each has documented fallback procedures for when the AI or its provider is unavailable, and named people trained to run them. | RSP-BC Business continuity | All | Foundational |
| RSP-BC-02 | Fallback procedures are tested at least annually, including a provider outage and a forced model change. | RSP-BC Business continuity | All | Managed |

### Security governance and reporting

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-AC-01 | A named executive owns AI security risk. AI risk is reported to senior management, and to the board or a board committee where one exists, at a frequency the organization defines and documents. | GVN-AC Accountability | All | Foundational |
| GVN-AC-03 | A cross-functional AI governance group, including security, legal, compliance, privacy, risk, and the business, operates under a documented charter. | GVN-AC Accountability | All | Managed |
| GVN-AC-04 | AI security metrics and key risk indicators are defined and documented, each with a threshold. They are tracked and included in the AI risk reporting required by GVN-AC-01. | GVN-AC Accountability | All | Managed |

### Compliance management

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-CO-01 | An obligations register records the AI laws, regulations, and sector guidance that apply to each use case. The register is reviewed at least annually and when a use case is added or changed. | GVN-CO Compliance obligations | All | Foundational |
| GVN-CO-03 | Evidence that AI controls are operating, including approvals, inventories, reviews, tests, and logs, is retained for a period the organization defines and documents that meets legal and regulatory requirements. It can be produced on request for regulators, auditors, and customers. | GVN-CO Compliance obligations | All | Foundational |

### Security awareness and training

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-WF-01 | People who use AI are trained before use, and at least annually, on safe use, data handling, and recognizing manipulated or incorrect output. Completion is recorded. | GVN-WF Workforce | Use | Foundational |
| GVN-WF-02 | Staff who build, administer, or secure AI systems complete role-based training on AI-specific threats and controls before taking on the role and at least annually after that. Completion is recorded. | GVN-WF Workforce | All | Managed |

### Security testing

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| MTR-TS-02 | Customer-facing and tool-using AI systems are tested for prompt injection, data leakage, and excessive agency before production release and after changes that meet criteria the organization defines and documents. For vendor platforms, testing covers the organization's configuration, connectors, and agents, within the vendor's published testing rules. Findings are tracked to remediation. | MTR-TS Testing and reporting | All | Managed |
| MTR-TS-03 | Independent red teams, internal or external, test AI systems adversarially at a frequency based on risk rating that the organization defines and documents. | MTR-TS Testing and reporting | All | Advanced |

### Change management

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| MTR-DR-01 | Provider model changes are tracked as change events. Where a provider allows model versions to be pinned, they are pinned and changed through review. Where it does not, provider release notes are monitored and changes are reviewed according to the system's risk rating. Changes to the organization's own prompts, instructions, and tool configurations are covered by HRD-DV-01. | MTR-DR Drift and integrity | Models | Foundational |

### Internal audit and assurance

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| GVN-AC-05 | ACTOR controls are independently assessed by internal audit or a qualified third party at a frequency the organization defines and documents. | GVN-AC Accountability | All | Managed |

### Network security

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| DEF-TL-01 | Agent network egress is restricted to approved destinations. For agents that run on vendor infrastructure, web access is disabled or limited to approved domains where the platform allows, and the remaining exposure is recorded in the risk rating. DEF-IN-01 governs which tools an agent may hold while reading untrusted content; this control governs where it may connect. | DEF-TL Tool and action enforcement | Agents | Managed |

### Privacy program

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| HRD-DP-03 | A privacy impact assessment, or a data protection impact assessment where law requires one, is completed for AI use cases that process personal data and confirms a lawful basis for the processing. | HRD-DP Data protection | All | Foundational |

### Threat intelligence

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| MTR-VM-02 | AI threat intelligence, such as MITRE ATLAS techniques, is reviewed at a frequency the organization defines and documents. Each review records relevant threats and the resulting control changes, or the decision that none are needed. | MTR-VM Vulnerability and threat management | All | Managed |

### Vulnerability management

| ID | Control statement | ACTOR category | Applies to | Tier |
| --- | --- | --- | --- | --- |
| MTR-VM-01 | Vulnerabilities in AI frameworks, models, and libraries are tracked and remediated on defined timelines. | MTR-VM Vulnerability and threat management | All | Managed |

## Implementation tiers

Every control carries a tier, so organizations adopt the framework in stages. v0.1.2 has 135 controls: 50 Foundational, 71 Managed, and 14 Advanced.

| Tier | Intended for | What it achieves |
| --- | --- | --- |
| Foundational | Every organization using AI, including small firms with an IT administrator or MSP but no dedicated security staff | Ownership, acceptable use, an inventory, an exception process, agents off shared credentials, controlled browsing, desktop, and coding agents, new vendor AI features held for review, human approval for high-impact actions, basic logging, retained evidence, a tested halt mechanism, an AI-aware incident plan, and fallbacks for when AI is unavailable |
| Managed | Organizations with a security function or an MSP or vCISO partner | Delegation instead of impersonation, configuration baselines, injection and output defenses, model integrity checks, tenant restrictions, protection of derived AI data, managed endpoint agents, SIEM integration, drift evaluation with quality thresholds, pre-release testing, and backup and rollback |
| Advanced | Organizations building their own AI systems, running high-autonomy agents, or seeking independent assurance of any AI system | Hardware-bound approvals, policy enforcement on every tool call, behavior baselines, trace IDs across agents, dataset lineage, multi-agent delegation controls, and independent red teaming |

Tiers are cumulative. An organization claims a tier only when every control at that tier and below is in place for in-scope systems, or is justified as not applicable. Tier selection depends on the organization's risk, not only its size. Regulated organizations should expect to need many Managed controls.

## Adopting ACTOR alongside your existing program

ACTOR is an overlay. It is designed to be added to the framework an organization already uses, such as NIST CSF 2.0, ISO/IEC 27001, or the CIS Controls, not run as a separate program. Three tools keep the effort proportional.

**ACTOR Essentials.** A starting set of 18 Foundational controls that remove the most AI risk for an organization that mainly uses vendor AI. Essentials is a starting point, not a tier. Claiming the Foundational tier still requires every Foundational control.

| ID | What it achieves |
| --- | --- |
| GVN-AC-02 | Someone owns every AI system and agent. |
| GVN-PO-01 | People know which AI tools are approved and what data stays out. |
| GVN-TP-01 | AI vendors are checked before data reaches them. |
| GVN-WF-01 | People who use AI know the risks. |
| INV-AS-01 | You know what AI is in use. |
| INV-AG-01 | You know which agents can act, and who can stop them. |
| DEL-ID-01 | Agents never use people's passwords or sessions. |
| DEL-ID-03 | Browser, desktop, and coding agents are off until approved. |
| DEL-DG-04 | Users cannot connect AI apps to company data on their own. |
| DEL-AP-01 | A person approves high-impact agent actions. |
| HRD-CF-01 | Each AI platform has a secure baseline configuration. |
| HRD-CF-05 | New vendor AI features stay off until reviewed. |
| HRD-DP-02 | AI search only shows people what they could already open. |
| HRD-DP-05 | Overshared files are fixed before AI search is turned on. |
| DEF-IN-01 | Agents that read untrusted content cannot also act or send data out freely. |
| DEF-TL-06 | Every agent can be stopped quickly, and the stop is tested. |
| MTR-LG-01 | Agent actions and approvals are logged. |
| RSP-PL-01 | The incident response plan covers AI incidents. |

**Deployment profiles.** Organizations select every profile that describes them. A control applies when the organization has any profile the control lists. Controls outside the organization's profiles are not applicable and need no separate rationale.

| Profile | Description | Controls that apply |
| --- | --- | --- |
| Consumed | Uses vendor AI products as delivered, such as AI assistants in productivity suites, chat assistants, and AI features in existing software | 94 |
| Configured | Also builds agents, assistants, knowledge bases, or workflows on a vendor platform | 111 |
| Built | Also develops or hosts its own AI systems, including applications on model APIs, retrieval pipelines, self-hosted models, and tool servers | 135 |

An organization that only consumes vendor AI has 94 applicable controls, 47 of them Foundational.

**New and Extends.** Each control is marked as New, meaning AI-specific work with no usual equivalent, or Extends, meaning it adds AI scope to a practice most security programs already run. For a Consumed organization, 67 of its 94 applicable controls extend existing practices, and 29 of its 47 Foundational controls do. Extends controls are best implemented by updating the existing policy, procedure, or control rather than creating a new one.

The Extends controls are listed by practice in [Part Two](#part-two-extensions-of-existing-practice), one table per practice, and the New controls by function in [Part One](#part-one-ai-specific-controls).

The control data files carry these as the relation, extends, profiles, and essentials fields.

**How to add ACTOR to an existing program.** Follow these steps in order. They assume the organization already runs a control framework such as NIST CSF 2.0, ISO/IEC 27001, or the CIS Controls, with a control register and evidence for each control.

1. **Scope.** Select the deployment profiles that describe the organization and the tier it will claim. Filter the control spreadsheet to that profile and tier. Everything else is not applicable and needs no rationale.
2. **Extend first.** For each applicable control marked Extends, open the existing policy, procedure, or control named in its Part Two table and add the AI scope the ACTOR control describes. Do not create a parallel AI control. For example, DEL-LC-02 extends offboarding: add agents, their tokens, and their scheduled tasks to the leaver checklist. The evidence for the existing control, updated to show AI in scope, is the evidence for the ACTOR control.
3. **Place the New controls.** For each applicable control marked New, add an entry to the control register under the framework category the crosswalk maps it to. The [CSF 2.0 view](#actor-controls-by-nist-csf-20-category) gives the placement for CSF programs; the crosswalk gives SP 800-53 and AI RMF identifiers for programs built on those. Record the ACTOR ID in the entry so assessors can find the requirement text.
4. **Reuse evidence where the mapping is close.** Where a mapped control is already implemented and assessed, cite that evidence and add only what the ACTOR control requires beyond it. Mappings show alignment, not equivalence, so check the ACTOR statement before claiming the existing evidence covers it.
5. **Record exceptions once.** Where a vendor platform cannot meet a control, record the exception under GVN-RK-03 and reference it from the register entry, rather than opening a separate exception in each framework.
6. **Report in the existing format.** Assessment results for ACTOR controls roll up into the organization's existing framework reporting through the mapped categories. A separate AI report is optional.

Organizations that use a GRC platform can import [controls/actor-controls.csv](controls/actor-controls.csv) as a control set and [controls/actor-crosswalk.csv](controls/actor-crosswalk.csv) as the mapping between it and the frameworks already loaded.

## Recommended values

Many controls leave a frequency, time limit, or threshold to the organization, because the right value depends on size and risk. The values below are reference points, not requirements. An organization that documents a different value still conforms. An assessor can use them to judge whether a documented value is reasonable.

| Control | Recommended value |
| --- | --- |
| GVN-AC-01 | AI risk reported to senior management quarterly and to the board at least annually. |
| GVN-AC-05 | Policy and control set reviewed at least annually and after any AI incident. |
| GVN-RK-01 | Floor stated in the control: health, money, employment, legal rights, and write access to systems of record are high risk. |
| GVN-TP-03 | Critical vendors reassessed every six months; others annually. |
| INV-SH-02 | Discovery results reviewed monthly; unapproved tools blocked or approved within 30 days. |
| DEL-AP-03 | Approval records reviewed quarterly for rubber-stamping; any approver above 95 percent approval rate is sampled. |
| DEL-AP-05 | Approver sessions expire within one working day and after 30 minutes idle. |
| DEL-LC-02 | Identity disabled within 24 hours of purpose end or owner departure; deleted after 30 days. |
| HRD-CF-03 | Platform settings compared to baseline quarterly and within one week of a vendor release note that touches sharing, data, connectors, or admin settings. |
| HRD-DP-02 | Restricted-account test before enablement and after any permission model change. |
| HRD-DP-05 | Overshared means shared with the whole organization or by anyone-with-link and containing HR, finance, legal, executive, or client data. Review repeated quarterly. |
| HRD-SC-02 | Unpinnable remote servers reassessed quarterly. |
| DEF-IN-03 | Injection pattern lists updated monthly. |
| DEF-TL-06 | Halt within 15 minutes for high-risk agents, one hour for others; step limit at 10 times normal run length; halt test annually. |
| MTR-BH-01 | Baselines refreshed quarterly and after any change to an agent's tools or scope. |
| MTR-DR-02 | Test set run monthly and after any model or prompt change. |
| MTR-DR-04 | Retrieval sources scanned weekly. |
| MTR-TS-03 | High-risk systems red-teamed annually; others every two years. |
| MTR-VM-02 | AI vulnerability advisories reviewed weekly. |

## Standards mapping

Mappings are informative. They show topical alignment, not equivalence, and meeting an ACTOR control does not by itself satisfy a mapped requirement. The function-level table gives the overall shape. The control-level crosswalk below it, also published as [controls/actor-crosswalk.csv](controls/actor-crosswalk.csv) and as columns in the control data, maps each control to NIST CSF 2.0 subcategories, NIST SP 800-53 Rev 5 controls, NIST AI RMF 1.0 subcategories, the OWASP Top 10 for LLM Applications (2025), the OWASP Top 10 for Agentic Applications (2026), and ISO/IEC 42001:2023 clauses and Annex A controls. "none" in an OWASP column means the control is governance, detection, or response work that does not mitigate a specific listed weakness. Where CSF 2.0 or SP 800-53 has no concept for an AI-specific requirement, such as human approval of agent actions or appeal of automated decisions, the nearest control is given and the AI RMF entry carries the real alignment.

| Function | NIST CSF 2.0 | NIST AI RMF | OWASP LLM Top 10 (2025) | ISO/IEC 42001:2023 |
| --- | --- | --- | --- | --- |
| Govern (GVN) | Govern (GV), including supply chain risk (GV.SC) | Govern | Supports all | Clauses 4 to 6 and 9; A.2 policies, A.3 internal organization, A.10 third parties |
| Inventory (INV) | Identify (ID.AM asset management) | Map | LLM03 Supply Chain | A.4 resources for AI systems |
| Delegate (DEL) | Protect (PR.AA identity and access) | Manage | LLM06 Excessive Agency | A.9 use of AI systems, A.6.2.5 deployment |
| Harden (HRD) | Protect (PR.PS platform security, PR.DS data security) | Manage | LLM03 Supply Chain, LLM04 Data and Model Poisoning, LLM07 System Prompt Leakage, LLM08 Vector and Embedding Weaknesses | A.6 AI system life cycle, A.7 data for AI systems |
| Defend (DEF) | Protect (PR.DS), Detect (DE) | Manage | LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM05 Improper Output Handling, LLM10 Unbounded Consumption | A.6.1.3 responsible design and development, A.6.2.6 operation and monitoring |
| Monitor (MTR) | Detect (DE.CM continuous monitoring) | Measure | LLM01 Prompt Injection, LLM09 Misinformation | Clause 9.1; A.6.2.6 operation and monitoring, A.6.2.8 event logs |
| Respond (RSP) | Respond (RS), Recover (RC) | Manage | Supports all | Clause 10; A.8.4 communication of incidents |

### Control-level crosswalk

| ACTOR | NIST CSF 2.0 | SP 800-53 Rev 5 | NIST AI RMF | OWASP LLM 2025 | OWASP Agentic 2026 | ISO/IEC 42001 |
| --- | --- | --- | --- | --- | --- | --- |
| GVN-AC-01 | GV.RR-01, GV.OV-01 | PM-2, PM-9 | GOVERN 2.3, GOVERN 2.1 | none | none | 5.1, 5.3, A.3.2 |
| GVN-AC-02 | GV.RR-02, ID.AM-01 | CM-8, PM-10 | GOVERN 2.1 | none | none | 5.3, A.3.2, A.10.2 |
| GVN-AC-03 | GV.RR-02, GV.RM-03 | PM-2, PM-29 | GOVERN 2.1, GOVERN 3.1 | none | none | 5.3, A.3.2 |
| GVN-AC-04 | GV.OV-03, GV.OV-01 | PM-6, CA-7 | MEASURE 1.1, GOVERN 1.5 | none | none | 6.2, 9.1 |
| GVN-AC-05 | ID.IM-01, GV.OV-02 | CA-2, CA-7 | MEASURE 1.3, GOVERN 1.5 | none | none | 9.2, 9.3 |
| GVN-PO-01 | GV.PO-01, PR.AT-01 | PL-4, AC-20 | GOVERN 1.2 | LLM02 | none | 5.2, A.2.2, A.9.2 |
| GVN-PO-02 | GV.PO-01, PR.AA-01 | PL-4, IA-5 | GOVERN 1.2 | none | ASI03 | A.2.2, A.9.2 |
| GVN-PO-03 | GV.PO-02 | PL-1 | GOVERN 1.5, GOVERN 1.2 | none | none | A.2.4, 9.3 |
| GVN-PO-04 | ID.AM-01, ID.AM-02 | CM-8, PM-5 | GOVERN 1.6 | LLM06 | ASI10 | A.9.4, A.6.2.6 |
| GVN-RK-01 | ID.RA-04, ID.RA-05 | RA-2, RA-3 | MAP 1.5, MAP 5.1 | none | none | 6.1.2, 8.2 |
| GVN-RK-02 | ID.RA-07, ID.RA-05 | CA-6, RA-3 | MAP 5.1, MANAGE 1.3 | none | none | 6.1.4, 8.4, A.6.2.5 |
| GVN-RK-03 | ID.RA-07 | CA-5, RA-7 | MANAGE 1.4 | none | none | 6.1.3, 8.3 |
| GVN-RK-04 | GV.RM-02, GV.RM-01 | PM-9, PM-28 | GOVERN 1.3, MAP 1.5 | none | none | 5.1, 6.1.2, 6.2 |
| GVN-CO-01 | GV.OC-03 | PM-9, PM-28 | GOVERN 1.1 | none | none | 4.1, 4.2, A.2.3 |
| GVN-CO-02 | GV.OC-03, GV.OC-02 | PM-9, PM-28 | GOVERN 1.1, MAP 1.1 | none | none | 4.1, 4.2, A.10.2 |
| GVN-CO-03 | GV.OC-03, PR.PS-04 | AU-11, CA-7 | GOVERN 1.4 | none | none | 7.5, 9.1 |
| GVN-TP-01 | GV.SC-06, GV.SC-04 | SR-6, SA-9 | GOVERN 6.1, MAP 4.1 | LLM03 | none | 8.1, A.10.3 |
| GVN-TP-02 | GV.SC-05 | SA-4, SA-9 | GOVERN 6.1, MAP 4.1 | LLM03 | none | A.10.2, A.10.3 |
| GVN-TP-03 | GV.SC-07, GV.SC-10 | SR-6, SA-9, CP-2 | GOVERN 6.2, MANAGE 3.1 | LLM03 | none | 9.1, A.10.3 |
| GVN-TP-04 | GV.SC-07 | SR-4, SR-8 | MAP 4.1, MANAGE 3.1 | LLM03 | none | A.4.2, A.10.3 |
| GVN-WF-01 | PR.AT-01 | AT-2, AT-4 | GOVERN 2.2 | LLM09 | ASI09 | 7.2, 7.3, A.4.6 |
| GVN-WF-02 | PR.AT-02 | AT-3, AT-4 | GOVERN 2.2 | none | none | 7.2, A.4.6 |
| INV-AS-01 | ID.AM-01, ID.AM-02 | CM-8, PM-5 | GOVERN 1.6 | none | none | 4.3, A.4.2, A.4.5 |
| INV-AS-02 | ID.AM-02, ID.AM-04 | CM-8, SR-4 | GOVERN 1.6 | LLM03 | none | A.4.2, A.6.2.7 |
| INV-AS-03 | ID.AM-08 | MP-6, SI-12 | GOVERN 1.7 | none | none | A.4.5, A.6.2.6 |
| INV-AG-01 | ID.AM-01, ID.AM-02 | CM-8, AC-2 | GOVERN 1.6, MANAGE 2.4 | none | ASI10 | A.3.2, A.4.2, A.9.4 |
| INV-AG-02 | ID.AM-02 | CM-8 | GOVERN 1.6 | none | ASI04 | A.4.2, A.4.4 |
| INV-SH-01 | DE.CM-01, DE.CM-09 | CM-8, SI-4, AC-20 | GOVERN 1.6 | LLM02 | ASI10 | A.4.2, A.9.2 |
| INV-SH-02 | PR.AA-01, PR.AA-05 | AC-2, IA-5 | GOVERN 1.6, MEASURE 2.7 | none | ASI03 | A.4.2, A.9.2 |
| INV-DF-01 | ID.AM-03, ID.AM-07 | PL-2, SI-12 | MAP 1.1, GOVERN 1.6 | LLM02 | none | A.4.3, A.7.2 |
| INV-DF-02 | ID.AM-02, ID.AM-03 | CM-8, SR-4 | GOVERN 1.6, MAP 4.1 | LLM03 | ASI04 | A.4.4, A.6.2.7 |
| DEL-ID-01 | PR.AA-01, PR.AA-03 | IA-9, AC-2, IA-5 | MEASURE 2.7 | none | ASI03 | A.6.2.5, A.9.2 |
| DEL-ID-02 | PR.AA-01 | IA-5, IA-9, AC-6 | MEASURE 2.7 | LLM07 | ASI03 | A.6.2.5, A.9.2 |
| DEL-ID-03 | PR.AA-05, PR.PS-01 | CM-7, AC-6 | MEASURE 2.7 | LLM06 | ASI03 | A.9.2, A.9.4 |
| DEL-ID-04 | PR.IR-01 | SC-39, SC-7 | MEASURE 2.7 | LLM06 | ASI03 | A.6.2.5, A.9.2 |
| DEL-ID-05 | PR.AA-01, PR.AA-02 | IA-9, IA-5, SI-7 | MEASURE 2.7 | none | ASI03, ASI10 | A.6.1.3, A.6.2.5 |
| DEL-DG-01 | PR.AA-01, PR.PS-04 | AU-2, AU-3, IA-9 | MEASURE 2.8, MEASURE 2.7 | none | ASI03 | A.6.2.8, A.9.2 |
| DEL-DG-02 | PR.AA-05 | AC-3, AC-6, CA-2 | MEASURE 2.7 | LLM06 | ASI03 | A.9.2, A.9.4 |
| DEL-DG-03 | PR.AA-03, PR.AA-05 | IA-9, SC-8, AC-6 | MEASURE 2.7 | LLM06, LLM01 | ASI07, ASI08 | A.6.1.3, A.6.2.5 |
| DEL-DG-04 | PR.AA-05, PR.PS-05 | CM-11, AC-20, AC-6 | MEASURE 2.7 | none | ASI03 | A.9.2, A.10.2 |
| DEL-DG-05 | PR.AA-05, PR.AA-03 | AU-10, AC-3, IA-9 | MAP 3.5, MEASURE 2.7 | LLM06, LLM01 | ASI01, ASI07 | A.6.1.3, A.9.4 |
| DEL-LA-01 | PR.AA-05 | AC-6, AC-3 | MEASURE 2.7, MAP 3.5 | LLM06 | ASI03, ASI02 | A.9.2, A.9.4 |
| DEL-LA-02 | PR.AA-05, PR.AA-01 | AC-5, AC-6, AC-2 | MEASURE 2.7 | LLM06 | ASI03, ASI10 | A.6.2.5, A.9.2 |
| DEL-LA-03 | GV.PO-01, PR.AA-05 | PL-2, AC-6 | MAP 3.5, GOVERN 3.2 | LLM06 | ASI02 | A.6.2.2, A.9.4 |
| DEL-LA-04 | PR.PS-05, DE.CM-09 | CM-7, SI-4 | MEASURE 2.7, MANAGE 2.4 | LLM06 | ASI10 | A.6.2.6, A.9.2 |
| DEL-LA-05 | PR.AA-05 | AC-6, AC-5, AC-2 | MEASURE 2.7, MAP 3.5 | LLM06 | ASI03, ASI02 | A.3.2, A.9.2 |
| DEL-AP-01 | PR.AA-05, GV.PO-01 | AC-6, AC-3, CM-7 | MAP 3.5, GOVERN 3.2 | LLM06 | ASI02, ASI08 | A.5.4, A.6.2.6, A.9.2 |
| DEL-AP-02 | PR.AA-03, PR.AA-05 | AU-10, SC-23, AC-3 | MAP 3.5, MEASURE 2.7 | LLM01, LLM06 | ASI09, ASI01 | A.6.2.6, A.9.2 |
| DEL-AP-03 | PR.AA-05, DE.CM-03 | AC-6, AU-6, AC-3 | MAP 3.5, GOVERN 3.2 | LLM06 | ASI09 | A.9.2 |
| DEL-AP-04 | GV.OC-03 | PM-22, PM-28 | GOVERN 5.2, MAP 3.5 | none | none | A.5.4, A.8.2, A.9.3 |
| DEL-AP-05 | PR.AA-03, PR.AA-05 | IA-2, IA-11, AU-3 | MEASURE 2.7, MAP 3.5 | LLM06 | ASI09, ASI03 | A.9.2 |
| DEL-LC-01 | PR.AA-05 | AC-2, AC-6 | GOVERN 1.5, MEASURE 2.7 | none | ASI03 | 9.1, A.9.2 |
| DEL-LC-02 | PR.AA-01, ID.AM-08 | AC-2, PS-4, PS-5 | GOVERN 1.7, MANAGE 2.4 | none | ASI10, ASI03 | A.4.6, A.9.2 |
| HRD-CF-01 | PR.PS-01 | CM-6, CM-2 | MEASURE 2.7, MEASURE 2.10 | LLM02 | none | A.6.2.5, A.6.2.7 |
| HRD-CF-02 | PR.AA-01, PR.AA-05, PR.PS-04 | IA-2, CM-5, AU-2 | MEASURE 2.7 | none | ASI03 | A.6.2.5, A.9.2 |
| HRD-CF-03 | PR.PS-01, DE.CM-09 | CM-6, CA-7 | MEASURE 2.7, MANAGE 4.1 | none | none | 9.1, A.6.2.6 |
| HRD-CF-04 | PR.AA-03, PR.IR-01 | IA-2, SC-7, AC-3 | MEASURE 2.7 | LLM10 | none | A.4.5, A.6.2.5 |
| HRD-CF-05 | PR.PS-01, ID.RA-07 | CM-7, CM-3 | MANAGE 3.1, MAP 4.2 | none | none | A.6.2.5, A.6.2.6 |
| HRD-CF-06 | PR.PS-01, PR.PS-05 | CM-6, CM-7, CM-11 | MEASURE 2.7 | LLM01, LLM06 | ASI05, ASI04 | A.6.2.5, A.9.2 |
| HRD-SC-01 | PR.PS-05, GV.SC-06 | CM-11, CM-7, SR-6 | MAP 4.1, MAP 4.2 | LLM03 | ASI04 | A.4.4, A.10.3 |
| HRD-SC-02 | PR.PS-01, PR.PS-02 | SI-7, CM-14, CM-3 | MANAGE 3.1, MEASURE 2.7 | LLM03, LLM01 | ASI04, ASI01 | A.4.4, A.6.2.5 |
| HRD-SC-03 | GV.SC-06, PR.PS-02 | SR-4, SR-11, SI-7 | MAP 4.1, MANAGE 3.2 | LLM03, LLM04 | ASI04 | A.7.3, A.7.5, A.10.3 |
| HRD-SC-04 | PR.PS-02, DE.CM-09 | SI-7, SI-3, SC-39 | MEASURE 2.7, MANAGE 3.2 | LLM03 | ASI04, ASI05 | A.4.4, A.7.5 |
| HRD-DP-01 | PR.AA-05, ID.AM-07 | AC-3, AC-16 | MEASURE 2.7, MEASURE 2.10 | LLM02 | none | A.4.3, A.7.2 |
| HRD-DP-02 | PR.AA-05 | AC-3, AC-6 | MEASURE 2.7, MEASURE 2.10 | LLM02, LLM08 | none | A.4.3, A.9.2 |
| HRD-DP-03 | GV.OC-03, ID.RA-05 | RA-8, PT-2 | MEASURE 2.10, GOVERN 1.1 | LLM02 | none | 6.1.4, A.5.2, A.5.4 |
| HRD-DP-04 | GV.OC-03, ID.AM-08 | SI-12, AU-11, MP-6 | MEASURE 2.10, GOVERN 1.7 | LLM02 | none | 7.5, A.4.3, A.6.2.8 |
| HRD-DP-05 | PR.AA-05 | AC-6, AC-3 | MEASURE 2.10, MEASURE 2.7 | LLM02, LLM08 | none | A.4.3, A.6.2.5 |
| HRD-DP-06 | PR.DS-02, DE.CM-01 | AC-4, SC-7, SI-4 | MEASURE 2.10 | LLM02 | none | A.4.3, A.9.2 |
| HRD-DP-07 | PR.IR-01, PR.AA-05 | AC-20, SC-7, AC-4 | MEASURE 2.10 | LLM02 | none | A.4.5, A.9.2 |
| HRD-DP-08 | PR.DS-01, PR.AA-05, ID.AM-07 | SC-28, AC-3, SC-4 | MEASURE 2.10, MEASURE 2.7 | LLM08, LLM02 | ASI06 | A.4.3, A.7.2 |
| HRD-DP-09 | PR.AA-05, GV.SC-05 | AC-6, PS-6, PS-7 | MEASURE 2.10, GOVERN 6.1 | LLM02 | none | A.4.6, A.7.6 |
| HRD-DP-10 | PR.DS-10, PR.AA-05 | AC-6, SA-8 | MEASURE 2.10 | LLM02 | none | A.6.2.2, A.7.2 |
| HRD-PV-01 | GV.SC-06 | SR-4, SA-4 | MAP 4.1, GOVERN 6.1 | LLM03 | ASI04 | A.7.5, A.8.5, A.10.3 |
| HRD-PV-02 | ID.AM-07, GV.OC-03 | SR-4, CM-8 | MAP 4.1, GOVERN 1.6 | LLM04, LLM03 | none | A.7.3, A.7.5 |
| HRD-PV-03 | PR.DS-01, PR.PS-06 | SI-10, SI-7 | MEASURE 2.7, MEASURE 2.1 | LLM04, LLM01 | none | A.7.3, A.7.4 |
| HRD-PV-04 | PR.DS-01, ID.AM-07 | SR-4, SI-7, CM-2 | MEASURE 2.8, MAP 2.3 | LLM04, LLM03 | none | A.7.5, A.7.6 |
| HRD-PV-05 | ID.RA-01, PR.DS-01 | SI-19, SA-11 | MEASURE 2.10 | LLM02 | none | A.7.4, A.7.6 |
| HRD-MP-01 | PR.DS-01, PR.AA-05 | SC-28, AC-3, SC-12 | MEASURE 2.7 | none | none | A.4.5, A.6.2.5 |
| HRD-MP-02 | ID.RA-01, PR.DS-01 | SA-11, RA-3 | MEASURE 2.10, MEASURE 2.7 | LLM02 | none | A.6.2.4, A.7.2 |
| HRD-DV-01 | PR.PS-01 | CM-3, CM-2 | MEASURE 2.7, GOVERN 1.4 | none | none | A.6.2.3, A.6.2.7 |
| HRD-DV-02 | PR.PS-06, ID.RA-03 | SA-3, SA-11, SA-15, RA-3 | MEASURE 2.7, MAP 5.1 | none | ASI01 to ASI10 | A.6.1.3, A.6.2.2, A.6.2.4 |
| HRD-DV-03 | PR.PS-06, PR.PS-05 | SA-11, SR-3, SA-15 | MEASURE 2.7 | LLM03, LLM05 | ASI04 | A.6.1.3, A.6.2.4 |
| HRD-DV-04 | PR.AA-05, PR.PS-06 | IA-5, AC-3, SA-11 | MEASURE 2.7 | LLM07, LLM06 | ASI03 | A.6.1.3, A.6.2.3 |
| HRD-DV-05 | PR.AA-03, PR.AA-05 | IA-9, AC-3, AC-6 | MEASURE 2.7 | none | ASI03, ASI07 | A.6.1.3, A.6.2.5 |
| DEF-IN-01 | PR.AA-05, PR.PS-01 | AC-6, CM-7, AC-5 | MEASURE 2.7, MANAGE 1.3 | LLM01, LLM06 | ASI01, ASI02 | A.6.1.3, A.9.4 |
| DEF-IN-02 | PR.PS-06, PR.PS-01 | SI-10, SA-8 | MEASURE 2.7, MANAGE 1.3 | LLM01 | ASI01 | A.6.1.3, A.6.2.2 |
| DEF-IN-03 | DE.CM-09, ID.IM-02 | SI-10, SI-4 | MEASURE 2.7, MEASURE 2.13 | LLM01 | ASI01 | A.6.1.3, A.6.2.6 |
| DEF-OU-01 | PR.PS-06 | SI-10, SI-15, SA-8 | MEASURE 2.7 | LLM05 | ASI05 | A.6.1.3, A.6.2.4 |
| DEF-OU-02 | PR.DS-02, DE.CM-09 | SI-15, AC-4 | MEASURE 2.10, MEASURE 2.7 | LLM02 | none | A.4.3, A.6.2.6 |
| DEF-OU-03 | GV.PO-01, PR.PS-01 | SI-15, AU-2 | MEASURE 2.6, MANAGE 2.2 | none | none | A.5.4, A.6.2.6, A.9.3 |
| DEF-OU-04 | PR.PS-01, PR.IR-01, PR.AA-05 | SC-39, SI-10, AC-6 | MANAGE 1.3, MEASURE 2.7 | LLM05, LLM06 | ASI05 | A.6.1.3, A.6.2.5 |
| DEF-OU-05 | DE.CM-09, GV.PO-01 | SI-10, SI-4, AU-2 | MEASURE 2.7, MEASURE 2.6 | LLM07, LLM01 | none | A.6.2.6, A.9.3 |
| DEF-TL-01 | PR.IR-01 | SC-7, AC-4, CM-7 | MEASURE 2.7, MANAGE 1.3 | LLM06 | ASI02 | A.4.5, A.6.2.5 |
| DEF-TL-02 | PR.IR-04, PR.PS-01 | SC-5, SC-6 | MEASURE 2.7, MANAGE 2.2 | LLM10 | ASI08 | A.4.5, A.6.2.6 |
| DEF-TL-03 | PR.AA-05, PR.PS-01 | AC-3, AC-6 | MEASURE 2.7, MANAGE 1.3 | LLM06 | ASI02, ASI03 | A.6.1.3, A.6.2.6 |
| DEF-TL-04 | PR.AA-03, PR.IR-04, DE.CM-09 | IA-8, SC-5, SI-4 | MEASURE 2.7, MEASURE 2.4 | LLM10 | none | A.6.2.6, A.10.4 |
| DEF-TL-05 | PR.IR-01, PR.AA-05, PR.PS-01 | SC-39, AC-6, CM-7 | MEASURE 2.7, MANAGE 1.3 | LLM06 | ASI05 | A.4.5, A.6.2.5 |
| DEF-TL-06 | PR.PS-01, RS.MI-01, ID.IM-02 | SI-17, SC-24, IR-4 | MANAGE 2.4, MANAGE 2.3 | LLM06, LLM10 | ASI10, ASI08 | A.6.2.6, A.9.2 |
| DEF-TL-07 | PR.AA-05 | AC-3, AC-24 | MANAGE 1.3, MEASURE 2.7 | LLM01, LLM06 | ASI01, ASI03 | A.6.1.3, A.9.2 |
| DEF-PS-01 | PR.AA-05, PR.DS-01 | AC-3, CM-5, AU-2 | MEASURE 2.7, MAP 2.3 | LLM04, LLM08 | ASI06 | A.4.3, A.7.3 |
| DEF-PS-02 | ID.AM-07, PR.DS-01 | AC-16, SR-4 | MAP 2.3, MEASURE 2.7 | LLM08, LLM04 | ASI06 | A.7.3, A.7.5 |
| DEF-PS-03 | PR.AA-05, PR.DS-01 | AC-3, SI-10 | MEASURE 2.7, MEASURE 2.10 | LLM01 | ASI06 | A.4.3, A.9.2 |
| DEF-PS-04 | PR.DS-01, DE.AE-02 | SI-7, SI-10 | MEASURE 2.7, MEASURE 3.3 | LLM04 | none | A.7.2, A.7.4 |
| MTR-LG-01 | PR.PS-04, DE.CM-09 | AU-2, AU-11, AU-12 | MEASURE 2.8, MANAGE 4.1 | none | none | A.6.2.8 |
| MTR-LG-02 | PR.PS-04, PR.DS-01 | AU-2, AU-9 | MEASURE 2.8, MEASURE 2.10 | none | none | A.4.3, A.6.2.8 |
| MTR-LG-03 | DE.AE-03, PR.PS-04 | AU-6, SI-4 | MEASURE 2.4, MANAGE 4.1 | none | none | A.6.2.6, A.6.2.8 |
| MTR-LG-04 | PR.PS-04, PR.AA-01 | AU-3, AU-10, AU-12 | MEASURE 2.8 | none | ASI03, ASI07 | A.6.2.3, A.6.2.8 |
| MTR-LG-05 | PR.PS-04, PR.AA-05 | AU-9, AU-10, AC-6 | MEASURE 2.7, MEASURE 2.8 | none | ASI10, ASI03 | A.6.2.8 |
| MTR-LG-06 | PR.DS-01, PR.PS-04 | AU-11, SI-12, AU-9 | MEASURE 2.10 | LLM02 | none | A.4.3, A.6.2.8 |
| MTR-BH-01 | DE.CM-09, DE.AE-02 | SI-4, AU-6 | MEASURE 2.4, MANAGE 4.1 | LLM01 | ASI01, ASI10 | 9.1, A.6.2.6 |
| MTR-BH-02 | DE.CM-09, DE.CM-03 | SI-4, AU-6 | MEASURE 2.4, MEASURE 3.1 | LLM06 | ASI10, ASI02 | A.6.2.6, A.9.4 |
| MTR-BH-03 | DE.AE-06, RS.MA-02 | IR-4, IR-5, SI-4 | MANAGE 4.1 | none | none | A.3.3, A.6.2.6 |
| MTR-BH-04 | DE.CM-09, DE.AE-02 | SC-26, SI-4 | MEASURE 2.7 | LLM06 | ASI03, ASI10 | A.6.2.6 |
| MTR-DR-01 | ID.RA-07, PR.PS-02 | CM-3, CM-2 | MANAGE 3.2, MANAGE 4.1 | LLM03 | ASI04 | A.6.2.6, A.10.3 |
| MTR-DR-02 | ID.IM-02, ID.RA-07 | SA-11, CM-4 | MEASURE 2.3, MEASURE 2.5 | LLM09 | none | A.6.2.4, A.6.2.6 |
| MTR-DR-03 | ID.IM-02, PR.PS-01 | CA-7, CM-3 | MEASURE 2.3, MANAGE 2.3 | LLM09 | none | 9.1, A.6.1.2, A.6.2.4 |
| MTR-DR-04 | DE.CM-09, PR.DS-01 | SI-7, SI-4 | MEASURE 2.7, MEASURE 2.4 | LLM04, LLM08 | ASI06 | A.6.2.6, A.7.4 |
| MTR-VM-01 | ID.RA-01, PR.PS-02 | RA-5, SI-2 | MEASURE 2.7, MANAGE 3.1 | LLM03 | ASI04 | A.4.4, A.6.2.6 |
| MTR-VM-02 | ID.RA-02, ID.RA-03 | PM-16, RA-3 | MEASURE 3.1, MAP 5.1 | none | none | 6.1.2, A.6.2.6 |
| MTR-TS-01 | ID.RA-08, RS.MA-02 | IR-6, IR-5 | GOVERN 5.1, MEASURE 3.3 | none | none | A.3.3, A.8.3 |
| MTR-TS-02 | ID.IM-02, PR.PS-06 | SA-11, CA-8 | MEASURE 2.7, MEASURE 1.1 | LLM01, LLM06 | ASI01, ASI02 | A.6.2.4, A.6.2.6 |
| MTR-TS-03 | ID.IM-02, ID.RA-01 | CA-8, CA-2 | MEASURE 1.3, MEASURE 2.7 | none | none | 9.1, A.6.2.4 |
| RSP-PL-01 | ID.IM-04, RS.MA-03, DE.AE-08 | IR-8, IR-4, IR-5 | MANAGE 4.1, MANAGE 4.3 | none | none | 8.1, A.8.4 |
| RSP-PL-02 | ID.IM-02 | IR-3, IR-2 | MANAGE 4.1, MANAGE 2.4 | none | ASI10 | 7.2, A.8.4 |
| RSP-IV-01 | RS.AN-03, PR.PS-04 | IR-4, AU-6, AU-3 | MEASURE 2.8, MANAGE 4.1 | none | none | 10.2, A.6.2.8 |
| RSP-IV-02 | RS.AN-07, RS.AN-06 | IR-4, AU-9, AU-11 | MEASURE 2.8, MANAGE 4.1 | none | none | A.6.2.7, A.6.2.8 |
| RSP-CN-01 | RS.MI-01, RS.MI-02, ID.IM-04 | IR-4, AC-2 | MANAGE 2.4, MANAGE 4.1 | LLM06 | ASI10, ASI03 | A.6.2.6, A.8.4 |
| RSP-CN-02 | PR.DS-11, RC.RP-01 | CP-9, CP-10, CM-2 | MANAGE 2.3, MANAGE 4.1 | none | none | A.4.5, A.6.2.7 |
| RSP-CN-03 | RS.MI-02, RC.RP-02 | IR-4, CP-10, SI-7 | MANAGE 2.3, MANAGE 4.1 | LLM04, LLM08 | ASI06 | 10.2, A.7.4 |
| RSP-CN-04 | RC.RP-05, RC.RP-04 | IR-4, CP-10, CA-7 | MANAGE 2.3, MANAGE 4.1 | none | ASI10, ASI08 | 10.2, A.6.2.6 |
| RSP-BC-01 | GV.OC-04, ID.AM-05, PR.IR-03 | CP-2, CP-3, RA-9 | GOVERN 6.2, MANAGE 2.3 | none | none | 8.1, A.4.5 |
| RSP-BC-02 | ID.IM-02, PR.IR-03 | CP-4, CP-2 | GOVERN 6.2, MANAGE 2.3 | none | none | 8.1, A.6.2.4 |
| RSP-IM-01 | RS.CO-02, GV.OC-03 | IR-6, SR-8 | MANAGE 4.3, GOVERN 4.3 | none | none | A.8.3, A.8.4 |
| RSP-IM-02 | ID.IM-03, ID.IM-02 | IR-4, CA-5 | MANAGE 4.2, MANAGE 4.1 | none | none | 10.1, 10.2 |

### Reading the ISO/IEC 42001 column

ISO/IEC 42001:2023 is the management-system standard for AI. The column gives the clause of the main body (4 through 10) or the Annex A control that an ACTOR control supports. The numbers are references only; the standard's text is not reproduced. An organization certified to 42001 can use the column two ways.

First, to place ACTOR evidence in the AI management system. Most Extends controls land on a clause or Annex A control the organization already operates: Govern on clauses 4 to 6 and 9 and on A.2, A.3, and A.10; Inventory on A.4; the data controls in Harden on A.7; logging on A.6.2.8; incident work on A.8.4 and clause 10.

Second, to see what ACTOR adds. 42001 addresses responsible use (A.9) and responsible design and operation (A.6) at the level of processes and objectives. It has no controls for agent identity, delegated authority, least agency, action risk levels and human approval of agent actions, untrusted content handling, tool and egress enforcement, agent behavior baselines, or halt mechanisms. ACTOR's Delegate and Defend functions, and the agent-specific parts of Monitor, map to A.6.1.3, A.6.2.6, and A.9.2 because those are the nearest homes, not because 42001 states the requirement. For a 42001-certified organization that deploys agents, those are the controls to add to the risk treatment plan under clause 6.1.3.

### ACTOR controls by NIST CSF 2.0 category

Organizations that run a CSF 2.0 program can use this view to place ACTOR controls in their existing profile. Each ACTOR control appears under every CSF subcategory it maps to, so a control with two mappings appears twice. Most of ACTOR lands in Protect, and within it in Identity Management, Authentication, and Access Control (PR.AA) and Data Security (PR.DS), which is where most organizations' existing controls for people and data already live. The AI-specific work concentrates in PR.AA for agents, PR.DS and PR.PS for data and platforms, and DE.CM for monitoring.

| CSF 2.0 category | Subcategory | ACTOR controls |
| --- | --- | --- |
| GV.OC Organizational Context | GV.OC-02 | GVN-CO-02 |
| GV.OC Organizational Context | GV.OC-03 | GVN-CO-01, GVN-CO-02, GVN-CO-03, DEL-AP-04, HRD-DP-03, HRD-DP-04, HRD-PV-02, RSP-IM-01 |
| GV.OC Organizational Context | GV.OC-04 | RSP-BC-01 |
| GV.OV Oversight | GV.OV-01 | GVN-AC-01, GVN-AC-04 |
| GV.OV Oversight | GV.OV-02 | GVN-AC-05 |
| GV.OV Oversight | GV.OV-03 | GVN-AC-04 |
| GV.PO Policy | GV.PO-01 | GVN-PO-01, GVN-PO-02, DEL-LA-03, DEL-AP-01, DEF-OU-03, DEF-OU-05 |
| GV.PO Policy | GV.PO-02 | GVN-PO-03 |
| GV.RM Risk Management Strategy | GV.RM-01 | GVN-RK-04 |
| GV.RM Risk Management Strategy | GV.RM-02 | GVN-RK-04 |
| GV.RM Risk Management Strategy | GV.RM-03 | GVN-AC-03 |
| GV.RR Roles, Responsibilities, and Authorities | GV.RR-01 | GVN-AC-01 |
| GV.RR Roles, Responsibilities, and Authorities | GV.RR-02 | GVN-AC-02, GVN-AC-03 |
| GV.SC Cybersecurity Supply Chain Risk Management | GV.SC-04 | GVN-TP-01 |
| GV.SC Cybersecurity Supply Chain Risk Management | GV.SC-05 | GVN-TP-02, HRD-DP-09 |
| GV.SC Cybersecurity Supply Chain Risk Management | GV.SC-06 | GVN-TP-01, HRD-SC-01, HRD-SC-03, HRD-PV-01 |
| GV.SC Cybersecurity Supply Chain Risk Management | GV.SC-07 | GVN-TP-03, GVN-TP-04 |
| GV.SC Cybersecurity Supply Chain Risk Management | GV.SC-10 | GVN-TP-03 |
| ID.AM Asset Management | ID.AM-01 | GVN-AC-02, GVN-PO-04, INV-AS-01, INV-AG-01 |
| ID.AM Asset Management | ID.AM-02 | GVN-PO-04, INV-AS-01, INV-AS-02, INV-AG-01, INV-AG-02, INV-DF-02 |
| ID.AM Asset Management | ID.AM-03 | INV-DF-01, INV-DF-02 |
| ID.AM Asset Management | ID.AM-04 | INV-AS-02 |
| ID.AM Asset Management | ID.AM-05 | RSP-BC-01 |
| ID.AM Asset Management | ID.AM-07 | INV-DF-01, HRD-DP-01, HRD-DP-08, HRD-PV-02, HRD-PV-04, DEF-PS-02 |
| ID.AM Asset Management | ID.AM-08 | INV-AS-03, DEL-LC-02, HRD-DP-04 |
| ID.IM Improvement | ID.IM-01 | GVN-AC-05 |
| ID.IM Improvement | ID.IM-02 | DEF-IN-03, DEF-TL-06, MTR-DR-02, MTR-DR-03, MTR-TS-02, MTR-TS-03, RSP-PL-02, RSP-BC-02, RSP-IM-02 |
| ID.IM Improvement | ID.IM-03 | RSP-IM-02 |
| ID.IM Improvement | ID.IM-04 | RSP-PL-01, RSP-CN-01 |
| ID.RA Risk Assessment | ID.RA-01 | HRD-PV-05, HRD-MP-02, MTR-VM-01, MTR-TS-03 |
| ID.RA Risk Assessment | ID.RA-02 | MTR-VM-02 |
| ID.RA Risk Assessment | ID.RA-03 | HRD-DV-02, MTR-VM-02 |
| ID.RA Risk Assessment | ID.RA-04 | GVN-RK-01 |
| ID.RA Risk Assessment | ID.RA-05 | GVN-RK-01, GVN-RK-02, HRD-DP-03 |
| ID.RA Risk Assessment | ID.RA-07 | GVN-RK-02, GVN-RK-03, HRD-CF-05, MTR-DR-01, MTR-DR-02 |
| ID.RA Risk Assessment | ID.RA-08 | MTR-TS-01 |
| PR.AA Identity Management, Authentication, and Access Control | PR.AA-01 | GVN-PO-02, INV-SH-02, DEL-ID-01, DEL-ID-02, DEL-ID-05, DEL-DG-01, DEL-LA-02, DEL-LC-02, HRD-CF-02, MTR-LG-04 |
| PR.AA Identity Management, Authentication, and Access Control | PR.AA-02 | DEL-ID-05 |
| PR.AA Identity Management, Authentication, and Access Control | PR.AA-03 | DEL-ID-01, DEL-DG-03, DEL-DG-05, DEL-AP-02, DEL-AP-05, HRD-CF-04, HRD-DV-05, DEF-TL-04 |
| PR.AA Identity Management, Authentication, and Access Control | PR.AA-05 | INV-SH-02, DEL-ID-03, DEL-DG-02, DEL-DG-03, DEL-DG-04, DEL-DG-05, DEL-LA-01, DEL-LA-02, DEL-LA-03, DEL-LA-05, DEL-AP-01, DEL-AP-02, DEL-AP-03, DEL-AP-05, DEL-LC-01, HRD-CF-02, HRD-DP-01, HRD-DP-02, HRD-DP-05, HRD-DP-07, HRD-DP-08, HRD-DP-09, HRD-DP-10, HRD-MP-01, HRD-DV-04, HRD-DV-05, DEF-IN-01, DEF-OU-04, DEF-TL-03, DEF-TL-05, DEF-TL-07, DEF-PS-01, DEF-PS-03, MTR-LG-05 |
| PR.AT Awareness and Training | PR.AT-01 | GVN-PO-01, GVN-WF-01 |
| PR.AT Awareness and Training | PR.AT-02 | GVN-WF-02 |
| PR.DS Data Security | PR.DS-01 | HRD-DP-08, HRD-PV-03, HRD-PV-04, HRD-PV-05, HRD-MP-01, HRD-MP-02, DEF-PS-01, DEF-PS-02, DEF-PS-03, DEF-PS-04, MTR-LG-02, MTR-LG-06, MTR-DR-04 |
| PR.DS Data Security | PR.DS-02 | HRD-DP-06, DEF-OU-02 |
| PR.DS Data Security | PR.DS-10 | HRD-DP-10 |
| PR.DS Data Security | PR.DS-11 | RSP-CN-02 |
| PR.IR Technology Infrastructure Resilience | PR.IR-01 | DEL-ID-04, HRD-CF-04, HRD-DP-07, DEF-OU-04, DEF-TL-01, DEF-TL-05 |
| PR.IR Technology Infrastructure Resilience | PR.IR-03 | RSP-BC-01, RSP-BC-02 |
| PR.IR Technology Infrastructure Resilience | PR.IR-04 | DEF-TL-02, DEF-TL-04 |
| PR.PS Platform Security | PR.PS-01 | DEL-ID-03, HRD-CF-01, HRD-CF-03, HRD-CF-05, HRD-CF-06, HRD-SC-02, HRD-DV-01, DEF-IN-01, DEF-IN-02, DEF-OU-03, DEF-OU-04, DEF-TL-02, DEF-TL-03, DEF-TL-05, DEF-TL-06, MTR-DR-03 |
| PR.PS Platform Security | PR.PS-02 | HRD-SC-02, HRD-SC-03, HRD-SC-04, MTR-DR-01, MTR-VM-01 |
| PR.PS Platform Security | PR.PS-04 | GVN-CO-03, DEL-DG-01, HRD-CF-02, MTR-LG-01, MTR-LG-02, MTR-LG-03, MTR-LG-04, MTR-LG-05, MTR-LG-06, RSP-IV-01 |
| PR.PS Platform Security | PR.PS-05 | DEL-DG-04, DEL-LA-04, HRD-CF-06, HRD-SC-01, HRD-DV-03 |
| PR.PS Platform Security | PR.PS-06 | HRD-PV-03, HRD-DV-02, HRD-DV-03, HRD-DV-04, DEF-IN-02, DEF-OU-01, MTR-TS-02 |
| DE.AE Adverse Event Analysis | DE.AE-02 | DEF-PS-04, MTR-BH-01, MTR-BH-04 |
| DE.AE Adverse Event Analysis | DE.AE-03 | MTR-LG-03 |
| DE.AE Adverse Event Analysis | DE.AE-06 | MTR-BH-03 |
| DE.AE Adverse Event Analysis | DE.AE-08 | RSP-PL-01 |
| DE.CM Continuous Monitoring | DE.CM-01 | INV-SH-01, HRD-DP-06 |
| DE.CM Continuous Monitoring | DE.CM-03 | DEL-AP-03, MTR-BH-02 |
| DE.CM Continuous Monitoring | DE.CM-09 | INV-SH-01, DEL-LA-04, HRD-CF-03, HRD-SC-04, DEF-IN-03, DEF-OU-02, DEF-OU-05, DEF-TL-04, MTR-LG-01, MTR-BH-01, MTR-BH-02, MTR-BH-04, MTR-DR-04 |
| RS.AN Incident Analysis | RS.AN-03 | RSP-IV-01 |
| RS.AN Incident Analysis | RS.AN-06 | RSP-IV-02 |
| RS.AN Incident Analysis | RS.AN-07 | RSP-IV-02 |
| RS.CO Incident Response Reporting and Communication | RS.CO-02 | RSP-IM-01 |
| RS.MA Incident Management | RS.MA-02 | MTR-BH-03, MTR-TS-01 |
| RS.MA Incident Management | RS.MA-03 | RSP-PL-01 |
| RS.MI Incident Mitigation | RS.MI-01 | DEF-TL-06, RSP-CN-01 |
| RS.MI Incident Mitigation | RS.MI-02 | RSP-CN-01, RSP-CN-03 |
| RC.RP Incident Recovery Plan Execution | RC.RP-01 | RSP-CN-02 |
| RC.RP Incident Recovery Plan Execution | RC.RP-02 | RSP-CN-03 |
| RC.RP Incident Recovery Plan Execution | RC.RP-04 | RSP-CN-04 |
| RC.RP Incident Recovery Plan Execution | RC.RP-05 | RSP-CN-04 |

### NIST design tenets for agent identity

In October 2026, NIST published ten design tenets for agent identity, authentication, and authorization on its Cybersecurity Insights blog, as part of the NCCoE Software and AI Agent Identity and Authorization project. The tenets are an initial vision, not a standard. The table shows the ACTOR controls that address each one. Mappings are informative. Consumer-facing provisions, such as pseudonymous agent transactions, are outside ACTOR's scope.

| NIST tenet | ACTOR controls |
| --- | --- |
| 01 Distinct agent identification | DEL-ID-01, DEL-ID-02, DEL-ID-05, INV-AG-01, DEL-LC-01, DEL-LC-02 |
| 02 Agent linking, delegation, and attenuation | DEL-DG-01, DEL-DG-02, DEL-DG-03, DEL-DG-05, MTR-LG-04 |
| 03 Least and zero standing privilege | DEL-DG-02, DEL-LA-01, DEL-LA-02, DEL-LA-05 |
| 04 Short-lived, dynamic, and revocable authorization | DEL-ID-02, DEL-LA-05, DEF-TL-03, DEF-TL-06, RSP-CN-01 |
| 05 Human-in-the-loop triggers | DEL-AP-01, DEL-AP-02, DEL-AP-03, DEL-AP-05, DEL-LA-03 |
| 06 Mandates and constraints | DEL-DG-05, DEL-AP-02 |
| 07 Architectural separation of policy from reasoning | DEF-TL-03, DEF-TL-07, DEF-IN-01, DEF-IN-02, DEL-LA-02 |
| 08 Deterministic access decisions | DEF-TL-07, DEF-TL-03 |
| 09 Continuous monitoring | MTR-LG-01, MTR-LG-03, MTR-BH-01, MTR-BH-02, MTR-BH-03 |
| 10 Immutable evidence | MTR-LG-01, MTR-LG-05 |

DEL-AP-02 goes beyond tenet 05: the approval must come through a channel the agent cannot control or read, bound to the exact action, so the agent cannot produce the human's approval itself.

Planned for v0.2: mappings to the NIST Cyber AI Profile (IR 8596), NIST COSAiS overlays, the CSA AI Controls Matrix, MITRE ATLAS, the ISACA AAISM job practice, the EU AI Act, NIST's key practices for AI incident readiness and response, the OWASP Agent Control Standard (ACS), the SANS Critical AI Security Guidelines, the SANS AI Security Maturity Model, and the AI Defense Matrix. The Delegate function will continue to be aligned with the NIST NCCoE Software and AI Agent Identity and Authorization project as it matures.
