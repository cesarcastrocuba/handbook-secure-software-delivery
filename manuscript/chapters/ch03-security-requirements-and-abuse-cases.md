← [2. Secure Development Programmes and Maturity](ch02-secure-development-programmes-and-maturity.md) · [Contents](../../README.md) · [4. Threat Modelling in Delivery Teams](ch04-threat-modelling-in-delivery-teams.md) →

<a id="sec-security-requirements-abuse-cases"></a>

# 3. Security Requirements and Abuse Cases

A security test can only show that software meets or misses a requirement someone wrote down. When security requirements are missing, vague or kept in a document that delivery teams never open, testing finds whatever its tools happen to look for, and design decisions are made without knowing what the software must resist. Security requirements connect the risks identified by architects and regulators to the backlog that delivery teams work from. This chapter covers where security requirements come from, how they enter the backlog and the definition of done, how abuse and misuse cases describe what an attacker will try, how acceptance criteria make requirements testable, and how the essential requirements of the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> become everyday delivery work.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Security requirements exist in a policy document but not in the backlog.
> - Stories describe what users should be able to do and nothing about what attackers must not do.
> - Security testing finds problems that nobody had asked the team to prevent.
> - The organization must show that a product with digital elements meets the Cyber Resilience Act.
> - Teams treat every security requirement as equally important, or as none.

> [!TIP]
>
> ### Key Takeaway
>
> Derive security requirements from a small set of sources, select them by risk tier from a standard such as OWASP <span data-source="owasp-2025-application-security-verification">ASVS</span>, put them into the backlog as stories, acceptance criteria and a shared definition of done, describe what attackers will try as abuse cases, and make every requirement testable so the pipeline can prove it.

<a id="sec-requirement-sources"></a>

## 3.1 Sources of Security Requirements

Security requirements arrive from many directions: architecture standards, regulations, contracts, threat models, incidents and verification standards. Without a clear list of sources, teams either miss requirements or drown in duplicates. This section sorts the sources and shows how to turn them into one set per product. <a href="#fig-3-1">Figure 3.1</a> shows sources of security requirements consolidated per product.



<a id="fig-3-1"></a>

![Sources of security requirements consolidated per product](../../assets/diagrams/rendered/ch03-requirement-sources.png)

*Figure 3.1: Sources of security requirements consolidated per product*



<a id="sec_3_1_1"></a>

### 3.1.1 Requirements Set by the Security Architecture

**Definition.** Architecture-derived requirements are the security requirements that follow from the organization’s security architecture: its principles, shared security services, control catalogue and reference architectures.

**Purpose.** They make individual products consistent with the enterprise design, so that, for example, every service authenticates through the same identity provider and logs to the same platform.

**What it includes.** Use of approved identity and authorization services; encryption in transit and at rest with keys from the key management service; logging of security events in a common schema; network placement in an approved zone; use of the secrets manager instead of embedded credentials; and adherence to the API security standard.

**Why it is needed.** Requirements written project by project lead to as many security designs as projects, which cannot be operated or audited efficiently.

The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues) designs these controls and keeps them in a common control set mapped to the organization’s obligations. Delivery teams should not re-derive them: they receive them as a short, versioned list of platform and architecture requirements that applies to every service, and most of the list is met by using the paved road. The remaining requirements are the ones that depend on the product’s function and data. The *Solutions Architecture Handbook* describes how a solution’s security requirements are captured in its architecture documents in [Section 13.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_1); this chapter takes those requirements into the backlog.

<a id="sec_3_1_2"></a>

### 3.1.2 Regulatory and Contractual Requirements

**Definition.** Regulatory and contractual requirements are obligations imposed by laws, industry standards and customer or supplier contracts that apply to the product.

**Purpose.** They make sure the product can be sold, operated and audited legally.

**What it includes.** For a retailer: <span data-source="pci-dss-4-0-1">PCI DSS</span> requirements for any software that stores, processes or transmits cardholder data or can affect its security; the General Data Protection Regulation’s data protection by design and by default; the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> for products with digital elements; NIS2 obligations where the organization is an essential or important entity; and security clauses in contracts with partners, marketplaces and payment providers.

Each external source of requirements applies to a different scope of software, as the table summarizes.

<a id="tbl-3-1"></a>



Table 3.1: External sources of security requirements and what they apply to

| Source | Applies to | Typical requirements |
|:---|:---|:---|
| PCI DSS | Software that stores, processes or transmits card data, or can affect its security | Protection of card data, secure development, testing |
| GDPR | Software that processes personal data | Data protection by design and by default |
| Cyber Resilience Act | Products with digital elements placed on the EU market | Annex I essential requirements, vulnerability handling |
| NIS2 | Systems of essential or important entities | Risk-management measures, including secure development |
| Contracts | Integrations with partners, marketplaces and payment providers | Security clauses agreed with each party |



**Why it is needed.** Regulatory requirements carry penalties and can stop a product from being sold. They must be identified before design, not discovered in an audit.

Regulatory requirements are rarely written in engineering terms. PCI DSS Requirement 6, for example, asks that bespoke and custom software be developed securely and that public-facing web applications be protected against attacks; a delivery team needs that translated into concrete requirements, such as “all code changes to the payment service are reviewed by someone other than the author before release” and “the payment page loads only scripts that are inventoried and authorized”. The product security team should keep such translations as reusable requirement sets, so that every team does not interpret the same regulation differently.

<a id="sec_3_1_3"></a>

### 3.1.3 Requirements from Threat Models and Incidents

**Definition.** Threat-derived requirements are security requirements identified by modelling how a specific product can be attacked, or by learning from incidents and findings.

**Purpose.** They cover risks specific to the product’s function, which generic standards cannot anticipate.

**What it includes.** Requirements from threat models, such as “a refund cannot exceed the amount of the original payment”; from incidents, such as “password reset tokens are single-use and expire after 15 minutes”; and from penetration tests and bug bounty reports.

**Why it is needed.** The most damaging flaws in business applications are often logic flaws that no checklist contains, such as the ability to apply a discount twice.

<a href="ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">Chapter 4</a> covers threat modelling in delivery teams. The output that matters for this chapter is that every threat a team decides to mitigate becomes a requirement in the backlog with an acceptance criterion, and that every requirement derived from an incident is checked for applicability to other products. A threat model whose mitigations stay in a diagram does not change the software.

<a id="sec_3_1_4"></a>

### 3.1.4 Verification Standards: OWASP ASVS

**Definition.** The OWASP <span data-source="owasp-2025-application-security-verification">Application Security Verification Standard</span> (ASVS) is a catalogue of security requirements for web applications and services, organized by topic and by three verification levels. Version 5.0 was published in 2025.

**Purpose.** It provides a ready-made, community-maintained set of testable requirements, so that organizations do not have to write generic requirements themselves.

**What it includes.** Requirements on areas such as encoding and sanitization, validation and business logic, web front-end security, API and web services, file handling, authentication, session management, authorization, self-contained tokens, cryptography, secure communication, configuration, data protection, logging and error handling. Level 1 is a minimum for all applications, level 2 is intended for most applications that handle sensitive data, and level 3 for the most critical.

**Why it is needed.** Writing a complete set of generic security requirements is a large task that many organizations do badly or not at all. A standard also makes requirements comparable with those of suppliers and partners.

The ASVS is detailed: level 2 contains a few hundred requirements. Teams should not copy it into their backlog. Instead, the product security and platform teams should determine which requirements the paved road already meets, which must be met per application, and which do not apply to the organization’s technology. The resulting per-tier subset, typically a few dozen requirements for a given service, is what a team works with. The reference retailer’s security architecture set ASVS level 2 for all applications and level 3 for payment, refund and privileged administration functions.

<a id="sec_3_1_5"></a>

### 3.1.5 Consolidating Requirements per Product

**Definition.** Requirement consolidation produces one deduplicated, versioned set of security requirements for a product, with the source of each requirement recorded.

**Purpose.** It gives a team a single place to look and an auditor a single place to check.

**What it includes.** A baseline set by risk tier (architecture and <span data-source="owasp-2025-application-security-verification">ASVS</span> requirements), the regulatory and contractual additions that apply to the product, and the product-specific requirements from threat models; for each requirement an identifier, its source, its verification method and its status.

**Why it is needed.** When the same requirement arrives from <span data-source="pci-dss-4-0-1">PCI DSS</span>, <span data-source="iso-iec-27001">ISO/IEC 27001</span> and the ASVS in three different wordings, teams implement it three times or not at all.

Consolidation works best as data rather than as a document: a requirements catalogue in a repository, with tags for source, tier and verification method, from which a product’s set is generated. The same catalogue then feeds the mapping to frameworks described in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>. A product team should be able to see, for any requirement, why it applies and how it will be checked.

**Example.** The reference retailer’s checkout team had security requirements in five places: the architecture standards wiki, the PCI DSS compliance tracker, two threat model documents and a list of penetration test findings. Many overlapped and some contradicted each other, for example on session timeouts. The product security team built a requirements catalogue in a repository, tagged each requirement with its sources and tiers, and generated a set of 64 requirements for the checkout service, of which 41 were met by the service template and platform, leaving 23 for the team to implement and test.

> [!WARNING]
>
> ### Common Pitfall
>
> Copying the standard. The whole ASVS, or the whole control framework, is pasted into the backlog of every team. Teams cannot tell what matters and close items as “not applicable” in bulk. Generate a per-tier subset, mark what the platform already meets, and give each team only the requirements it must implement.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to manage generic security requirements.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Teams select from the full standard | Few teams with security expertise | Tailored; inconsistent and effortful |
> | Central per-tier subsets | Many teams; shared platform | Consistent; may miss product specifics |
> | Requirements catalogue as data with generated sets | Many products; audit needs traceability | Traceable and reusable; needs ownership of the catalogue |

<a id="sec-requirements-backlog"></a>

## 3.2 Requirements in the Backlog and the Definition of Done

Requirements that live outside the backlog are not planned, estimated or tested. This section shows the forms a security requirement can take in agile delivery and how to keep them visible without flooding the backlog. <a href="#fig-3-2">Figure 3.2</a> shows the forms a security requirement takes in delivery.



<a id="fig-3-2"></a>

![The forms a security requirement takes in delivery](../../assets/diagrams/rendered/ch03-backlog-forms.png)

*Figure 3.2: The forms a security requirement takes in delivery*



<a id="sec_3_2_1"></a>

### 3.2.1 Security Stories

**Definition.** A security story is a backlog item that describes a security capability from the point of view of a user, an operator or the business, such as “as a customer, I want to be notified when my password is changed, so that I can react if it was not me”.

**Purpose.** It makes security work visible, plannable and comparable with feature work.

**What it includes.** Capabilities that deliver security value on their own: multi-factor authentication options, account activity notifications, audit trails for administrators, consent management, rate limiting for an API, or the ability to revoke all sessions.

**Why it is needed.** Security capabilities compete with features for capacity. If they are not stories, they are never prioritized.

Not every requirement should be a story. Requirements that apply to all work, such as “inputs are validated”, belong in the definition of done; requirements that constrain a particular feature belong in its acceptance criteria. Security stories are for capabilities that someone must build. A useful test: if a requirement would be demonstrated in a sprint review as something new, it is a story; if it would be checked in every review, it belongs in the definition of done.

<a id="sec_3_2_2"></a>

### 3.2.2 Security in the Definition of Done

**Definition.** The definition of done is the shared checklist that every backlog item must satisfy before it is considered complete. Security items in it apply to every change.

**Purpose.** It makes baseline security a habit rather than a special activity, without adding items to the backlog.

**What it includes.** Typical items: the change passed the pipeline’s security checks or has an approved exception; security-relevant changes were reviewed by a second person; new dependencies comply with the dependency policy; new endpoints have authentication and authorization tests; security events are logged; documentation of security-relevant configuration is updated.

**Why it is needed.** Most security flaws are introduced in ordinary feature work, not in security stories. The definition of done is where ordinary work meets security.

The definition of done must stay short. A list of 30 security items is not read; a list of five or six, each checkable by the pipeline or in review, is. Items that the pipeline enforces automatically, such as secrets detection, still deserve a place in the list so that teams know they exist and why.

<a id="sec_3_2_3"></a>

### 3.2.3 Non-Functional Requirements and Constraints

**Definition.** Security constraints are requirements that limit how the system may be built rather than what it does, such as “personal data is stored only in EU regions” or “the payment service has no direct internet egress”.

**Purpose.** They capture decisions that affect architecture and are expensive to change later.

**What it includes.** Data residency, network placement, approved technologies, cryptographic algorithms, isolation between tenants, maximum session lifetimes, and availability or recovery targets with a security dimension.

**Why it is needed.** Constraints discovered late force redesign. Constraints recorded early guide every design discussion.

The *Software Architecture Handbook* treats quality attributes and constraints as architectural drivers in [Section 18.7](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-verification-standards); security constraints should be recorded in the same place as other drivers, such as the architecture decision records of the service, and referenced from the backlog when a story touches them. A constraint that exists only in someone’s memory will be broken by a new team member.

<a id="sec_3_2_4"></a>

### 3.2.4 Tiering Requirements by Risk

**Definition.** Risk tiering assigns each application or service to a risk tier that determines which security requirements and practices apply to it.

**Purpose.** It makes the effort proportionate: critical services receive more requirements and deeper verification than low-risk internal tools.

**What it includes.** Tier criteria (data sensitivity, exposure to the internet, business criticality, regulatory scope, privileged functions), a small number of tiers (often three), and for each tier the requirement set, verification depth and review requirements.

**Why it is needed.** Applying the strictest requirements everywhere is unaffordable; applying the lightest everywhere leaves critical services exposed.

<a id="tbl-3-2"></a>



Table 3.2: Requirement tiers by risk

| Tier | Typical criteria | Requirement set | Verification |
|:---|:---|:---|:---|
| 1 — Critical | Payment, refund, authentication, privileged administration | <span data-source="owasp-2025-application-security-verification">ASVS</span> level 3 for critical functions; threat model per significant change | Expert review, pentest yearly, authorization tests |
| 2 — Standard | Customer-facing or personal data | ASVS level 2 | Automated checks, threat model per feature |
| 3 — Low | Internal, no sensitive data, not exposed | ASVS level 1 subset | Automated checks only |



<a id="sec_3_2_5"></a>

### 3.2.5 Keeping Requirements Current

**Definition.** Requirement maintenance is the process of updating a product’s security requirements when its function, data, exposure, threats or obligations change.

**Purpose.** It prevents requirements from describing the product as it was when they were written.

**What it includes.** Triggers for review (new data types, new external interfaces, new regulation, a new tier, a relevant incident); an owner per product requirement set; a yearly review for tier 1 and 2 products; and a version history.

**Why it is needed.** Products change faster than documents. A requirement set written for an internal tool no longer fits once the tool is exposed to partners.

The triggers can be automated in part. A change that adds a new public endpoint, a new data classification or a new third-party integration can be detected in code or configuration and flagged to the team and its champion for a requirements check. Such signals are more reliable than relying on teams to remember to ask.

**Example.** The reference retailer used three risk tiers. The checkout’s payment and refund services were tier 1; the storefront and order service tier 2; internal reporting tools tier 3. The definition of done for all commerce teams contained six security items, five of which the pipeline checked automatically. When the order service added an endpoint for marketplace partners, a pipeline rule flagged the new external interface, and the team reviewed its requirements with the product security team, adding five partner-specific requirements on authentication, rate limiting and data scope.

> [!WARNING]
>
> ### Common Pitfall
>
> Security as a separate backlog. Security items are kept in a list owned by the security team, which delivery teams never prioritize. Put security capabilities into the product backlog as stories, baseline requirements into the definition of done and feature-specific requirements into acceptance criteria.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a security requirement enters delivery.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Security story | A capability someone must build | Visible and prioritized; competes with features |
> | Definition-of-done item | Applies to every change | Habitual; must stay short |
> | Acceptance criterion of a feature | Constrains one feature | Tested with the feature; easy to forget in later changes |

<a id="sec-abuse-misuse-cases"></a>

## 3.3 Abuse and Misuse Cases

User stories describe what legitimate users should be able to do. Abuse cases describe what attackers and careless users will try. They are one of the cheapest ways to bring an attacker’s view into everyday planning. <a href="#fig-3-3">Figure 3.3</a> shows the path from abuse cases to prevention, detection or acceptance.



<a id="fig-3-3"></a>

![From abuse cases to prevention, detection or acceptance](../../assets/diagrams/rendered/ch03-abuse-to-test.png)

*Figure 3.3: From abuse cases to prevention, detection or acceptance*



<a id="sec_3_3_1"></a>

### 3.3.1 Abuse Cases and Misuse Cases

**Definition.** An abuse case describes how an actor with hostile intent could use a feature to cause harm. A misuse case describes how a legitimate user could cause harm through error or by stretching a feature beyond its purpose.

**Purpose.** They make the negative space of a feature explicit, so that controls can be designed and tested.

**What it includes.** The actor (attacker, fraudster, insider, automated bot, careless user), the goal, the steps, the harm, and the controls that should stop or detect it.

**Why it is needed.** Features are designed by people who think about how they should work. Attackers think about how they could work. Without abuse cases, the second view enters only through testing, if at all.

The distinction between abuse and misuse matters for controls. Abuse needs prevention and detection, because the actor adapts; misuse often needs better design, such as confirmation steps, limits or clearer defaults, because the actor is not trying to evade anything. A retailer’s discount feature, for example, faces abuse from organized fraud groups sharing codes and misuse from staff applying staff discounts to friends’ purchases.

<a id="sec_3_3_2"></a>

### 3.3.2 Writing Abuse Cases for Features

**Definition.** Writing abuse cases is a short structured activity, usually during backlog refinement, in which the team lists ways a planned feature could be abused and decides how to address them.

**Purpose.** It brings an attacker’s view into the moment when design is still cheap to change.

**What it includes.** A prompt per feature (“how would a fraudster, a bot, a malicious partner or a curious customer misuse this?”); a list of the plausible cases; for each, a decision to prevent, detect, accept or reject; and the resulting acceptance criteria.

**Why it is needed.** Most business logic abuse is foreseeable by people who know the business. A few minutes of structured thought per feature finds cases that no scanner will.

Abuse cases work best when the team includes people who know how the business is attacked today: fraud analysts, customer service leads and the security champion. A good abuse case is concrete: “a customer adds a gift card to the cart, applies a percentage discount that also reduces the gift card’s price, and resells the card” leads to a clear rule, whereas “attacker manipulates pricing” does not.

<a id="sec_3_3_3"></a>

### 3.3.3 Attacker Personas and Capabilities

**Definition.** An attacker persona is a short description of a type of adversary relevant to the product, with its motivation, capabilities and typical methods.

**Purpose.** It helps teams think about realistic attackers rather than an omnipotent hacker or no one at all.

**What it includes.** For a retailer: organized fraud groups exploiting promotions and refunds; credential-stuffing operators using leaked passwords; scalper bots buying limited stock; competitors scraping prices; malicious or compromised partners; insiders with legitimate access; and opportunistic attackers scanning for known vulnerabilities.

Each persona has its own goal and capability, so each suggests different abuse cases, as the table shows.

<a id="tbl-3-3"></a>



Table 3.3: Attacker personas, their goals and their methods

| Persona | Goal | Typical method |
|:---|:---|:---|
| Organized fraud group | Money from promotions and refunds | Abuse of business rules across many accounts |
| Credential-stuffing operator | Access to customer accounts | Leaked passwords tried at scale |
| Scalper bot | Limited stock for resale | Automated checkout faster than customers |
| Competitor scraper | Prices and product data | Automated crawling of catalogue and APIs |
| Malicious or compromised partner | Data or actions beyond the agreement | Misuse of legitimate integration access |
| Insider | Personal gain or harm | Misuse of legitimate access |
| Opportunistic attacker | Any exploitable system | Scanning for known vulnerabilities |



**Why it is needed.** Abuse cases written without personas tend to be either trivial or fantastical. Personas anchor them in what actually happens.

Personas should be maintained centrally, with input from fraud, security operations and threat intelligence, and refreshed when attacks change. The [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch03-cyber-threat-intelligence.md#sec-cti-retail-threat-profile) describes the threat profile for retail that security operations maintains; delivery teams can use a short version of the same profile, so that what they design against matches what operations sees.

<a id="sec_3_3_4"></a>

### 3.3.4 Abuse Cases for APIs and Automation

**Definition.** API abuse cases describe how automated clients can misuse an interface that is functionally correct, for example by calling it at high volume, in unexpected sequences or with other users’ identifiers.

**Purpose.** They address the most common attacks on modern applications, which use the application’s own APIs rather than exploiting code flaws.

**What it includes.** Enumeration of identifiers, skipping steps of a business flow, replaying requests, mass assignment of fields, excessive data exposure, resource exhaustion, and automated abuse of sensitive flows such as account creation, checkout or reservations, which the <span data-source="owasp-api-security-top-10-2023">OWASP API Security Top 10</span> calls unrestricted access to sensitive business flows.

**Why it is needed.** Bots operate at a scale no human can, and many APIs are designed only for the happy path of the official client.

Each API abuse case should be checked for whether the defence belongs in the service (for example object-level authorization and invariants), in the gateway (rate limits and schema validation) or in a shared bot defence. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch08-customer-and-partner-identity.md#sec-account-takeover) designs these shared defences; the delivery team must still state which abuse cases its API depends on them for, and test that the dependency holds.

Features built on language models need abuse cases of their own, because their inputs are open-ended and their outputs can act. For a product description generator, an assistant or a search feature, the useful questions are what a user could make the model say under the retailer’s brand, what hidden text in a review, an email or a supplier file could make it do, what data in its context it could be talked into revealing, and how much it could be made to cost. The <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> 2026 and, for features that call tools, the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span> supply the attacker moves. Each abuse case then becomes a requirement enforced outside the model, such as a limit, a filter on retrieved content or a narrow tool, and a case in the feature’s evaluation suite (<a href="ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">Chapter 8</a>).

<a id="sec_3_3_5"></a>

### 3.3.5 From Abuse Cases to Controls and Tests

**Definition.** Closing an abuse case means turning the decision about it into a requirement, an acceptance criterion and a test, or into a recorded acceptance of the risk.

**Purpose.** It makes abuse cases change the product, not just the discussion.

**What it includes.** For prevented cases, an invariant or control and a negative test; for detected cases, a log event, a metric or an alert with an owner; for accepted cases, the rationale, the owner and a review date.

**Why it is needed.** Abuse cases that are discussed and not recorded are forgotten by the next sprint.

The most useful tests are negative tests that encode the abuse case directly: “a refund request for more than the captured amount is rejected”, “a second redemption of the same single-use code fails”, “the order endpoint returns 404 for another customer’s order”. Such tests are cheap, fast and survive refactoring better than manual checks. <a href="ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">Chapter 8</a> discusses authorization testing in more depth.

**Example.** For a new “buy now, pay later” option, the reference retailer’s checkout team ran a 30-minute abuse case session with a fraud analyst and the team’s champion. They listed nine cases, including repeated small orders to build a good payment history before a large fraudulent order, changing the delivery address after approval, and abusing the cancellation flow to obtain refunds before the provider confirmed payment. Six cases led to acceptance criteria and negative tests, two to detection rules in the fraud platform and one was accepted because the payment provider carried the risk under its contract.

> [!WARNING]
>
> ### Common Pitfall
>
> The omnipotent attacker. Abuse cases assume an attacker who can do anything, so every case ends with “we cannot prevent this” and nothing changes. Use attacker personas with realistic capabilities, and for each case decide to prevent, detect or accept.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when abuse cases are written.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | For every feature in refinement | Teams with fraud-prone or tier 1 features | Broad coverage; needs facilitation habits |
> | Only for features flagged by tier or data | Many teams; limited specialists | Focused effort; relies on correct flagging |
> | In periodic workshops per product | Mature products with few new features | Deep sessions; misses new features between workshops |

<a id="sec-security-acceptance-criteria"></a>

## 3.4 Security Acceptance Criteria

A requirement that cannot be tested will be argued about. Acceptance criteria make security requirements precise enough that a test, a pipeline check or a reviewer can decide whether they are met. <a href="#fig-3-4">Figure 3.4</a> shows positive and negative acceptance criteria and how they are verified.



<a id="fig-3-4"></a>

![Positive and negative acceptance criteria and how they are verified](../../assets/diagrams/rendered/ch03-acceptance-criteria.png)

*Figure 3.4: Positive and negative acceptance criteria and how they are verified*



<a id="sec_3_4_1"></a>

### 3.4.1 Writing Testable Security Criteria

**Definition.** A security acceptance criterion is a specific, observable condition that a feature must meet to satisfy a security requirement, written so that it can be checked by a test or a reviewer.

**Purpose.** It removes ambiguity about what “secure” means for the feature.

**What it includes.** A precise statement of behaviour, often in a given-when-then form: “given a logged-in customer, when they request an order that belongs to another customer, then the API returns 404 and logs an authorization failure event”.

**Why it is needed.** Requirements such as “the API must be secure” or “use strong authentication” cannot be tested and are met by whatever the team happens to do.

Good criteria name the actor, the action, the expected outcome and, where relevant, the evidence such as a log event. They describe behaviour, not implementation, so the team keeps freedom of design. Criteria that state an implementation, such as “use library X”, belong in the platform’s standards rather than in a story.

<a id="sec_3_4_2"></a>

### 3.4.2 Positive and Negative Criteria

**Definition.** Positive security criteria state what must work, such as “a customer can enrol a passkey”. Negative criteria state what must not be possible, such as “a customer cannot read another customer’s saved addresses”.

**Purpose.** Together they cover both the security capability and the protection against its abuse.

**What it includes.** For each security-relevant feature, at least one negative criterion for each relevant abuse case and each authorization boundary.

**Why it is needed.** Teams naturally test what should work. Most security flaws are things that should not work but do.

A simple habit helps: for every story that introduces or changes access to data, the team writes at least one criterion of the form “user A cannot do X to user B’s Y”. Over time these criteria form a regression suite for authorization, which is the most frequent class of serious flaws in web applications according to the <span data-source="owasp-top-10-2025">OWASP Top 10:2025</span>, where broken access control remains first.

<a id="sec_3_4_3"></a>

### 3.4.3 Criteria the Pipeline Can Check

**Definition.** Pipeline-checkable criteria are acceptance criteria that can be verified automatically on every change, by tests, analysis rules or policy checks.

**Purpose.** They make security requirements self-verifying, so that regressions are caught without manual effort.

**What it includes.** Unit and integration tests for authorization and validation; API tests generated from the specification; static analysis rules for banned functions or patterns; configuration policies for headers, cookies and transport security; dependency policies; and log assertions in tests.

**Why it is needed.** Criteria checked once by hand drift as the code changes. Criteria checked by the pipeline stay true or fail visibly.

Not every criterion can be automated: some, such as “the error message does not reveal whether the account exists”, need a human to judge wording. The goal is to automate the criteria that can be, and to list the rest in the review checklist for the change. <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> shows how the results of automated checks become audit evidence without extra work.

<a id="sec_3_4_4"></a>

### 3.4.4 Verification Methods per Requirement

**Definition.** A verification method is the way a requirement is shown to be met: automated test, analysis, review, inspection of configuration, penetration test or operational evidence.

**Purpose.** Choosing the method when the requirement is written avoids discovering at release that it cannot be verified.

**What it includes.** One primary method per requirement, recorded in the requirements catalogue, with the frequency of verification and the evidence it produces.

**Why it is needed.** Auditors ask not only whether a requirement is met but how the organization knows. A method recorded per requirement answers both.

<a id="tbl-3-4"></a>



Table 3.4: Preferred verification method per requirement type

| Requirement type | Preferred method | Evidence |
|:---|:---|:---|
| Authorization rule | Automated negative test | Test results per build |
| Input validation and encoding | Framework default plus static analysis | Analysis report; template version |
| Security configuration | Policy check in pipeline or at admission | Policy decision log |
| Business logic invariant | Automated test plus review of changes | Test results; review record |
| Resistance to skilled attack | Penetration test | Report and retest |



<a id="sec_3_4_5"></a>

### 3.4.5 Acceptance Criteria for Third-Party Components

**Definition.** Acceptance criteria for third-party components are the security conditions a library, service or product must meet before the team may use it.

**Purpose.** They extend requirements to code the team did not write but will ship.

**What it includes.** Criteria such as an acceptable licence, an active maintainer, no known exploitable vulnerabilities of high severity, a published security policy, signed releases, an SBOM for commercial components and support for the organization’s authentication standard for SaaS.

**Why it is needed.** Most of the code in a product comes from third parties. Without criteria, components are chosen for convenience alone.

<a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a> covers dependency selection in depth. At the requirements level, the point is that the criteria are written once, by the platform and product security teams, enforced by policy where possible, and referenced in the definition of done for any change that adds a component.

**Example.** The reference retailer’s order team rewrote the acceptance criteria of its stories after a penetration test found that order details could be read by changing an identifier in the URL. Every story touching customer data now had at least one negative criterion of the form “customer A cannot read or change customer B’s order”, implemented as an API test with two test customers. Within two quarters the order service had 46 such tests, and the next penetration test found no object-level authorization flaw.

> [!WARNING]
>
> ### Common Pitfall
>
> Criteria that restate the requirement. “The feature is secure” or “<span data-source="owasp-top-10-2025">OWASP Top 10</span> is addressed” appears as an acceptance criterion. Nobody can test it, and it is ticked by default. Write observable behaviour, including what must not be possible, and choose a verification method for each criterion.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a security acceptance criterion is verified.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated test in the pipeline | Behaviour can be expressed as a test | Continuous assurance; test maintenance |
> | Review checklist item | Needs human judgement | Flexible; depends on reviewer diligence |
> | Periodic expert test | Complex or adversarial behaviour | Deep; findings arrive late |

<a id="sec-cra-essential-requirements"></a>

## 3.5 Essential Requirements for Products with Digital Elements

The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> turns secure development expectations into law for products with digital elements placed on the EU market. Its essential requirements are not a separate compliance project: they are security requirements that belong in the same catalogue and backlog as all others.

<a id="sec_3_5_1"></a>

### 3.5.1 Scope of the Cyber Resilience Act

**Definition.** The Cyber Resilience Act (<span data-source="eu-regulation-2024-2847">Regulation (EU) 2024/2847</span>) applies to products with digital elements, meaning software or hardware products and their remote data processing solutions, whose intended or foreseeable use includes a data connection to a device or network.

**Purpose.** It sets horizontal cybersecurity requirements across product types, so that buyers can rely on a baseline of security.

**What it includes.** Obligations for manufacturers, importers and distributors; essential requirements in Annex I; conformity assessment and CE marking; vulnerability reporting obligations; and a support period during which security updates must be provided. Some product categories are classed as important or critical and require stricter conformity assessment. Certain products covered by other EU rules, such as medical devices, are excluded.

**Why it is needed.** Manufacturers that cannot show conformity will not be able to place products on the EU market once the obligations apply.

For a retailer, scope questions are concrete: its loyalty mobile app, the companion app of its own-brand connected kitchen scales and the scales themselves are products with digital elements it places on the market under its brand; its websites and internal systems are generally not, because they are services rather than products, though remote data processing solutions that a product needs to function are in scope. Legal advice should confirm the scope per product. Reporting obligations for actively exploited vulnerabilities and severe incidents apply from 11 September 2026; most other obligations apply from 11 December 2027.

<a id="sec_3_5_2"></a>

### 3.5.2 Security Requirements of Annex I, Part I

**Definition.** Part I of Annex I sets cybersecurity requirements for the properties of products with digital elements.

**Purpose.** It defines what a secure product must be, independent of how it was developed.

**What it includes.** Products must be designed, developed and produced to ensure an appropriate level of cybersecurity based on the risks, and must among other things be made available without known exploitable vulnerabilities; have a secure-by-default configuration with the possibility to reset to the original state; allow vulnerabilities to be addressed through security updates, including automatic updates by default where applicable; protect against unauthorized access; protect the confidentiality and integrity of data; process only data necessary for the intended purpose; protect essential functions, including against denial-of-service; limit attack surfaces; record and monitor relevant internal activity; and allow users to securely remove their data and settings.

**Why it is needed.** These properties become legal obligations; each must be met and documented.

Most of these properties map onto requirements a mature organization already has, for example in the <span data-source="owasp-2025-application-security-verification">ASVS</span>. The work lies in showing the mapping per product, closing gaps and documenting the risk assessment on which the appropriate level is based.

<a id="sec_3_5_3"></a>

### 3.5.3 Vulnerability Handling Requirements of Annex I, Part II

**Definition.** Part II of Annex I sets requirements for how manufacturers handle vulnerabilities throughout the support period.

**Purpose.** It makes sure that vulnerabilities discovered after release are found, fixed and disclosed.

**What it includes.** Identifying and documenting components and vulnerabilities, including by drawing up an SBOM covering at least the top-level dependencies; addressing vulnerabilities without delay, including by providing security updates; regular testing and review; publicly disclosing fixed vulnerabilities; having a coordinated vulnerability disclosure policy; facilitating the sharing of information about vulnerabilities, including a contact address; providing mechanisms to distribute updates securely; and providing security updates free of charge, accompanied by advisory messages.

**Why it is needed.** Products are not secure for long without vulnerability handling. The Act makes the handling process itself a requirement.

Part II reads like a summary of Parts III and V of this book: SBOM in <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a>, vulnerability management in <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>, disclosure and advisories in <a href="ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">Chapter 21</a>. The requirements catalogue should link each Part II item to the process and evidence that meet it.

<a id="sec_3_5_4"></a>

### 3.5.4 Translating Essential Requirements into the Backlog

**Definition.** Translation turns each essential requirement into concrete, product-specific requirements and acceptance criteria that a delivery team can implement and test.

**Purpose.** It makes conformity a by-product of delivery rather than a document written at the end.

**What it includes.** For each essential requirement: the product-specific interpretation, the existing catalogue requirements that meet it, the gaps, the backlog items that close them and the evidence that will be kept in the technical documentation.

**Why it is needed.** Essential requirements are written in legal language at a high level. A team cannot implement “limit attack surfaces” without knowing what it means for its product.

For the kitchen scales, “secure-by-default configuration” became criteria such as “debug interfaces are disabled in production firmware”, “the device has no default shared password; pairing requires physical presence” and “the companion app does not log personal data in release builds”. Each criterion has a test, and the test results feed the technical documentation required for conformity.

<a id="sec_3_5_5"></a>

### 3.5.5 The Support Period and Lifecycle Obligations

**Definition.** The support period is the time during which the manufacturer must handle vulnerabilities and provide security updates for a product; it must reflect the expected time of use of the product and be at least five years, unless the product is expected to be in use for less time.

**Purpose.** It aligns security obligations with how long customers actually use the product.

**What it includes.** A declared end date for each product; planning for maintenance of dependencies and build systems over that period; the ability to rebuild and re-release old versions; and communication to users of the end of support.

**Why it is needed.** Many products become insecure because the manufacturer can no longer build or update them, not because a fix is unknown.

The support period is a delivery requirement as much as a legal one. A team that cannot rebuild a three-year-old firmware version from source, with the same toolchain, cannot provide a security update for it. Reproducible builds and archived toolchains, covered in <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>, become obligations for products with long support periods.

**Example.** The reference retailer mapped the 13 security properties and 8 vulnerability handling requirements of Annex I to its requirements catalogue for the kitchen scales and the loyalty app. Most mapped to existing <span data-source="owasp-2025-application-security-verification">ASVS</span> and platform requirements; the gaps were a secure reset to factory state on the scales, an SBOM for the firmware, a public vulnerability disclosure policy and a declared support period. The team added 11 backlog items and set the support period for the scales at six years, in line with the appliances’ expected use.

> [!WARNING]
>
> ### Common Pitfall
>
> Compliance at the end. Conformity documentation for the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> is written by a compliance team just before release, describing the product as it should be. Gaps appear in testing or after sale. Put the essential requirements into the requirements catalogue and backlog from the start, with tests and evidence collected by the pipeline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to organize CRA conformity work.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate compliance project per product | Few products; first conformity | Clear ownership; duplicates delivery work |
> | Essential requirements in the shared catalogue | Several products; mature catalogue | Reuse and traceability; needs catalogue discipline |
> | Rely on a harmonized standard when available | Standard covers the product category | Presumption of conformity; dependent on standard timelines |

<a id="sec-requirements-worked-example"></a>

## 3.6 Worked Example — Security Requirements for Saved Carts

**Context and constraints.** The reference retailer’s checkout team planned a “saved carts” feature: signed-in customers could save a cart, share it with a link to family members and convert it into an order later, possibly at a different price. The checkout service was tier 1 because it handled payment initiation; the feature touched personal data (names, addresses in shared carts), pricing and promotions. The team had two sprints, and the sale season was eight weeks away. Earlier, a sharing feature of a competitor had exposed customers’ addresses through guessable links.

**Alternatives considered.** Three ways to define the security requirements were compared.

<a id="tbl-3-5"></a>



Table 3.5: Options considered for defining the saved-cart security requirements

| Option | Approach | Main drawback |
|:---|:---|:---|
| Generic checklist | Apply the tier 1 <span data-source="owasp-2025-application-security-verification">ASVS</span> subset and nothing else | Misses logic and sharing risks specific to the feature |
| Full threat modelling workshop | Two-day workshop with security architects | Too slow for the timeline; disproportionate for one feature |
| Catalogue baseline plus abuse case session | Generated baseline, one-hour abuse case session, criteria and tests | Depends on the right people attending the session |



**Outcome.** The team chose the catalogue baseline plus an abuse case session. The catalogue generated 18 applicable requirements, of which 13 were met by the service template and platform. A one-hour session with the champion, a fraud analyst and a product security engineer listed 11 abuse cases: guessing shared links, using a shared link to see the sharer’s address, converting a saved cart at an expired promotional price, saving carts in bulk to hold limited stock, and others. The team wrote 14 acceptance criteria, 12 of them automated as tests: share links used 128-bit random tokens and expired after 14 days; a shared cart showed only items and quantities, never personal data; conversion re-priced every item and re-validated every promotion; saved carts did not reserve stock; and each customer could hold at most 20 saved carts. <a href="#fig-3-5">Figure 3.5</a> shows the path from abuse cases to tested acceptance criteria for saved carts.



<a id="fig-3-5"></a>

![From abuse cases to tested acceptance criteria for saved carts](../../assets/diagrams/rendered/ch03-saved-carts.png)

*Figure 3.5: From abuse cases to tested acceptance criteria for saved carts*



**Costs and measures.** Requirements work took about four person-days across the team, the champion and the specialists, against a feature estimate of 40 person-days. The penetration test before the sale found no issue in the feature. In the first three months, the fraud team recorded no abuse of saved carts, and monitoring showed about 2,000 blocked attempts per week to open expired or invalid share links, most from a small number of automated clients.

**Failure scenario.** A month after launch, the marketing team added a campaign that sent customers their saved carts by email with a “buy now” link. The link was built by a marketing tool outside the checkout team’s control and carried the share token in clear in the email tracking system, where hundreds of marketing staff could read it. The requirement “share links are only visible to the sharer and the people they choose” had not been applied to integrations by other teams. The retailer revoked the exposed tokens, changed the campaign to link to the signed-in cart page instead, and added a catalogue requirement that any integration carrying a capability token is reviewed by the token’s owning team.

> [!NOTE]
>
> ### Review Checklist — Security Requirements and Abuse Cases
>
> - □ Each product has one consolidated, versioned set of security requirements with sources.
> - □ Generic requirements come from a per-tier subset of a standard such as OWASP ASVS.
> - □ Security capabilities are stories; baseline requirements are in a short definition of done.
> - □ Abuse cases are written for tier 1 and fraud-prone features with realistic attacker personas.
> - □ Every security-relevant story has testable criteria, including negative ones.
> - □ Each requirement has a verification method, automated where possible.
> - □ Products with digital elements have Annex I requirements mapped, a support period and evidence.

*Developed as a case:* [Secure design of saved carts](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/saved-carts/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Security requirements arrive from standards, regulations, contracts, threat models, incidents and verification standards, and a clear list of sources keeps them from being missed.
- Requirements that live outside the backlog are not planned, estimated or tested; they can enter as stories, definition-of-done items or acceptance criteria.
- Abuse and misuse cases describe what attackers and careless users will try, beside the user stories for legitimate users.
- Security acceptance criteria make requirements precise enough for a test, a pipeline check or a reviewer to decide whether they are met.
- The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s essential requirements can live in the shared requirements catalogue, with reuse and traceability, rather than in a separate compliance project per product.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  What are the trade-offs of letting teams select from a full standard, giving central per-tier subsets or keeping a requirements catalogue as data (<a href="#sec-requirement-sources">Section 3.1</a>)?
2.  When should a security requirement enter delivery as a story, a definition-of-done item or an acceptance criterion (<a href="#sec-requirements-backlog">Section 3.2</a>)?
3.  When should abuse cases be written, and what does each choice cost (<a href="#sec-abuse-misuse-cases">Section 3.3</a>)?
4.  How should a security acceptance criterion be verified when an automated test is not possible (<a href="#sec-security-acceptance-criteria">Section 3.4</a>)?
5.  In the saved carts feature, how did share tokens reach the marketing tracking system, and what did the gap show about the scope of requirements (<a href="#sec-requirements-worked-example">Section 3.6</a>)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- OWASP. *Application Security Verification Standard*, version 5.0. 2025.
- OWASP Foundation. *OWASP Top 10:2025*. OWASP, 2025.
- OWASP Foundation. *OWASP API Security Top 10 2023*. OWASP, 2023.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act). Annex I. 2024.
- Bell, L., Brunton-Spall, M., Smith, R. and Bird, J. *Agile Application Security*. O’Reilly, 2017.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.

<!-- /library -->

---

← [2. Secure Development Programmes and Maturity](ch02-secure-development-programmes-and-maturity.md) · [Contents](../../README.md) · [4. Threat Modelling in Delivery Teams](ch04-threat-modelling-in-delivery-teams.md) →
