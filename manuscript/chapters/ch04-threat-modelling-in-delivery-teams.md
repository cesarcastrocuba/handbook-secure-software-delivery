← [3. Security Requirements and Abuse Cases](ch03-security-requirements-and-abuse-cases.md) · [Contents](../../README.md) · [5. Secure Coding Practices](ch05-secure-coding-practices.md) →

<a id="sec-threat-modelling-delivery"></a>

# 4. Threat Modelling in Delivery Teams

Threat modelling is the practice of asking, before and while building something, what can go wrong with its security and what to do about it. Done well, it is the cheapest way to find design flaws, because it happens before code exists. Done badly, it becomes a long workshop that produces a diagram nobody updates and a list of threats nobody tracks. In organizations that deliver daily, the unit of change is not a system but a pull request, and a threat model of the whole system written once a year cannot keep up. This chapter adapts threat modelling to delivery teams: lightweight and continuous, using the right technique for the question, stored as code next to the software, applied to APIs, events and AI features, and scaled and measured across many teams.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Threat models exist for a few systems, are written by security specialists and are rarely updated.
> - Design flaws are found by penetration tests or incidents rather than before building.
> - Teams do not know when a change needs a threat model or how deep it should go.
> - Threat models are documents disconnected from the backlog and the code.
> - New kinds of features, such as event-driven integrations or AI assistants, are built without a model of their threats.

> [!TIP]
>
> ### Key Takeaway
>
> Model threats of changes, not only of systems: keep a living model per service next to its code, use a short structured conversation for most changes and a deeper technique for high-risk ones, turn every accepted mitigation into a backlog item with a test, and measure coverage and outcomes rather than the number of diagrams.

<a id="sec-lightweight-threat-modelling"></a>

## 4.1 Lightweight and Continuous Threat Modelling

The classic threat model is a substantial document produced at design time. Delivery teams need something smaller and more frequent. This section describes the four questions at the heart of every technique and how to apply them continuously. <a href="#fig-4-1">Figure 4.1</a> shows the four questions applied to a change, starting from the living model.



<a id="fig-4-1"></a>

![The four questions applied to a change, starting from the living model](../../assets/diagrams/rendered/ch04-change-model-loop.png)

*Figure 4.1: The four questions applied to a change, starting from the living model*



<a id="sec_4_1_1"></a>

### 4.1.1 The Four Questions

**Definition.** Threat modelling can be summarized in four questions, popularized by Adam Shostack and adopted by the Threat Modeling Manifesto: What are we working on? What can go wrong? What are we going to do about it? Did we do a good enough job?

**Purpose.** The questions give every threat modelling activity, from a five-minute discussion to a multi-day workshop, the same structure.

**What it includes.** A model of the system or change (a diagram, a description or code); a list of things that can go wrong, found with a technique or by experience; decisions on each (mitigate, eliminate, transfer or accept); and a review of whether the analysis and the response were adequate.

**Why it is needed.** Teams that believe threat modelling requires a specific tool, notation or expert often do not start. The questions show that any team can do it at some depth.

The fourth question is the most often skipped. It asks the team to check its work: did the model cover the parts that changed, did the techniques find the kind of threats that matter for this system, and were the decisions carried out? A short retrospective on the threat model, ideally when the change ships, catches models that were done for form’s sake.

<a id="sec_4_1_2"></a>

### 4.1.2 Threat Modelling a Change

**Definition.** Change-level threat modelling examines how a specific change, such as a new feature, a new integration or a refactoring, alters the system’s security, rather than re-analysing the whole system.

**Purpose.** It matches the cadence of delivery, so that design security keeps up with the code.

**What it includes.** The part of the system the change touches; new or changed data flows, trust boundaries, entry points and data; the threats introduced or removed; and the mitigations needed.

**Why it is needed.** A team that changes its system 20 times a month cannot redo a system threat model each time. Most changes affect only a small part of the system’s security.

Change-level modelling needs a system-level baseline to refer to, otherwise each change is analysed in isolation and cumulative effects are missed. The two levels complement each other: the system model says what is there, the change model says what is different. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-threat-modelling-scale) covers threat modelling at system-of-systems scale, across many systems and trust domains; this chapter works at the level of one team’s service and its changes.

<a id="sec_4_1_3"></a>

### 4.1.3 Triggers and Thresholds

**Definition.** A threat modelling trigger is a property of a change that requires a threat model, and a threshold decides how deep the model should be.

**Purpose.** Triggers and thresholds make threat modelling predictable and proportionate, instead of depending on someone remembering to ask.

**What it includes.** Typical triggers: a new external entry point or integration; a change to authentication, authorization or session handling; new categories of data, especially personal or payment data; new trust boundaries, such as a new third party or a new cloud account; use of a new technology or AI model; and changes to tier 1 functions. Thresholds map triggers and risk tiers to depth: a checklist conversation, a team session or a facilitated workshop.

**Why it is needed.** Without triggers, threat modelling happens when the team has time, which is rarely. Without thresholds, every model is either too shallow or too heavy.

Triggers can be part of the story template (“does this change add an entry point, data type or integration?”) and partly automated: a pipeline can detect new routes, new outbound calls or new data classifications and ask the team whether a threat model was done.

A trigger list works best when it is short enough to remember and concrete enough to check in a pull request template. The reference retailer used five questions: does the change add or change an authentication or authorization path, a trust boundary, a new external dependency, a new store of personal or payment data, or a feature that spends money or moves stock? A yes to any question meant a change model before the design was approved. Teams were free to model other changes, and many did once sessions became short.

<a id="sec_4_1_4"></a>

### 4.1.4 The Living Threat Model

**Definition.** A living threat model is a system-level model that is updated whenever a change alters what it describes, and that is stored and versioned with the system.

**Purpose.** It keeps a current picture of the system’s threats, which every change model can refer to.

**What it includes.** A data flow diagram or equivalent, the list of threats with their status and mitigations, the assumptions made, and links to the backlog items and tests that implement mitigations.

**Why it is needed.** A threat model written two years ago describes a system that no longer exists. Teams lose trust in it and stop consulting it.

The most effective way to keep a model alive is to make updating it part of the definition of done for changes that meet a trigger, and to keep it in the same repository as the code, where it is reviewed in the same pull request. <a href="#sec-threat-modelling-as-code">Section 4.3</a> describes how threat models as code make this practical.

<a id="sec_4_1_5"></a>

### 4.1.5 Who Takes Part

**Definition.** Threat modelling participants are the people whose knowledge is needed to answer the four questions for a given change.

**Purpose.** The right participants find more relevant threats in less time.

**What it includes.** The engineers who will build the change (who know how it works); the product owner (who knows what it is for and what would harm the business); the security champion (who knows common threats and the organization’s standards); and, for high-risk changes, a product security specialist, a fraud or privacy expert, or an architect from a dependent team.

**Why it is needed.** Models written by security specialists alone miss how the system really works; models written by engineers alone miss attacker techniques and business abuse.

Facilitation matters more than expertise. A champion who can run a 30-minute session with a clear structure, keep the discussion on the change and record decisions produces better results than an expert who lectures. Many organizations train champions specifically in facilitation.

**Example.** The reference retailer’s checkout teams adopted change-level threat modelling with three depths. Changes that met no trigger needed none. Changes that met a trigger in a tier 2 service needed a 15- to 30-minute team session led by the champion, recorded in the pull request. Tier 1 changes that met a trigger, such as changes to refund logic, needed a session with a product security specialist. In the first quarter, 64 changes met a trigger, of which 11 were tier 1; the sessions produced 93 accepted mitigations, all tracked as backlog items.

> [!WARNING]
>
> ### Common Pitfall
>
> The annual threat model. Each system has one threat model, written once by a specialist, filed in a document library and never updated. Changes accumulate until the model describes a different system. Keep a living model per service next to its code and model each significant change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the unit of threat modelling.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | System, periodically | Stable systems; few changes | Complete picture; quickly out of date |
> | Change, triggered | Frequent delivery; living system model exists | Keeps pace with delivery; needs triggers and discipline |
> | Both: living system model plus change models | Tier 1 and 2 services | Current and complete; most effort |

<a id="sec-threat-modelling-techniques"></a>

## 4.2 Techniques and When to Use Them

The question “what can go wrong?” can be answered with many techniques. Each finds some kinds of threats well and others poorly. This section compares the main techniques and helps teams choose. <a href="#fig-4-2">Figure 4.2</a> illustrates choosing a technique by the main concern of the change.



<a id="fig-4-2"></a>

![Choosing a technique by the main concern of the change](../../assets/diagrams/rendered/ch04-technique-choice.png)

*Figure 4.2: Choosing a technique by the main concern of the change*



<a id="sec_4_2_1"></a>

### 4.2.1 STRIDE

**Definition.** STRIDE is a mnemonic for six categories of threats: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service and Elevation of privilege. It is usually applied to each element and data flow of a data flow diagram.

**Purpose.** It gives a systematic prompt for technical threats, so that common categories are not forgotten.

**What it includes.** For each element: which STRIDE categories apply (for example, processes are subject to all six, data stores mainly to tampering, information disclosure and denial of service), the specific threats in each category, and the mitigations. Each category corresponds to a security property: authentication, integrity, non-repudiation, confidentiality, availability and authorization.

Each STRIDE category violates one security property, as the table summarizes with retail examples.

<a id="tbl-4-1"></a>



Table 4.1: STRIDE categories, the property each violates and retail examples

| Category | Property violated | Retail example |
|:---|:---|:---|
| Spoofing | Authentication | A bot signs in with a customer’s leaked password |
| Tampering | Integrity | A price is changed in a request to the basket service |
| Repudiation | Non-repudiation | An employee denies issuing a manual refund |
| Information disclosure | Confidentiality | An order API returns another customer’s address |
| Denial of service | Availability | Checkout is flooded during a promotion |
| Elevation of privilege | Authorization | A store user reaches head-office administration functions |



**Why it is needed.** It is easy to learn, works with any diagram and finds a broad range of technical threats.

STRIDE’s weakness is that it produces generic threats unless the participants know the system well, and it does not prompt for business logic abuse or privacy harms. It works best combined with abuse cases (<a href="ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">Chapter 3</a>) and, where personal data is involved, with a privacy technique such as <span data-source="linddun">LINDDUN</span>.

<a id="sec_4_2_2"></a>

### 4.2.2 Attack Trees and Kill Chains

**Definition.** An attack tree represents an attacker’s goal as the root and the ways to achieve it as branches, refined into sub-goals and steps. A kill chain represents an attack as a sequence of stages, from reconnaissance to action on objectives.

**Purpose.** They analyse how a specific, important goal could be reached, which helps to find the cheapest attack path and the best place to break it.

**What it includes.** For attack trees: the goal (such as “obtain a refund without returning goods”), AND and OR branches, and attributes on leaves such as cost, skill or detectability. For kill chains: the stages and, for each, the controls that prevent or detect it.

Attack trees and kill chains look at the same attacker from different angles, as the table compares.

<a id="tbl-4-2"></a>



Table 4.2: Attack trees and kill chains compared

| Aspect | Attack tree | Kill chain |
|:---|:---|:---|
| Starts from | The attacker’s goal | The stages of an intrusion |
| Structure | AND and OR branches down to concrete steps | A sequence of stages |
| Attributes | Cost, skill or detectability on each leaf | Controls that prevent or detect each stage |
| Best for | Business logic and fraud goals, such as a refund without returning goods | Multi-stage technical attacks |



**Why it is needed.** Element-by-element techniques may list many threats without showing which combinations lead to serious harm.

Attack trees are particularly useful for fraud and business logic, where the goal is clear and the paths are many. They are also reusable: a tree for “take over a customer account” serves every team that touches authentication, recovery or profile data.

Attack trees are most useful when the same attacker goal recurs across many changes. A tree for account takeover, kept in the threat library and reviewed every quarter by the identity team and fraud analysts, let any team check a new sign-in or recovery feature against known paths in minutes instead of rebuilding the analysis. The tree also gave fraud and security teams a shared vocabulary, so a branch added after an incident reached every later model.

<a id="sec_4_2_3"></a>

### 4.2.3 Abuse Cases and Business Logic Threats

**Definition.** Abuse-case-driven threat modelling starts from the business function and asks how attackers and careless users could misuse it, as described in <a href="ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">Chapter 3</a>.

**Purpose.** It finds the threats that matter most in commercial applications and that technical techniques miss.

**What it includes.** Attacker personas, the feature’s business rules and invariants, and the question “what would someone gain by breaking this rule, and how could they?”.

**Why it is needed.** Flaws such as stacking discounts, refunding more than was paid or buying limited stock with bots are business logic flaws that no STRIDE category names directly.

In practice, delivery teams often combine abuse cases for the business function with a quick STRIDE pass over the data flows. The combination takes little more time than either alone and covers both business and technical threats.

<a id="sec_4_2_4"></a>

### 4.2.4 Privacy Threat Modelling with LINDDUN

**Definition.** <span data-source="linddun">LINDDUN</span> is a privacy threat modelling framework whose categories are Linking, Identifying, Non-repudiation, Detecting, Data disclosure, Unawareness and unintervenability, and Non-compliance.

**Purpose.** It finds threats to individuals’ privacy, which security techniques may consider acceptable or not notice.

**What it includes.** Like STRIDE, it is applied to a data flow diagram, with threat trees per category and a catalogue of mitigation strategies, from minimization to transparency and user control.

**Why it is needed.** A system can be secure against attackers and still harm privacy, for example by linking data sets in ways customers do not expect.

The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-privacy-threat-modelling) uses LINDDUN in the same session as STRIDE for privacy engineering; delivery teams can do the same for changes that touch personal data, using the same data flow diagram. The privacy questions often lead to the simplest mitigation of all: not collecting the data.

<a id="sec_4_2_5"></a>

### 4.2.5 Choosing a Technique

**Definition.** Technique selection matches the threat modelling technique to the kind of change and the threats most likely to matter.

**Purpose.** It uses limited time on the technique most likely to find relevant threats.

**What it includes.** A short guide per change type, maintained by the product security team.

**Why it is needed.** Teams that use one technique for everything find the same kinds of threats every time and miss others.

<a id="tbl-4-3"></a>



Table 4.3: Threat modelling technique per type of change

| Change type | Primary technique | Add when relevant |
|:---|:---|:---|
| New service or integration | STRIDE on a data flow diagram | Attack tree for high-value goals |
| Business feature (pricing, refunds, promotions) | Abuse cases with personas | Attack tree for fraud goals |
| Change involving personal data | <span data-source="linddun">LINDDUN</span> with STRIDE | Data minimization review |
| Authentication or session change | Reusable account takeover attack tree | STRIDE on new flows |
| AI feature or agent | AI-specific threat catalogue (<a href="#sec-modelling-apis-events-ai">Section 4.4</a>) | Abuse cases for tool use |



**Example.** The reference retailer’s payments team used three techniques when it introduced refunds to alternative payment methods. A STRIDE pass on the new flows with the payment provider found the need to verify webhook signatures and to log refund decisions. Abuse cases found that refunds could be routed to a different payment method than the original. A reusable attack tree for “obtain money without returning goods” showed that combining a partial return with a price adjustment could exceed the paid amount, which led to an invariant checked on every refund.

> [!WARNING]
>
> ### Common Pitfall
>
> STRIDE for everything. Every model is a STRIDE table with the same generic threats, and business logic abuse is never considered. The models look complete and miss the flaws attackers use. Choose the technique by change type, and combine abuse cases with STRIDE for business features.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of threat analysis for a change.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Checklist conversation (15 minutes) | Tier 2 change meeting one trigger | Fast; finds common threats only |
> | Team session with one or two techniques (1 hour) | Tier 1 change or several triggers | Good coverage; needs a facilitator |
> | Facilitated workshop with specialists (half day or more) | New tier 1 system or major redesign | Deep and cross-team; expensive and slow |

<a id="sec-threat-modelling-as-code"></a>

## 4.3 Threat Modelling as Code

If a threat model is a document, it ages like a document. If it is code, it can be reviewed, versioned, tested and generated alongside the system it describes. This section covers the approaches and their limits. <a href="#fig-4-3">Figure 4.3</a> shows a threat model as code, from model file to tests.



<a id="fig-4-3"></a>

![A threat model as code, from model file to tests](../../assets/diagrams/rendered/ch04-model-as-code.png)

*Figure 4.3: A threat model as code, from model file to tests*



<a id="sec_4_3_1"></a>

### 4.3.1 Models as Code and Models from Code

**Definition.** Threat modelling as code describes a system’s elements, flows and threats in a machine-readable format stored in the repository. Models from code derive parts of the model, such as components and flows, automatically from source code, infrastructure definitions or runtime data.

**Purpose.** Both approaches keep the model close to the system and make updates part of normal engineering work.

**What it includes.** Formats such as a YAML or JSON description of elements and flows, or a model in a general-purpose language using a library; generators that produce diagrams and threat lists; and extractors that read infrastructure as code, API specifications or service mesh configuration to propose elements and flows. Open-source tools such as OWASP pytm and OWASP Threat Dragon are examples of each style.

**Why it is needed.** Models stored as diagrams in drawing tools are not reviewed with code changes and drift quickly.

Models from code are attractive but partial: they see components and connections, not intent, trust assumptions or business rules. The best results come from combining a generated skeleton with human-written threats and decisions.

<a id="sec_4_3_2"></a>

### 4.3.2 Storing Models with the Code

**Definition.** Co-location stores the threat model in the same repository as the service it describes, usually in a dedicated folder, and versions it with the code.

**Purpose.** It makes the model reviewable in pull requests and keeps its history aligned with the system’s history.

**What it includes.** The model file or files, generated diagrams, a list of threats with identifiers and status, and links from threats to backlog items and tests.

**Why it is needed.** A model in a separate system is updated by a separate process, which in practice means rarely.

Co-location also lets the pipeline check simple properties: that every threat marked “mitigated” links to an existing test, that the model was modified when a pull request added a new route, or that every threat has an owner. These checks do not make a model good, but they keep it honest.

<a id="sec_4_3_3"></a>

### 4.3.3 Generating Diagrams and Threat Lists

**Definition.** Generation produces diagrams, threat lists and reports from the model’s source, so that humans never edit the outputs directly.

**Purpose.** It removes the duplicate maintenance of a diagram and a threat table that disagree.

**What it includes.** A data flow diagram rendered from the model; a threat list derived from rules (for example, “every flow crossing a trust boundary without authentication raises a spoofing threat”); and a report for reviewers and auditors.

**Why it is needed.** When the diagram and the threat list are maintained by hand separately, one of them is always out of date.

Rule-based threat generation is a starting point. It produces many generic threats; the team’s work is to keep the relevant ones, discard the rest with a reason and add the threats only humans see, such as abuse of business rules.

<a id="sec_4_3_4"></a>

### 4.3.4 Linking Threats to Backlog Items and Tests

**Definition.** Traceability links each threat in the model to the decision taken on it, the backlog item that implements the mitigation and the test that verifies it.

**Purpose.** It shows that the threat model changed the software, and lets anyone check the status of a mitigation.

**What it includes.** Stable threat identifiers; references from backlog items and tests to those identifiers; and a status that is derived from the linked items (open, in progress, mitigated, accepted).

**Why it is needed.** Threat models whose mitigations are not tracked produce a false sense of security: the threats are listed but nothing was done.

A lightweight convention is enough: a tag such as “TM-checkout-014” in the backlog item and in the test name. A script can then report threats without linked tests, which is the most useful single measure of whether threat models lead to action.

Linking is what turns a model from documentation into a control. When each threat carries the identifier of the backlog item that mitigates it and the test that proves the mitigation, a pipeline can report threats with no linked item, items closed without a test, and tests that were deleted while the threat stayed open. These reports are cheap to produce and show reviewers where a model has gone stale long before an audit or an incident does.

<a id="sec_4_3_5"></a>

### 4.3.5 Limits of Automation

**Definition.** The limits of automation are the parts of threat modelling that tools cannot do: judging which threats matter, understanding business intent and imagining new attacks.

**Purpose.** Recognizing them prevents organizations from replacing thinking with tooling.

**What it includes.** Tools can draw, list, generate and check consistency; they cannot know that a “discount” field must never be negative, that a partner is less trusted than an internal service, or that a new feature creates a fraud opportunity.

**Why it is needed.** Fully automated threat models produce long lists of generic threats that teams learn to ignore.

Generative AI assistants can help draft a model from a design description or code and suggest threats from catalogues. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-threat-modelling-scale) reports such drafts halving the time to produce tier 2 models, while about one draft in five was flagged by reviewers for errors. The human review step remains the essential one.

**Example.** The reference retailer’s order team moved its threat model from a drawing tool into its repository as a YAML description, with a diagram generated in the pipeline. Each pull request that added a route or an outbound call had to touch the model or state why not, checked by a pipeline rule. Threats carried identifiers, and a weekly report listed accepted mitigations without a linked test. The number of such mitigations fell from 17 to 3 within two months, as the team wrote the missing tests.

> [!WARNING]
>
> ### Common Pitfall
>
> Generated threat lists accepted wholesale. A tool generates 200 threats from the model, and the team marks them all “mitigated by platform” to make the report green. The model looks complete and changes nothing. Treat generated threats as prompts: keep the relevant ones, discard the rest with a reason and add the ones only people see.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how threat models are stored and maintained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Documents or diagrams in a shared tool | Few models; specialists maintain them | Easy to start; drift from the system |
> | Model as code in the repository | Teams own their models; pipeline exists | Reviewed with code; needs format and conventions |
> | Generated skeleton plus human threats | Large estate with infrastructure as code | Current structure; generic threats to filter |

<a id="sec-modelling-apis-events-ai"></a>

## 4.4 Modelling APIs, Events and AI Features

Modern systems are made of APIs, asynchronous events and, increasingly, AI components. Each brings threats that classic web application models underweight. This section gives specific prompts for each. <a href="#fig-4-4">Figure 4.4</a> shows threat prompts for APIs, events, AI features and third parties in a reusable library.



<a id="fig-4-4"></a>

![Threat prompts for APIs, events, AI features and third parties in a reusable library](../../assets/diagrams/rendered/ch04-threat-prompts.png)

*Figure 4.4: Threat prompts for APIs, events, AI features and third parties in a reusable library*



<a id="sec_4_4_1"></a>

### 4.4.1 Threats to APIs

**Definition.** API threat modelling examines the threats to an application programming interface, including abuse by clients that use it exactly as designed but not as intended.

**Purpose.** It addresses the most common attack surface of modern applications.

**What it includes.** Prompts based on the <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span> (2023): broken object-level authorization; broken authentication; broken object property-level authorization; unrestricted resource consumption; broken function-level authorization; unrestricted access to sensitive business flows; server-side request forgery; security misconfiguration; improper inventory management; and unsafe consumption of third-party APIs.

**Why it is needed.** Many APIs are designed for one official client and assume that client’s behaviour. Attackers use other clients.

For each endpoint, the most useful questions are: who may call it, on whose data, how often, in which order, and what happens if any of those assumptions is violated. The answers become authorization rules, rate limits, sequence checks and tests. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch17-application-and-api-security.md#sec-api-security-architecture) designs the API gateway and inventory; teams still own object-level authorization in their services.

<a id="sec_4_4_2"></a>

### 4.4.2 Threats to Events and Messaging

**Definition.** Event threat modelling examines threats to asynchronous communication: producers, brokers, topics, consumers and the events themselves.

**Purpose.** It covers flows that are often invisible in request-response diagrams and frequently under-protected.

**What it includes.** Spoofed producers publishing to a topic; consumers reading events they should not see; tampering with events in transit or at rest; replay and duplication; poison messages that crash consumers; sensitive data in event payloads that spreads to many consumers; and webhooks from external parties without signature verification.

**Why it is needed.** Events are often treated as internal and trusted, although they may cross teams, accounts and even organizations.

Two design choices matter most. First, whether events carry full data (“fat events”) or only identifiers that consumers use to fetch details with their own authorization (“thin events”): thin events limit the spread of sensitive data. Second, whether consumers are idempotent, so that replays do no harm. Both should be explicit decisions in the threat model.

<a id="sec_4_4_3"></a>

### 4.4.3 Threats to AI Features

**Definition.** AI feature threat modelling examines the threats introduced by a component that uses a machine learning model, especially a large language model, to produce output or take actions.

**Purpose.** It covers threats that traditional techniques do not name, because the component’s behaviour depends on its inputs in ways no specification fully describes.

**What it includes.** Prompts based on the <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> 2026: prompt injection, direct and indirect; sensitive information disclosure; excessive agency; supply chain risks of models and data; data and model poisoning; unbounded consumption; misinformation; hidden context exposure, which covers system prompts and everything else placed in the model’s context; vector and embedding weaknesses; and improper output handling. For features that plan and call tools, prompts from the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span> 2026, such as goal hijack, tool misuse and memory poisoning. <span data-source="mitre-atlas-adversarial-threat">MITRE ATLAS</span> provides a complementary catalogue of adversary techniques against AI systems.

**Why it is needed.** An AI feature that reads untrusted content and can call tools turns any text it reads into a possible instruction to act.

The central question for an AI feature is: what can it do, on whose behalf, if its instructions are replaced by an attacker’s? The answer drives mitigations such as limiting tools, delegating the user’s permissions rather than a service’s, separating components that read untrusted content from those that act, and keeping a human in the loop for consequential actions. <a href="ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">Chapter 10</a> covers AI in development; the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) designs the AI platform and tool gateway.

Features that call a large language model add threats that STRIDE alone describes poorly: instructions hidden in retrieved content, outputs that trigger tool calls with the feature’s permissions, and leakage of data from prompts or context. The retailer added these to its threat library as a separate group, with mitigations such as limiting tool permissions to the customer’s own data, treating model output as untrusted input, and logging prompts and tool calls for the detection team.

<a id="sec_4_4_4"></a>

### 4.4.4 Threats at Third-Party Boundaries

**Definition.** Third-party boundary modelling examines threats where the system depends on or exposes data to an external party: payment providers, marketplaces, SaaS services, scripts loaded in the browser and open-source components.

**Purpose.** It makes explicit what the system trusts each party to do and what happens if that trust is broken.

**What it includes.** The data sent and received; authentication in both directions; the validation of what the third party returns; failure modes when it is unavailable or compromised; and the contractual assumptions behind the design.

**Why it is needed.** Many breaches start at a third party: a compromised script, a supplier account or a partner API returning manipulated data.

A useful prompt is “assume this party is compromised: what can it do to us?”. For a payment provider, the answer might be “send forged payment confirmations”, which leads to confirming status through the provider’s API rather than trusting a webhook alone.

<a id="sec_4_4_5"></a>

### 4.4.5 Reusable Threat Libraries

**Definition.** A threat library is a curated collection of threats, attack trees and mitigations for recurring patterns in the organization, such as “public API”, “event consumer”, “payment integration” or “AI assistant with tools”.

**Purpose.** It lets teams start from what others have learned instead of a blank page.

**What it includes.** For each pattern: typical threats, standard mitigations (often provided by the platform), tests that verify them, and references to past incidents.

**Why it is needed.** Teams repeatedly rediscover the same threats. A library spreads knowledge and makes models more consistent.

Libraries should be maintained by the product security team with contributions from champions, and updated after incidents and penetration tests. A library that is not updated becomes another generic checklist.

**Example.** When the reference retailer’s customer service team added a generative AI feature that summarized a customer’s recent orders for agents, the team used the threat library entry for “AI assistant reading untrusted content”. The model found that order notes written by customers were passed to the model and could contain instructions. Because the feature had no tools and its output was shown only to agents, the team accepted the residual risk of misleading summaries, added a visible marker that summaries were generated, and confirmed that the summarizer’s service identity could read only the orders of the customer in the current case.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the internal. Events, internal APIs and AI components are modelled as trusted because they are “inside”. An attacker who reaches one producer, partner or document can then act everywhere. Model every flow that crosses a team, account or organization boundary, and assume each party could be compromised.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what an event carries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full data (fat events) | Few consumers; low sensitivity; high performance needs | Simple consumers; sensitive data spreads widely |
> | Identifiers only (thin events) | Sensitive data; many consumers | Data stays behind authorization; extra calls |
> | Mixed: non-sensitive fields plus identifiers | Most domains | Balanced; needs field-level classification |

<a id="sec-scaling-threat-modelling"></a>

## 4.5 Scaling and Measuring Threat Modelling

A threat modelling practice that works for one motivated team must also work for fifty. This section covers how to scale the practice and how to know whether it works.

<a id="sec_4_5_1"></a>

### 4.5.1 Training and Facilitation

**Definition.** Threat modelling enablement is the training, materials and support that let delivery teams model threats without a specialist present.

**Purpose.** It removes the dependency on scarce specialists for most models.

**What it includes.** Short training for all engineers on the four questions and one technique; deeper facilitation training for champions; templates and examples from the organization’s own systems; card games and exercises such as Elevation of Privilege; and office hours with specialists.

**Why it is needed.** Specialists can facilitate only a few models a week. Teams that can model on their own can do so for every triggered change.

Training is most effective when it ends with the team modelling a real change of its own. The model produced is useful immediately, and the team leaves with a habit rather than a certificate.

<a id="sec_4_5_2"></a>

### 4.5.2 Review and Quality Assurance

**Definition.** Threat model review checks a sample of models for quality: whether the model matches the system, whether relevant threats were found and whether decisions were carried out.

**Purpose.** It keeps quality up as the practice scales and finds where teams need help.

**What it includes.** Review of all tier 1 models by a specialist; sampling of tier 2 models; a short rubric (scope correct, data flows complete, relevant techniques used, decisions recorded, mitigations linked to tests); and feedback to the team and its champion.

**Why it is needed.** Without review, models degrade into formalities that tick a box.

Review is also the best source of material for the threat library and for training: patterns of missed threats show where guidance is weak.

<a id="sec_4_5_3"></a>

### 4.5.3 Coverage Measures

**Definition.** Coverage measures report how much of the relevant work is threat modelled: the share of services with a current system model and the share of triggered changes with a change model.

**Purpose.** They show whether the practice reaches the systems and changes that need it.

**What it includes.** The number of tier 1 and 2 services with a model updated in the last year; the share of changes meeting a trigger that have a recorded model; and the age of the oldest models.

**Why it is needed.** Leadership needs to know whether critical systems are covered. Coverage is the first measure to ask.

Coverage is easy to game: a model can exist without being useful. Coverage should therefore be reported together with at least one outcome measure.

<a id="sec_4_5_4"></a>

### 4.5.4 Outcome Measures

**Definition.** Outcome measures report whether threat modelling changes the software and reduces flaws.

**Purpose.** They show the value of the practice, beyond activity.

**What it includes.** The number of mitigations implemented with a linked test; the share of penetration test and bug bounty findings that a threat model had identified or should have; design flaws found after release in modelled versus unmodelled changes; and time from model to mitigation.

**Why it is needed.** Threat modelling consumes engineering time. Without outcome evidence, it is cut in the next budget review.

Outcome measures need a baseline taken before the programme starts, or every improvement is anecdotal. The retailer reviewed the previous year’s penetration test reports and incident records and classified each finding as a design flaw or an implementation bug. Design flaws found after release became the main outcome measure, reported per quarter beside the cost of fixing them, which made the case for modelling in language that product owners already used.

<a id="tbl-4-4"></a>



Table 4.4: Outcome measures of threat modelling

| Measure | Type | What it shows |
|:---|:---|:---|
| Tier 1 and 2 services with a current model | Coverage | Reach of the practice |
| Triggered changes with a recorded model | Coverage | Consistency in delivery |
| Accepted mitigations with a linked test | Outcome | Models change the software |
| Design flaws found later that a model should have caught | Outcome | Quality of models |
| Median time from model to mitigation in production | Outcome | Speed of response |



<a id="sec_4_5_5"></a>

### 4.5.5 Embedding Threat Modelling in the Delivery Flow

**Definition.** Embedding makes threat modelling part of the tools and rituals teams already use, rather than a separate process.

**Purpose.** It reduces the friction of modelling and makes it habitual.

**What it includes.** Trigger questions in the story template; a threat model section in the pull request template for triggered changes; pipeline checks for model updates; review in backlog refinement for features; and threat model retrospectives at release.

**Why it is needed.** Processes that live outside the team’s tools are skipped under pressure.

The lightest effective form is often a short section in the pull request: “what changed in our attack surface, what can go wrong, what we did about it”. For many changes, three sentences are enough, and the reviewer can challenge them.

**Example.** After a year, the reference retailer’s commerce teams had current system models for all 9 tier 1 services and 31 of 38 tier 2 services. Of the changes meeting a trigger, 87% had a recorded model. The product security team compared the year’s penetration test and bug bounty findings with the models: of 22 design-level findings, 14 concerned changes that had been modelled, of which 9 had been identified in the model but not mitigated because the mitigation was still in the backlog. That led the retailer to set a target time for tier 1 mitigations rather than more modelling.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting diagrams. The practice reports the number of threat models produced, which grows every quarter while design flaws keep appearing in testing. Report coverage of triggered changes together with outcome measures, such as mitigations with tests and flaws missed by models.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who facilitates threat models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Product security specialists | Few teams; tier 1 changes | High quality; bottleneck |
> | Trained champions in each team | Many teams; tier 2 changes | Scales; quality varies, needs review |
> | Teams themselves with templates | Low-risk changes; mature teams | Fast; risk of superficial models |

<a id="sec-threat-modelling-worked-example"></a>

## 4.6 Worked Example — Threat Modelling a Change, Not a System

**Context and constraints.** The reference retailer’s customer accounts team planned to let customers sign in with a one-time code sent by text message as an alternative to a password, to reduce password resets before the sale season. The customer identity service was tier 1. The service had a system-level threat model, written a year earlier and updated twice. The change touched authentication, added a new external dependency (a text message provider) and changed recovery flows. The team had three sprints; the identity architecture of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch08-customer-and-partner-identity.md#sec-customer-proofing-recovery) favoured passkeys for customers and treated text message codes as a weaker method.

**Alternatives considered.** Three ways to model the change were compared.

<a id="tbl-4-5"></a>



Table 4.5: Options considered for modelling the change

| Option | Approach | Main drawback |
|:---|:---|:---|
| Redo the system threat model | Two-day workshop on the whole identity service | Delays the change by weeks; most of the service unchanged |
| Checklist only | Apply the authentication checklist from the threat library | Misses abuse specific to text message codes and costs |
| Change model on the living system model | One-hour session with STRIDE on new flows, the account takeover attack tree and abuse cases | Depends on the system model being current |



**Outcome.** The team chose a change model on the living system model. The session, facilitated by the champion with a product security specialist and a fraud analyst, updated the model in the repository with three new flows and one new trust boundary (the provider). STRIDE on the new flows found the need to bind codes to the session that requested them and to verify delivery status callbacks. The account takeover attack tree showed that SIM swap and number recycling could give an attacker a valid code; the team limited code sign-in to accounts with a phone number verified for at least 30 days and required a second factor for changes to email, password or payment methods after a code sign-in. Abuse cases found “SMS pumping”, where attackers trigger large volumes of messages to premium numbers to earn revenue share, which led to per-number, per-account and per-country limits and a daily spending cap with the provider. The session produced 12 mitigations, each linked to a backlog item and a test. <a href="#fig-4-5">Figure 4.5</a> shows threats found in the text message sign-in change.



<a id="fig-4-5"></a>

![Threats found in the text message sign-in change](../../assets/diagrams/rendered/ch04-sms-signin-change.png)

*Figure 4.5: Threats found in the text message sign-in change*



**Costs and measures.** The modelling took about one hour of five people’s time plus half a day for the champion to update the model and backlog, about one person-day in total. The 12 mitigations added about eight person-days to the feature. In the first two months after launch, monitoring blocked about 4,000 code requests per week from automated clients, the provider’s daily cap was never reached, and there was no confirmed account takeover through code sign-in.

**Failure scenario.** Three weeks after launch, the marketing team enabled code sign-in in the mobile app through a configuration flag, without the 30-day phone verification rule, because the app used an older version of the identity client library that did not pass the verification date to the service. The service accepted the request because the rule was enforced in the client, not in the service. A fraud analyst noticed a spike of sign-ins on newly verified numbers. The team moved the rule into the identity service, added a test that called the service directly without the client, and added “rules enforced only in clients” to the threat library’s authentication checklist.

> [!NOTE]
>
> ### Review Checklist — Threat Modelling in Delivery Teams
>
> - □ Each tier 1 and 2 service has a living threat model stored with its code.
> - □ Triggers and thresholds decide when a change needs a model and how deep it goes.
> - □ The technique matches the change type, and business features include abuse cases.
> - □ APIs, events, AI features and third-party boundaries are modelled with specific prompts.
> - □ Every accepted mitigation links to a backlog item and a test.
> - □ Security rules are enforced in services, not only in clients.
> - □ Coverage and outcome measures are reported together.

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- Delivery teams need threat models that are smaller and more frequent than the classic design-time document.
- Each technique finds some kinds of threats well and others poorly, so the depth of analysis should match the change.
- A threat model kept as code can be reviewed, versioned, tested and generated alongside the system it describes.
- APIs, events and AI components bring threats that classic web application models underweight.
- A practice that works for one motivated team must also scale to fifty, with clear facilitation and measures of whether it works.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  What does modelling a change add to a living model of the whole system (<a href="#sec-lightweight-threat-modelling">Section 4.1</a>)?
2.  How should the depth of threat analysis for a change be chosen, from a short checklist conversation to a facilitated workshop (<a href="#sec-threat-modelling-techniques">Section 4.2</a>)?
3.  What are the trade-offs of keeping threat models as documents, as code in the repository or as a generated skeleton with human threats (<a href="#sec-threat-modelling-as-code">Section 4.3</a>)?
4.  What should an event carry, and how does the choice change its threats (<a href="#sec-modelling-apis-events-ai">Section 4.4</a>)?
5.  In the one-time code sign-in change, why could the mobile app bypass the phone verification rule, and where was the rule moved (<a href="#sec-threat-modelling-worked-example">Section 4.6</a>)?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- Shostack, A. *Threat Modeling: Designing for Security*. Wiley, 2014.
- Threat Modeling Manifesto working group. *Threat Modeling Manifesto*. 2020.
- Wuyts, K., Sion, L. and Joosen, W. *LINDDUN: Privacy Threat Modeling Framework*. DistriNet, KU Leuven, current version.
- OWASP Foundation. *OWASP API Security Top 10 2023*. OWASP, 2023.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025.
- MITRE. *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence Systems*.
- Madden, N. *API Security in Action*. Manning, 2020.
- Tarandach, I. and Coles, M. J. *Threat Modeling: A Practical Guide for Development Teams*. O’Reilly, 2020.

<!-- /library -->

---

← [3. Security Requirements and Abuse Cases](ch03-security-requirements-and-abuse-cases.md) · [Contents](../../README.md) · [5. Secure Coding Practices](ch05-secure-coding-practices.md) →
