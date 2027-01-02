← [16. Infrastructure as Code Security](ch16-infrastructure-as-code-security.md) · [Contents](../../README.md) · [18. Container and Kubernetes Delivery Security](ch18-container-and-kubernetes-delivery-security.md) →

<a id="sec-policy-as-code"></a>

# 17. Policy as Code and Guardrails

Earlier chapters introduced many rules that the delivery system should enforce: no public storage outside the website account, no images without trusted provenance, no workflow files changed without platform approval, no dependencies from outside the internal registry. Written as documents, such rules are read rarely and applied inconsistently. Written as code, evaluated automatically at the points where changes happen, they become guardrails: limits that keep teams safe while letting them move quickly. Policy as code is the practice of expressing these rules in a machine-readable language, testing and versioning them like software, and evaluating them in pipelines, platforms and runtime systems. This chapter covers policy engines and languages, where guardrails sit along the delivery flow, admission control, exceptions handled as code and the testing and release of policies. It builds on the guardrails and compliance by default described in [Section 17.7 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_7) and the policy as code practice in [Section 18.4.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec_18_4_2).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Security standards exist as documents, and compliance is checked by periodic audits.
> - The same rule is implemented differently in several tools and pipelines.
> - Exceptions are granted by email and nobody knows which are still valid.
> - Policy changes break pipelines or deployments without warning.
> - Auditors ask for evidence that standards are enforced, and producing it takes weeks.

> [!TIP]
>
> ### Key Takeaway
>
> Turn standards into tested, versioned policies evaluated by a small number of engines at commit, build, deploy and run time; enforce the same rule in every place it matters from one source; handle exceptions as reviewed code with owners and expiry; and release policies like software, from warn to enforce, with measures of their effect.

<a id="sec-policy-engines"></a>

## 17.1 Policy Engines and Languages

A policy engine evaluates structured input, such as a plan, a manifest or a request, against rules written in a policy language and returns a decision. Choosing engines and languages, and keeping their number small, shapes how maintainable the organization’s guardrails will be. This section covers the main options and how to choose. <a href="#fig-17-1">Figure 17.1</a> shows the policy repository feeds versioned bundles to every engine.



<a id="fig-17-1"></a>

![The policy repository feeds versioned bundles to every engine](../../assets/diagrams/rendered/ch17-policy-repo.png)

*Figure 17.1: The policy repository feeds versioned bundles to every engine*



<a id="sec_17_1_1"></a>

### 17.1.1 What a Policy Engine Does

**Definition.** A policy engine is software that takes a policy, input data and optional context, and returns a decision, such as allow, deny or warn, with reasons.

**Purpose.** Engines separate the decision logic from the systems that enforce it, so that one policy can serve many enforcement points.

**What it includes.** A policy language; an evaluation library or service; input formats such as JSON or YAML; external data, such as lists of approved registries or account classifications; decision outputs with messages; and integration points for pipelines, platforms and services.

**Why it is needed.** Without an engine, each tool implements rules in its own configuration format, and the same rule drifts between tools.

General-purpose engines, such as Open Policy Agent with its Rego language (a labelled example), can evaluate almost any structured input: infrastructure plans, Kubernetes manifests, pipeline definitions, API requests. Specialized engines target one domain, such as Kubernetes admission, with languages tailored to it. Cloud providers offer their own policy services for their resources. Most organizations end up with a small mix; the goal is to keep it small and to share rule logic where possible.

<a id="sec_17_1_2"></a>

### 17.1.2 Policy Languages

**Definition.** A policy language is the notation in which rules are written, ranging from general-purpose declarative languages to domain-specific formats and common expression languages.

**Purpose.** The language determines who can write and review policies, and how expressive and testable they are.

**What it includes.** Declarative logic languages, expressive but with a learning curve; YAML-based policy formats designed for Kubernetes, easy for platform engineers to read; expression languages embedded in platforms, such as the <span data-source="cel-spec">Common Expression Language</span> used by Kubernetes validating admission policies; and authorization-focused languages for application permissions.

**Why it is needed.** A language that only a few specialists understand makes policies hard to review and maintain; one too limited cannot express important rules.

The trade-off is between expressiveness and accessibility. A declarative logic language can express complex rules across many input types but requires training. A YAML-based format is accessible to anyone who writes Kubernetes manifests but is limited to that domain. Kubernetes’ built-in validating admission policies, using an expression language, need no additional component in the cluster, which reduces operational risk. A common pattern is a general-purpose engine for pipeline and infrastructure policies and built-in or specialized mechanisms for cluster admission, with shared test cases to keep them consistent.

The choice of language shapes who can write and review policies. A general-purpose policy language gives the platform team expressive power for complex checks across several resources, but few product engineers will read it fluently. An expression language embedded in the platform, such as the common expression language used by built-in admission policies, is easier to review in a pull request and has fewer moving parts, but it handles only checks on a single object. Many organizations use both: the embedded language for simple, high-volume rules and the general-purpose language for rules that need external data or relationships between resources. Whatever the mix, the policy repository should show each rule next to the standard it implements, so that a reviewer can judge whether the code says what the standard means.

<a id="sec_17_1_3"></a>

### 17.1.3 Policy as Data and External Context

**Definition.** External context is data that policies use but do not contain, such as lists of approved registries, account classifications, service tiers, owners and exceptions.

**Purpose.** Separating data from logic lets the same policy apply different rules to different contexts without changing code.

**What it includes.** Data files or services that provide approved values; the service catalogue for tiers and owners; account and environment classifications from the landing zone; exception records; and mechanisms to distribute data to engines.

**Why it is needed.** Policies that hard-code lists become outdated and multiply; policies that read current context remain accurate.

A rule such as “tier 1 services must have provenance from the trusted template” needs to know which services are tier 1. That belongs in the service catalogue, not in the policy. Similarly, a rule allowing public storage only in the website account needs the account classification from the landing zone. Data distribution must itself be protected, because whoever can change the data can change the outcome of every decision that uses it.

<a id="sec_17_1_4"></a>

### 17.1.4 Choosing Engines

**Definition.** Engine selection is the decision on which policy engines the organization supports and for which enforcement points.

**Purpose.** A deliberate choice limits the number of languages teams must learn and the number of systems to operate.

**What it includes.** Criteria such as coverage of input types, language accessibility, testing support, performance, operational footprint and community; a default engine per enforcement domain; and rules for introducing new ones.

<a id="tbl-17-1"></a>



Table 17.1: Market examples of policy engines (December 2026)

| Engine | Language | Typical domain |
|:---|:---|:---|
| <span data-product="open-policy-agent">Open Policy Agent</span>, with <span data-product="conftest">Conftest</span> and <span data-product="opa-gatekeeper">Gatekeeper</span> | Rego | General purpose: configuration files, Kubernetes, APIs |
| <span data-product="kyverno">Kyverno</span> | YAML policies with <span data-source="cel-spec">CEL</span> | Kubernetes admission and mutation |
| <span data-source="kubernetes-admission-control-docs">Kubernetes validating admission policies</span> | <span data-source="cel-spec">CEL</span> | Built-in admission rules without an extra engine |
| <span data-product="checkov">Checkov</span>, <span data-product="kics">KICS</span> | Built-in rules, Python or YAML | Infrastructure as code scanning (<a href="ch16-infrastructure-as-code-security.md#sec-iac-security">Chapter 16</a>) |
| <span data-product="cedar">Cedar</span> | Cedar | Application authorization |
| <span data-product="hashicorp-sentinel">HashiCorp Sentinel</span> | Sentinel | Policies in HashiCorp products |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Open Policy Agent covers the most domains with one language, which suits a central policy team that can learn Rego. Kyverno and the built-in admission policies are easier for platform engineers who already read Kubernetes manifests, and they cover only Kubernetes. Infrastructure scanners come with large rule libraries and fit the pull request stage. Cedar is designed for application permissions with formal analysis of policies. Sentinel is tied to one vendor’s products. A common choice is one general engine, one Kubernetes engine and one scanner, which matches the advice to keep the set small.

**Why it is needed.** Each tool brings its own policy mechanism; without a choice, the organization ends up with many languages and duplicated rules.

The choice is less important than the discipline of keeping it small. Two or three engines, each with a clear domain, are manageable. Ten, each used by one team, are not. The platform team should own the engines, their versions and their integration, while policy authors, including security and compliance specialists, own the rules.

Engine choice is also an operational commitment. Each engine adds a component that must be patched, monitored, scaled and given its own identity, and each one becomes part of the delivery path that attackers may try to disable. A useful rule is to add a new engine only when an existing one cannot express a required check, and to record the reason in the policy repository. The retailer kept two engines for its checkout platform: the built-in admission policies of its managed Kubernetes service and one general-purpose engine shared by the pipelines and the infrastructure plan checks. A third engine proposed for cost tagging was folded into the general-purpose engine instead.

<a id="sec_17_1_5"></a>

### 17.1.5 The Policy Repository

**Definition.** A policy repository holds the organization’s policies, tests, data and documentation as code, with ownership, review and release processes.

**Purpose.** A single repository makes policies visible, reviewable and traceable to the standards they implement.

**What it includes.** Policies organized by domain and standard; unit tests and example inputs; mapping from each policy to the standard or control it implements; owners per policy; change review by platform and security; and versioned releases consumed by enforcement points.

**Why it is needed.** Policies scattered across pipelines and clusters cannot be reviewed as a whole, and their link to standards is lost.

The mapping from policies to standards is what makes policy as code useful for compliance. The control framework repository described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues) holds the organization’s standards; the policy repository implements the automatable parts of them. When an auditor asks how a standard is enforced, the answer is a link to the policy, its tests and its decision logs, as discussed in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>.

**Example.** The reference retailer’s platform team inventoried the rules enforced in checkout pipelines and clusters and found 46 rules implemented in seven different configuration formats, with 12 rules implemented twice inconsistently. It chose a general-purpose engine for pipeline, plan and workflow policies and Kubernetes validating admission policies for clusters, created a policy repository mapped to the control framework, and consolidated the rules into 34 policies with shared test cases.

> [!WARNING]
>
> ### Common Pitfall
>
> A language per tool. Each scanner, platform and pipeline gets its own policy format, and the same rule is written five times, slightly differently. When a standard changes, some implementations are updated and others are forgotten. Choose a small number of engines, keep policies in one repository mapped to standards, and share test cases across implementations.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the policy engine strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Built-in mechanisms of each platform | Few platforms; simple rules | No extra components; rules duplicated |
> | One general-purpose engine everywhere | Diverse inputs; policy specialists | One language; learning curve, extra component in clusters |
> | General engine plus built-in admission | Pipelines and Kubernetes both important | Balanced; two languages with shared tests |

<a id="sec-guardrails-stages"></a>

## 17.2 Guardrails at Commit, Build, Deploy and Run

A guardrail is most useful where it gives feedback early and where it cannot be bypassed. These are often different places. This section describes the enforcement points along the delivery flow and how to place each rule. <a href="#fig-17-2">Figure 17.2</a> shows one policy bundle enforced at four points in delivery.



<a id="fig-17-2"></a>

![One policy bundle enforced at four points in delivery](../../assets/diagrams/rendered/ch17-enforcement-points.png)

*Figure 17.2: One policy bundle enforced at four points in delivery*



<a id="sec_17_2_1"></a>

### 17.2.1 Guardrails Versus Gates

**Definition.** A guardrail is an automated limit that prevents or warns about unsafe actions while leaving teams free within it; a gate is a checkpoint where work stops until someone or something approves it.

**Purpose.** Distinguishing guardrails from gates helps design controls that protect without blocking flow.

**What it includes.** Guardrails that run automatically and give immediate feedback; gates reserved for decisions that need human judgement; conversion of manual gates into automated guardrails where rules are clear; and fast exception paths.

Guardrails and gates differ in who decides and how fast feedback comes, as the table compares.

<a id="tbl-17-2"></a>



Table 17.2: Guardrails and gates compared

| Aspect | Guardrail | Gate |
|:---|:---|:---|
| Decision made by | An automated policy | A person |
| Feedback | Immediate, in the tool the team uses | When the approver responds |
| Best for | Clear rules, such as no public storage | Judgement, such as accepting a risk |
| Exceptions | Fast, recorded as code | Part of the approval |



**Why it is needed.** Organizations that rely on manual gates slow delivery and get inconsistent results; those that rely only on trust miss known risks.

The enterprise architecture view of moving from gates to guardrails applies directly to delivery. A manual security review before every release is a gate; a policy that blocks public storage in every plan is a guardrail. The second scales, gives feedback in minutes and applies equally to every team. Human review remains for decisions that cannot be written as rules, such as the design reviews of [Chapter 6](ch06-secure-code-review.qmd).

<a id="sec_17_2_2"></a>

### 17.2.2 Commit and Pull Request

**Definition.** Commit-time guardrails evaluate changes on developer machines and in pull requests, before they merge.

**Purpose.** Early guardrails give the fastest feedback, when changes are cheapest to fix.

**What it includes.** Pre-commit hooks for secrets and formatting; pull request checks for infrastructure code, Kubernetes manifests, workflow files and dependency changes; policy decisions shown as comments on changed lines; and blocking for high-confidence, high-impact conditions.

**Why it is needed.** A policy violation caught in a pull request costs minutes; the same violation caught at deployment costs a failed release.

Pull request guardrails are advisory in an important sense: a determined actor can bypass them by pushing to a branch without checks or by deploying outside the pipeline. They are for feedback and for keeping the main branch clean. The enforcement that cannot be bypassed must sit later, at deployment or admission.

<a id="sec_17_2_3"></a>

### 17.2.3 Build and Artefact

**Definition.** Build-time guardrails evaluate artefacts and their attestations, such as images, packages and SBOMs, as they are produced and promoted.

**Purpose.** Build guardrails ensure that artefacts entering registries meet requirements for content and integrity.

**What it includes.** Policies on base images, such as approved sources and maximum age; vulnerability thresholds on scan attestations; required SBOM and provenance attestations; licence policies; and promotion rules between registries.

**Why it is needed.** An artefact that fails requirements should not reach the production registry, where it could be deployed by any process.

Promotion between registries is a natural enforcement point. A build registry receives everything built; a production registry receives only artefacts that pass policy, with promotion performed by a trusted job. Deployment can then be restricted to the production registry, so that admission control has fewer cases to handle.

Build-stage guardrails are where policies meet the evidence described in Chapters <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> and <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a>. A policy can require that every image has an SBOM, that provenance names the trusted reusable build template, and that no component carries a known exploited vulnerability without a VEX statement. Because the build produces the artefact once, checking here avoids repeating expensive analysis at every deployment; the deploy stage then needs only to verify the signed attestations that the build stage produced. This division keeps admission fast and leaves the heavier analysis where there is time for it.

<a id="sec_17_2_4"></a>

### 17.2.4 Deploy and Admission

**Definition.** Deploy-time guardrails evaluate deployments in pipelines and admission control evaluates workloads as they are submitted to the runtime platform.

**Purpose.** Admission is the last point before something runs, and the hardest to bypass.

**What it includes.** Verification of signatures and provenance, as in [Chapter 13](ch13-build-integrity-and-provenance.qmd); workload security settings such as privileges and network policies; resource limits; required labels for owner and tier; registry restrictions; and checks on configuration such as secrets references.

**Why it is needed.** Pipelines can be bypassed by operators, attackers with stolen credentials or misconfigured tools; admission control applies to every request.

Admission control is the subject of <a href="#sec-admission-control">Section 17.3</a>. The principle for placement is that rules which must hold in production should be enforced at admission, even if they are also checked earlier for feedback. Checking a rule only in the pipeline leaves the platform open to anything that bypasses the pipeline.

<a id="sec_17_2_5"></a>

### 17.2.5 Run Time and Continuous Compliance

**Definition.** Run-time guardrails continuously evaluate deployed resources and workloads against policy and react to violations.

**Purpose.** Run-time checks catch drift, changes made outside the delivery flow and policies introduced after resources were created.

**What it includes.** Cloud configuration evaluation against policies; periodic audits of Kubernetes resources; automatic remediation for safe cases, such as removing public access from storage; alerts for others; and reports by owner and tier.

**Why it is needed.** Resources created before a policy existed, or changed outside pipelines, are invisible to earlier guardrails.

Automatic remediation should be used carefully. Removing public access from a storage bucket that was never meant to be public is safe; deleting a resource or changing a network rule may cause an outage. A common approach is automatic remediation for a short list of clear cases, alerts with owners for the rest, and a report that shows violations by team and age. This connects to the drift detection of [Chapter 16](ch16-infrastructure-as-code-security.qmd).

**Example.** The reference retailer placed each of its 34 policies at one or more points: 21 in pull requests, 9 at build and promotion, 14 at admission, and 11 at run time, with most production-critical policies evaluated both in pull requests for feedback and at admission or run time for enforcement. Run-time remediation was automatic for public storage outside the website account and for disabled audit logging; other violations generated tickets for owners.

> [!WARNING]
>
> ### Common Pitfall
>
> Pipeline-only enforcement. All policies run in the deployment pipeline, and the platform accepts anything. An operator applies a manifest directly during an incident, bypassing every rule. Check rules early for feedback, but enforce production-critical rules at admission and run time, where they cannot be bypassed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where a production-critical rule is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pull request only | Rule is advisory or low impact | Fast feedback; bypassable |
> | Pull request and admission | Workload and artefact rules | Feedback plus enforcement; two places to keep in sync |
> | Pull request, admission and run time | Rules about resources that can drift | Complete; most implementation effort |

<a id="sec-admission-control"></a>

## 17.3 Admission Control

Admission control is the mechanism by which a runtime platform, most commonly Kubernetes, evaluates requests to create or change resources before accepting them. It is the strongest guardrail for workloads, and also one that can stop production if misconfigured. This section covers how to use it well. <a href="#fig-17-3">Figure 17.3</a> shows admission control phases for a workload request.



<a id="fig-17-3"></a>

![Admission control phases for a workload request](../../assets/diagrams/rendered/ch17-admission.png)

*Figure 17.3: Admission control phases for a workload request*



<a id="sec_17_3_1"></a>

### 17.3.1 How Admission Control Works

**Definition.** In Kubernetes, admission control is a stage in processing API requests where validating and mutating admission mechanisms can inspect, modify or reject requests after authentication and authorization.

**Purpose.** Admission control enforces organization rules on every resource, whatever tool or person submits it.

**What it includes.** Validating admission, which accepts or rejects; mutating admission, which modifies requests, for example to add defaults; built-in validating admission policies using an expression language; external admission webhooks that call policy engines; and Pod Security Admission for the <span data-source="kubernetes-pod-security-standards">Pod Security Standards</span>.

**Why it is needed.** Role-based access control decides who may create a resource; admission control decides whether the resource itself is acceptable.

Built-in validating admission policies, generally available in Kubernetes since 2024, evaluate rules inside the API server without an external service, which removes a dependency that could fail. Webhooks to external engines offer more expressive languages and access to external data, such as signature verification, at the cost of an additional component that must be available. Many clusters use both: built-in policies for simple rules and Pod Security Admission, and a webhook for signature and provenance verification.

<a id="sec_17_3_2"></a>

### 17.3.2 Validating and Mutating

**Definition.** Validating policies reject non-compliant requests; mutating policies change requests to make them compliant or to add defaults.

**Purpose.** The two approaches suit different rules: validation for requirements that teams must meet, mutation for defaults that can be applied safely.

**What it includes.** Validation for security requirements, such as no privileged containers or images from approved registries only; mutation for safe defaults, such as adding a security context, labels or resource requests; and rules about ordering and interaction between mutations.

Validating and mutating admission do different jobs, as the table compares.

<a id="tbl-17-3"></a>



Table 17.3: Validating and mutating admission compared

| Aspect | Validating admission | Mutating admission |
|:---|:---|:---|
| Effect | Accepts or rejects a request | Changes a request before it is stored |
| Typical rules | No privileged containers; images from approved registries only | Add a security context, labels or resource requests |
| Risk | Blocks deployments when rules are wrong | Hides from teams what actually runs |
| Order | Runs after mutation, on the final request | Needs rules about ordering between mutations |



**Why it is needed.** Mutation can fix many small issues automatically, but it can also hide problems and surprise teams.

Mutation should be used sparingly for security. A mutation that silently changes a container to run as non-root may break the application in ways that are hard to diagnose; a validation that rejects it with a clear message lets the team fix it deliberately. Mutation suits defaults that never break anything, such as adding labels or seccomp profiles that are already standard, and is best combined with validation that the result is compliant.

<a id="sec_17_3_3"></a>

### 17.3.3 Scope and Namespaces

**Definition.** Policy scope determines which resources, namespaces or clusters a policy applies to.

**Purpose.** Scoping lets the organization apply stricter rules where risk is higher and exempt system components that legitimately need privileges.

**What it includes.** Namespace labels for tier, owner and environment; policies selecting by those labels; exemptions for system namespaces with their own controls; and protection of the labels themselves, so that teams cannot relabel a namespace to escape policy.

**Why it is needed.** A policy that applies to everything blocks system components; one that applies to nothing protects nothing.

Label protection is a common gap. If a policy exempts namespaces labelled “system”, and any team can label its namespace “system”, the exemption becomes an escape route. Namespace labels that drive policy should be set by the platform team through infrastructure code and protected by policy themselves.

<a id="sec_17_3_4"></a>

### 17.3.4 Availability and Failure Modes

**Definition.** Admission availability concerns what happens when an admission webhook or policy engine is slow or unavailable.

**Purpose.** Planning for failure prevents admission control from causing outages or being bypassed.

**What it includes.** Failure policy per webhook, failing closed or open; timeouts; high availability for webhook services; exclusion of the webhook’s own namespace to avoid deadlock; monitoring of admission latency and rejections; and a tested break-glass procedure.

**Why it is needed.** A webhook that fails closed and becomes unavailable can block all deployments, including those needed to fix it.

The failure mode decision follows the reasoning in [Chapter 13](ch13-build-integrity-and-provenance.qmd) for signature verification. Production namespaces for tier 1 services typically fail closed with a tested break-glass; lower environments may fail open with alerts. Built-in validating admission policies avoid much of this risk because they run in the API server itself.

<a id="sec_17_3_5"></a>

### 17.3.5 Beyond Kubernetes

**Definition.** Admission-like controls exist for other platforms: cloud organization policies, service control policies, API gateway policies and deployment platform rules.

**Purpose.** Recognizing equivalent controls extends admission thinking to the whole estate.

**What it includes.** Cloud organization policies that deny certain resource configurations or regions; permission boundaries for identities; API gateway policies for requests; serverless and platform-as-a-service deployment restrictions; and database and data platform policies.

**Why it is needed.** Many workloads do not run on Kubernetes; the same principle of enforcing rules at the point of creation applies to them.

Cloud organization policies are particularly powerful because they apply to every account and every interface, including consoles and APIs used by attackers. Policies that deny disabling audit logs, deny public access to storage outside designated accounts or restrict regions act as admission control for the cloud itself. They also protect against compromised apply pipelines, as discussed in [Chapter 16](ch16-infrastructure-as-code-security.qmd).

**Example.** The reference retailer’s checkout clusters enforced Pod Security Admission at the restricted level for application namespaces, built-in validating admission policies for registry, labels, resource limits and network policy presence, and a webhook for signature and provenance verification, failing closed for tier 1 production namespaces. Namespace labels were managed by infrastructure code and protected by a policy that rejected label changes by anyone except the platform pipeline. Cloud organization policies denied disabling audit logging and public storage outside the website account.

> [!WARNING]
>
> ### Common Pitfall
>
> The self-service exemption. Admission policies exempt namespaces with a certain label, and any team can set labels on its own namespace. A team under deadline pressure adds the label and escapes every policy. Manage policy-relevant labels through infrastructure code and protect them with policy.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how Kubernetes admission rules are implemented.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Built-in validating policies and Pod Security Admission | Simple rules; minimal components | No webhook to fail; limited expressiveness |
> | External engine via webhook | Complex rules; external data; signatures | Expressive; availability to manage |
> | Built-in for simple rules, webhook for signatures | Most production clusters | Balanced; two mechanisms |

<a id="sec-exceptions-as-code"></a>

## 17.4 Exceptions as Code

Every policy will meet a legitimate case it did not anticipate. How exceptions are granted determines whether policy as code remains trusted or becomes a source of friction and workarounds. This section describes handling exceptions as code: reviewed, owned, scoped and expiring. <a href="#fig-17-4">Figure 17.4</a> shows policy exceptions as code, approved by risk level and expiring automatically.



<a id="fig-17-4"></a>

![Policy exceptions as code, approved by risk level and expiring automatically](../../assets/diagrams/rendered/ch17-exceptions-as-code.png)

*Figure 17.4: Policy exceptions as code, approved by risk level and expiring automatically*



<a id="sec_17_4_1"></a>

### 17.4.1 Why Exceptions Need Structure

**Definition.** A policy exception is a recorded decision to allow a specific resource or change to violate a policy, for a reason, under conditions and for a period.

**Purpose.** Structured exceptions keep legitimate deviations possible without weakening policies for everyone.

**What it includes.** A reason and risk assessment; a scope limited to specific resources; an owner; compensating controls where relevant; an expiry date; and an approver appropriate to the risk.

**Why it is needed.** Without a structured path, teams either wait for policy changes or find workarounds, such as disabling checks, that remove protection entirely.

The exception process described for gates in [Chapter 7](ch07-static-and-composition-analysis.qmd) and for verification in [Chapter 13](ch13-build-integrity-and-provenance.qmd) is the same pattern. What changes with policy as code is where exceptions live: as data in the policy repository, evaluated by the same engines, rather than as emails or tickets that the engines cannot see.

<a id="sec_17_4_2"></a>

### 17.4.2 Exceptions as Data in the Repository

**Definition.** Exceptions as code are records in the policy repository, in a defined format, that policies read to allow specific violations.

**Purpose.** Storing exceptions as code makes them visible, reviewable and automatically applied and expired.

**What it includes.** A schema for exception records with policy, scope, reason, owner, approver and expiry; pull requests to add or change exceptions; review by policy owners; automatic expiry, after which the policy applies again; and reports of exceptions by policy, team and age.

**Why it is needed.** Exceptions tracked outside the policy system drift from what the engines enforce, and nobody knows which are still valid.

The schema should require a narrow scope: a specific resource or namespace, not a whole account or cluster. Broad exceptions are a sign that the policy is wrong for a class of cases and should be changed instead. Expiry should be short by default, such as 90 days, with renewal requiring a fresh review.

Keeping exceptions next to the policies they relax has a practical benefit beyond audit: a reviewer of a policy change sees immediately which teams depend on an exception and will be affected if the rule changes. The retailer’s policy repository stores each exception as a small structured file naming the policy, the resource selector, the owner, the reason, the compensating control and the expiry date. A scheduled job opens a pull request two weeks before expiry, assigned to the owner, so that renewal is a deliberate decision rather than a silent extension. At the end of the first year the repository held 23 active exceptions, all with expiry dates no more than 90 days away.

<a id="sec_17_4_3"></a>

### 17.4.3 Approval and Risk Acceptance

**Definition.** Exception approval assigns the authority to accept the risk of a violation to people appropriate to its level.

**Purpose.** Matching approval to risk keeps minor exceptions fast and major ones visible to accountable leaders.

**What it includes.** Approval by a champion or platform engineer for low-risk exceptions; by product security for higher risk; by the risk owner or executive for exceptions above a threshold; and links to the organization’s risk acceptance process.

**Why it is needed.** If every exception needs senior approval, the process is too slow; if any engineer can approve anything, exceptions become a bypass.

The governance described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-exceptions-risk-acceptance) sends risk acceptances above an executive threshold to the board’s risk committee. Policy exceptions that fall into that category, such as an exception allowing a payment service to run without provenance verification, should follow the same path. Most exceptions are far below that level and should take minutes, not weeks.

<a id="sec_17_4_4"></a>

### 17.4.4 Learning From Exceptions

**Definition.** Exception analysis reviews the pattern of exceptions to improve policies, modules and platform features.

**Purpose.** Exceptions show where policies do not fit reality and where the platform lacks a safe alternative.

**What it includes.** Monthly reports of exceptions by policy; identification of policies with many exceptions; analysis of whether the policy, the module or the platform should change; and tracking of exceptions closed by improvements.

**Why it is needed.** A policy with many exceptions is either wrong or missing a safe path; treating each exception separately hides this.

The reference retailer’s security architecture found that 61% of open exceptions after a year fell into patterns that a compensating control or a new platform feature could close. The same analysis applies to policy exceptions in delivery. If many teams request exceptions to the network policy rule for the same reason, the platform probably needs a module that provides the required connectivity safely.

<a id="sec_17_4_5"></a>

### 17.4.5 Emergency Overrides

**Definition.** Emergency overrides allow policies to be bypassed during incidents, under controls that make the bypass visible and temporary.

**Purpose.** Overrides keep the organization able to respond to incidents without disabling policy enforcement.

**What it includes.** A break-glass mechanism, such as an annotation or role that bypasses specific policies; two-person approval; automatic alerts to security operations; automatic expiry; and review after the incident.

**Why it is needed.** Without an override, a policy that blocks an urgent fix will be disabled entirely, and may not be re-enabled.

Overrides should be specific: bypassing signature verification for one deployment, not all policies for a cluster. They should leave a clear record, and the post-incident review should ask whether the policy, the process or the incident response plan needs to change. Rare use of overrides is a sign of healthy policies; frequent use is a sign that something is wrong.

**Example.** The reference retailer stored exceptions as YAML records in the policy repository, each scoped to specific resources, with owner, approver and an expiry of at most 90 days. Champions approved low-risk exceptions, product security higher ones. After a year, 23 exceptions were active, down from about 70 informal exceptions found at the start; a monthly report showed that 9 exceptions to the network policy rule shared one cause, which a new egress gateway module removed.

> [!WARNING]
>
> ### Common Pitfall
>
> Exceptions by email. A team asks security for an exception by email; security agrees; the platform team disables the policy for the whole namespace. Nobody records the expiry, and the policy stays disabled for years. Store exceptions as code with narrow scope, owner, approver and expiry, evaluated by the same engines as the policies.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who approves policy exceptions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central security for all | Few exceptions; early programme | Consistent; slow |
> | Tiered by risk: champion, product security, risk owner | Many teams; mature champions | Fast for low risk; visible for high risk |
> | Policy owner per domain | Policies owned by specialist teams | Expert decisions; risk view fragmented |

<a id="sec-testing-releasing-policies"></a>

## 17.5 Testing and Releasing Policies

Policies are code that can block every deployment in the organization. They need tests, versioning and careful release like any critical software. This section covers testing policies, releasing them gradually and measuring their effect.

<a id="sec_17_5_1"></a>

### 17.5.1 Unit Tests for Policies

**Definition.** Policy unit tests evaluate a policy against example inputs and check that it returns the expected decisions.

**Purpose.** Tests ensure that policies allow what they should, deny what they should and keep doing so as they change.

**What it includes.** Compliant and non-compliant example inputs for each rule; edge cases such as missing fields and unusual values; tests for exceptions; test coverage measures; and tests run on every change to the policy repository.

**Why it is needed.** A policy with a bug can block legitimate deployments across the organization or silently allow violations.

The failure scenario in [Chapter 13](ch13-build-integrity-and-provenance.qmd), where a copied admission policy did not check the repository, is the kind of bug that tests catch: a test that submits an image from another repository and expects rejection would have failed. Every policy should have at least one test that a violation is denied and one that a compliant input is allowed. Shared test cases, evaluated against both the pipeline engine and the admission mechanism, keep the two implementations consistent.

<a id="sec_17_5_2"></a>

### 17.5.2 Testing Against Real Inputs

**Definition.** Real-input testing evaluates a new or changed policy against current production data, such as existing manifests, plans and resources, before release.

**Purpose.** Real-input testing shows which existing resources would be affected, preventing surprise breakage.

**What it includes.** Evaluation of policies against snapshots of cluster resources, recent plans and pipeline definitions; reports of what would be denied; review of results with affected teams; and comparison with previous policy versions.

**Why it is needed.** Unit tests cover cases the author thought of; production data contains cases nobody anticipated.

Running a new policy in audit mode against the real estate, as described for admission in [Chapter 13](ch13-build-integrity-and-provenance.qmd), is the most reliable way to find these cases. Some engines can evaluate policies against resources already in a cluster without enforcing them. The report becomes the migration plan: the list of resources to fix before enforcement.

Replaying real inputs is the most reliable way to estimate the effect of a new rule before it reaches warn mode. The platform team exports a daily snapshot of admission requests, infrastructure plans and pipeline definitions, with secrets removed, and runs each candidate policy against it in the policy repository’s pipeline. The output is a list of resources that would fail, grouped by owning team, which is attached to the pull request that introduces the policy. Reviewers can then see whether the rule catches what it should and whether it catches things it should not, and the owning teams learn of the change before any warning appears in their own pipelines.

<a id="sec_17_5_3"></a>

### 17.5.3 Versioning and Distribution

**Definition.** Policy versioning assigns versions to policy releases; distribution delivers specific versions to enforcement points.

**Purpose.** Versioning lets the organization know which policies apply where and roll back if a release causes problems.

**What it includes.** Versioned releases of the policy repository; bundles signed and distributed to engines; enforcement points pinned to versions; staged rollout across environments; and rollback procedures.

**Why it is needed.** Policies changed in place, without versions, can break enforcement points simultaneously and are hard to roll back.

Policy bundles are artefacts like any other and benefit from the same integrity controls: built by a trusted pipeline, signed and verified by engines before loading. An attacker who can change policies can disable guardrails everywhere, so the policy repository and its release process belong with the most protected parts of the delivery system, as described in [Chapter 15](ch15-securing-the-ci-cd-system.qmd).

<a id="sec_17_5_4"></a>

### 17.5.4 From Warn to Enforce

**Definition.** Staged enforcement introduces a policy in audit mode, then warn mode, then enforce mode, with published dates and criteria for each step.

**Purpose.** Staging lets teams fix violations before enforcement, and lets policy owners tune the policy.

**What it includes.** Audit mode that logs decisions without telling teams; warn mode that shows violations to teams without blocking; enforce mode that blocks; published dates for each step; dashboards showing which resources would be blocked; and criteria such as zero violations in tier 1 before enforcement.

**Why it is needed.** Policies switched straight to enforce block teams unexpectedly and generate pressure to remove them.

The pattern is the same as for gates in [Chapter 7](ch07-static-and-composition-analysis.qmd). What policy as code adds is precision: because the policy evaluates real inputs, the dashboard can show exactly which resources would fail and who owns them. Teams can plan, and policy owners can see whether the enforcement date is realistic.

<a id="sec_17_5_5"></a>

### 17.5.5 Measuring Policy Effect

**Definition.** Policy effect measures show how often policies make decisions, what they deny, how many exceptions and overrides they need, and what they cost in delivery time.

**Purpose.** Measures show whether policies protect without obstructing, and guide tuning.

**What it includes.** Decisions per policy and enforcement point; denials and their true-positive rate; exceptions and overrides; time added to pipelines and admission; violations at run time; and coverage of standards by automated policies.

**Why it is needed.** Without measures, it is impossible to tell whether policies are working, too strict or ignored.

Coverage of standards by automated policies is a useful measure for leadership and audit. The reference retailer’s security architecture reported controls with automated tests against the full control set; the delivery equivalent is the share of delivery standards enforced by tested policies. Combined with denial rates and exceptions, it shows both the reach and the friction of the guardrails.

**Example.** The reference retailer’s policy repository required unit tests for every policy, with compliant and non-compliant cases, and ran each change against weekly snapshots of cluster resources and plans. Policy bundles were signed and pinned per environment, rolled out to staging a week before production. Each new policy went through two weeks of audit, two weeks of warn and then enforcement, with a dashboard of affected resources by owner.

> [!WARNING]
>
> ### Common Pitfall
>
> The untested policy. A policy change is merged and released to all clusters at once. A typo in a condition rejects every deployment in production for an hour. Test policies with unit tests and real inputs, version and sign bundles, roll out by environment, and keep a rollback procedure.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how new policies are introduced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Enforce immediately | Critical, clear rules with no current violations | Immediate protection; risk of surprise |
> | Audit, warn, enforce on published dates | Most new policies | Teams prepare; weeks before enforcement |
> | Warn only, indefinitely | Advisory rules | Visibility without friction; no enforcement |

<a id="sec-policy-worked-example"></a>

## 17.6 Worked Example — From Warn to Enforce for 18 Standards

**Context and constraints.** The reference retailer’s control framework contained 31 security standards, described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-policy-architecture). An analysis found that 18 of them contained requirements that could be checked automatically in the delivery system, such as image provenance, workload privileges, storage exposure, encryption, logging, network policy and dependency sources. These were checked by quarterly audits of samples, with findings arriving months after changes. The CISO wanted the 18 standards enforced as code in checkout within a year, without disrupting about 120 production deployments a week.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-17-4"></a>



Table 17.4: Options considered for enforcing the 18 standards

| Option | Approach | Main drawback |
|:---|:---|:---|
| More frequent audits | Monthly sample audits instead of quarterly | Still after the fact; sampling misses issues |
| Enforce all 18 at once | Write policies and enforce on a single date | High risk of breakage; pressure to roll back |
| Staged policy as code per standard | Policies with tests, audit, warn and enforce per standard, exceptions as code | Long programme; needs coordination and dashboards |



**Outcome.** The platform and security teams chose staged policy as code. The 18 standards were translated into 34 policies, each mapped to its standard in the policy repository and tested. Standards were grouped into four waves by impact and readiness, starting with those with fewest existing violations. Each policy ran two weeks in audit, two weeks in warn and then enforced, with a dashboard of affected resources by owner. Exceptions were recorded as code with expiry. The last wave, network policy for every namespace, needed a new egress gateway module before enforcement, as described in <a href="#sec-exceptions-as-code">Section 17.4</a>. <a href="#fig-17-5">Figure 17.5</a> shows how each wave of policies moves from audit to warn to enforce.



<a id="fig-17-5"></a>

![Each wave of policies moves from audit to warn to enforce](../../assets/diagrams/rendered/ch17-warn-to-enforce.png)

*Figure 17.5: Each wave of policies moves from audit to warn to enforce*



**Costs and measures.** The programme took about 90 person-days of platform and security time over ten months, plus about four days per product team for remediation. All 34 policies were enforced by month ten. Policy denials after enforcement averaged about 15 a week, nearly all true positives fixed within a day; 23 exceptions were active at the end. Quarterly sample audits for the 18 standards were replaced by continuous evidence from decision logs, which the internal audit function accepted after reviewing the policies and tests.

**Failure scenario.** In the third wave, a policy requiring encryption with customer-managed keys for all databases was moved to enforce. Its tests and audit run covered databases created by the platform’s modules, but not a managed analytics service that the data team used, whose plans expressed encryption differently. On enforcement day, the data team’s pipeline was blocked during a month-end reporting run. The policy was rolled back for that resource type within an hour using the bundle version pin. The team added plans from all teams with infrastructure in checkout accounts to the real-input test set, fixed the policy for the analytics service, and re-enforced it two weeks later.

> [!NOTE]
>
> ### Review Checklist — Policy as Code and Guardrails
>
> - □ A small number of policy engines is chosen, each with a clear domain.
> - □ Policies live in one repository, mapped to standards, with owners and tests.
> - □ External context, such as tiers and account classifications, comes from authoritative sources and is protected.
> - □ Each production-critical rule is enforced at admission or run time, not only in pipelines.
> - □ Admission scoping labels are managed by infrastructure code and protected.
> - □ Admission failure modes are decided per environment, with tested break-glass.
> - □ Exceptions are code with narrow scope, owner, approver and expiry, and patterns lead to platform changes.
> - □ Policies are tested with unit tests and real inputs from all teams, signed, versioned and rolled out by environment.
> - □ New policies move from audit to warn to enforce on published dates.
> - □ Coverage of standards by enforced policies, denials and exceptions are measured.

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- A policy engine evaluates plans, manifests or requests against rules in a policy language, and engines and languages should be chosen deliberately.
- Guardrails are most useful where they give early feedback and where they cannot be bypassed, which are often different places.
- Admission control is the strongest guardrail for workloads, because it evaluates every request to create or change resources.
- Exceptions granted as code keep policy as code trusted instead of a source of friction and workarounds.
- Policies can block every deployment, so they need tests, versioning and staged release like critical software.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  What are the trade-offs of built-in mechanisms, one general-purpose engine and a mix (<a href="#sec-policy-engines">Section 17.1</a>)?
2.  Where should a production-critical rule be enforced (<a href="#sec-guardrails-stages">Section 17.2</a>)?
3.  When should Kubernetes admission rules use built-in policies and when an external engine (<a href="#sec-admission-control">Section 17.3</a>)?
4.  Who should approve policy exceptions (<a href="#sec-exceptions-as-code">Section 17.4</a>)?
5.  In moving 18 standards from warn to enforce, why did a policy block the data team’s reporting run, and how was it rolled back (<a href="#sec-policy-worked-example">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- Open Policy Agent project. *Open Policy Agent documentation*, as a labelled example. Current version.
- Kubernetes project. *Admission Control* and *Validating Admission Policy* documentation. Current version.
- Kubernetes project. *Pod Security Standards* and *Pod Security Admission*. Current versions.
- Ray, J. *Policy as Code: Improving Cloud Native Security*. O’Reilly, 2024.
- Common Expression Language project. *CEL specification*. Current version.

<!-- /library -->

---

← [16. Infrastructure as Code Security](ch16-infrastructure-as-code-security.md) · [Contents](../../README.md) · [18. Container and Kubernetes Delivery Security](ch18-container-and-kubernetes-delivery-security.md) →
