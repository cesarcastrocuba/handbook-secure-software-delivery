← [The Product Security Engineer Role](../front-matter/product-security-engineer-role.md) · [Contents](../../README.md) · [2. Secure Development Programmes and Maturity](ch02-secure-development-programmes-and-maturity.md) →

<a id="sec-secure-delivery-foundations"></a>

# 1. Secure Software Delivery Foundations

Most organizations still picture software security as a phase: requirements, design, code, a security test near the end, then release. That picture no longer matches how software is built. A change today moves from an engineer’s editor through source control, a build system, a registry of third-party packages, a pipeline with its own credentials, an image registry, a deployment controller and a production platform, often within an hour and many times a day. Each of those steps can introduce a flaw, and each can be attacked in its own right. Secure software delivery is the discipline that makes security a property of that whole system: of the code, of what the code is built from and of the machinery that builds and ships it. This chapter defines secure delivery and how it grew out of the secure development lifecycle, treats the delivery system as an attack surface, explains when security work belongs early and when it belongs in production, sets out what secure by design and by default mean for a delivery organization, and divides the responsibilities between the teams involved.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Security testing happens once, shortly before release, and findings arrive too late to fix cheaply.
> - The organization protects production but not the source control, pipelines and registries that feed it.
> - Security tools have been bought for delivery teams, but nobody can say which risks they reduce.
> - Product, platform and security teams each assume another team owns a delivery control.
> - A regulation or a customer now asks for evidence that software is developed securely.

> [!TIP]
>
> ### Key Takeaway
>
> Treat the delivery system as part of the product: secure what is built, what it is built from and what builds it, place each security activity where it gives the fastest reliable feedback, make the secure path the default one, and assign every delivery control to a named team with evidence that it works.

<a id="sec-secure-sdlc-to-delivery"></a>

## 1.1 From a Secure SDLC to Secure Delivery

The idea that security must be built into software rather than inspected into it is decades old. What has changed is the shape of the process it is built into. This section traces the move from a phase-based secure development lifecycle to secure delivery and states what secure delivery produces. <a href="#fig-1-1">Figure 1.1</a> shows the four assurances of secure delivery.



<a id="fig-1-1"></a>

![The four assurances of secure delivery](../../assets/diagrams/rendered/ch01-four-assurances.png)

*Figure 1.1: The four assurances of secure delivery*



<a id="sec_1_1_1"></a>

### 1.1.1 The Secure Development Lifecycle

**Definition.** A secure development lifecycle (SDL) is a set of security activities attached to the phases of software development: security requirements, threat modelling during design, secure coding standards, security testing and a final security review before release.

**Purpose.** It moved security from a separate audit to the people who build the software, and it made security activities repeatable and measurable.

**What it includes.** Training for developers, security requirements per release, design reviews and threat models, approved tools and banned functions, static and dynamic analysis, a final security review, and an incident response plan for the shipped product.

**Why it is needed.** Flaws found after release cost more to fix and expose customers in the meantime. A lifecycle gives each phase a security duty, so that security does not depend on one review at the end.

The early lifecycles were designed for products shipped a few times a year. Their checkpoints assume a release is a rare, planned event, and their final security review assumes a person can look at everything that changed. Both assumptions fail when a team deploys daily. The activities remain valid; their placement and cadence must change, which is the subject of the rest of this section.

<a id="sec_1_1_2"></a>

### 1.1.2 Why Phase Gates Break Under Continuous Delivery

**Definition.** A phase gate is a checkpoint at which work stops until a person or committee approves it. In a phase-based SDL, security reviews are such gates.

**Purpose.** Gates concentrate expertise and give a clear moment of accountability.

**What it includes.** Typical gates are design sign-off, pre-release penetration testing and a final security review with a go or no-go decision.

**Why it is needed.** Gates were the only way to apply scarce expertise when releases were rare. They remain useful for high-risk changes, as <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> shows.

Under continuous delivery, gates fail in three ways. They queue: a security team of five cannot review 100 deployments a week, so either delivery slows or the gate becomes a formality. They come late: a design flaw found at the release gate requires rework of finished code. And they inspect the wrong unit: a gate reviews a release, while risk is introduced by individual changes, by new dependencies and by changes to the pipeline itself. Secure delivery keeps the expertise but replaces most gates with automated checks on every change and with risk-based human review where automation cannot judge.

<a id="sec_1_1_3"></a>

### 1.1.3 Secure Delivery as a System Property

**Definition.** Secure software delivery is the set of practices, controls and evidence that make every release of a piece of software secure by default: the code meets its security requirements, its components are known and trusted, it was built by a trustworthy process, and its security can be shown.

**Purpose.** It treats security as a property of the delivery system as a whole rather than of a review step.

**What it includes.** Four assurances. *What we wrote* is secure: requirements, design, code and tests. *What we used* is trustworthy: dependencies, base images and tools. *How we built it* is trustworthy: source control, build and pipeline integrity. *What we shipped* is known and supported: provenance, inventory, vulnerability handling and disclosure.

The four assurances cover different parts of delivery and are shown by different evidence, as the table summarizes.

<a id="tbl-1-1"></a>



Table 1.1: The four assurances of secure delivery and their evidence

| Assurance | Covers | Typical evidence |
|:---|:---|:---|
| What we wrote is secure | Requirements, design, code and tests | Threat models, review records, test results |
| What we used is trustworthy | Dependencies, base images and tools | Dependency policy results, approved image list |
| How we built it is trustworthy | Source control, build and pipeline integrity | Branch protection settings, build provenance |
| What we shipped is known and supported | Provenance, inventory, vulnerability handling and disclosure | SBOM per release, signatures, advisories |



**Why it is needed.** Attackers who cannot break the code attack its inputs and its build. An organization that secures only what it wrote leaves the other three assurances to chance.

The four assurances are used throughout this book as a checklist for any delivery change. Parts I and II cover the first, Part III the second and third, Part IV the build and deployment platform, and Part V the fourth.

<a id="sec_1_1_4"></a>

### 1.1.4 The Secure Software Development Framework

**Definition.** The <span data-source="nist-2022-secure-software-development">Secure Software Development Framework</span> (SSDF), published by NIST as SP 800-218, is a set of outcome-based secure development practices grouped into four practice groups: Prepare the Organization (PO), Protect the Software (PS), Produce Well-Secured Software (PW) and Respond to Vulnerabilities (RV).

**Purpose.** It gives a common, method-neutral vocabulary for what secure development must achieve, without prescribing tools or a process model.

**What it includes.** Practices such as defining security requirements, protecting all forms of code from tampering, archiving and protecting each release, reviewing and testing code, configuring software to be secure by default and identifying and remediating vulnerabilities. Version 1.1 was published in 2022; a draft of version 1.2 (SP 800-218r1) was released for comment in 2025 and adds practices on, among other things, continuous improvement of the secure development process.

**Why it is needed.** Customers and regulators increasingly ask suppliers to attest to secure development practices; the SSDF is the reference many of those requests use.

<a href="ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">Chapter 2</a> uses the SSDF to assess and plan a programme; <a href="../appendices/appendix-c-control-crosswalk.md#sec_app_c">Appendix C</a> maps its practices to the other frameworks of the book.

<a id="sec_1_1_5"></a>

### 1.1.5 What Secure Delivery Produces

**Definition.** The outputs of secure delivery are the artefacts and evidence that show the four assurances hold for a release.

**Purpose.** They let the organization, its customers and its auditors verify security without re-doing the work.

**What it includes.** Security requirements and threat models kept with the code; test results and triage decisions; a software bill of materials (SBOM) per release; build provenance and signatures; policy decisions recorded by the pipeline; vulnerability records, advisories and exceptions with owners and expiry dates.

**Why it is needed.** Without outputs, security claims are assertions. With them, the organization can answer questions such as “which releases contain this vulnerable library?” or “who approved this exception?” in minutes instead of weeks.

The outputs also feed the sibling books. The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch05-security-requirements-and-control-design.md#sec-risks-to-requirements) sets the requirements that delivery must meet; the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-sources-coverage) consumes the telemetry and the advisories that delivery produces. The *Solutions Architecture Handbook* introduces secure development as part of a solution’s security design in [Section 13.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5); this book provides the delivery depth.

**Example.** The reference retailer’s checkout followed a phase-based lifecycle until its move to daily deployments: one penetration test before the annual sale and a security review of each quarterly release. When deployment frequency rose to about 120 production deployments a week across checkout, the quarterly review covered less than a tenth of what changed. The retailer kept the annual penetration test, replaced the release review with automated checks on every pull request and a risk-based review of changes to payment, refund and authentication code, and adopted the four assurances as the frame for its delivery security roadmap.

> [!WARNING]
>
> ### Common Pitfall
>
> Automating the old gate. The final security review becomes a pipeline step that runs every scanner on every release and blocks on any finding. Delivery stops, exceptions pile up and the gate is switched off within months. Move each check to the change it judges, tune it to findings that matter and keep human review for decisions automation cannot make.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the backbone of the secure delivery approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Phase-based SDL with gates | Few releases a year; regulated product with formal release | Clear accountability; does not scale to frequent delivery |
> | Continuous checks with risk-based review | Frequent delivery; platform team can host controls | Scales with delivery; needs tuning and ownership of tools |
> | Outcome framework (<span data-source="nist-2022-secure-software-development">SSDF</span>) with team-chosen practices | Many diverse teams; attestation required | Flexible and auditable; uneven depth without a platform |

<a id="sec-delivery-attack-surface"></a>

## 1.2 The Delivery System as an Attack Surface

Production systems are usually the best-protected part of an estate. The systems that build them are often not, although they hold the keys to production and the power to change what runs there. This section describes the delivery system, the attacks against it and how to reason about its trust. <a href="#fig-1-2">Figure 1.2</a> shows components of a delivery system and the pipeline at its centre.



<a id="fig-1-2"></a>

![Components of a delivery system and the pipeline at its centre](../../assets/diagrams/rendered/ch01-delivery-system.png)

*Figure 1.2: Components of a delivery system and the pipeline at its centre*



<a id="sec_1_2_1"></a>

### 1.2.1 Anatomy of a Delivery System

**Definition.** A delivery system is the set of people, tools and platforms that turn a change into running software: developer workstations and editors, source control, package and image registries, build and test runners, the pipeline orchestrator, secrets and signing services, deployment controllers and the production platform.

**Purpose.** Describing it explicitly makes the systems that can change production visible, so they can be protected like production.

**What it includes.** Components and their trust relationships: who can push to which branch, which runner can read which secret, which registry the build trusts, which identity the deployment uses in the cloud, and which human approvals exist.

**Why it is needed.** An attacker who controls any component with a path to production controls production. Most organizations can draw their production architecture but not their delivery architecture.

A useful description has the same parts as any architecture view: elements, relationships and the data that flows between them. The *Software Architecture Handbook* describes delivery pipelines from the engineering perspective in [Chapter 21](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-designing-for-deployment); this chapter adds the security view, in which every arrow is also a question about who can tamper with what travels along it.

<a id="sec_1_2_2"></a>

### 1.2.2 Threats to Source, Build and Dependencies

**Definition.** Delivery threats are the ways an attacker can cause software to contain something its owners did not intend, or obtain access through the delivery system.

**Purpose.** A short list of threat classes lets teams check a delivery design systematically instead of from memory.

**What it includes.** Submitting unauthorized changes to source; compromising the source repository or a developer account; building from modified sources; compromising the build process or runner; injecting a malicious or vulnerable dependency; uploading a modified package; compromising the package registry; and stealing pipeline credentials to reach production directly. The <span data-source="slsa-spec">SLSA</span> framework uses a similar list to define its threats, covered in <a href="ch11-software-supply-chain-threats.md#sec-supply-chain-threats">Chapter 11</a>.

**Why it is needed.** Public incidents have exploited every one of these classes, from compromised build servers to malicious package updates and stolen pipeline tokens.

The classes are not equally likely for every organization. A retailer that publishes no open-source packages is less exposed to registry compromise of its own packages than to the consumption of malicious ones; <a href="ch11-software-supply-chain-threats.md#sec-supply-chain-threats">Chapter 11</a> shows how to rank them.

<a id="sec_1_2_3"></a>

### 1.2.3 The Pipeline as a Privileged Identity

**Definition.** A pipeline acts in production through identities: cloud roles, deployment tokens, signing keys and registry credentials. Those identities are often among the most privileged in the estate.

**Purpose.** Treating the pipeline as a privileged identity brings it under the same controls as privileged human access.

**What it includes.** An inventory of pipeline identities and what each can do; short-lived credentials obtained by federation rather than stored secrets; scoping per repository, branch and environment; and monitoring of their use.

**Why it is needed.** A stored, long-lived cloud credential in a pipeline is equivalent to an administrator password written in a shared file. Attackers who obtain it bypass every code review.

The [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-eliminating-secrets) designs workload identity and the elimination of long-lived secrets for the whole estate; <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> of this book applies that design to pipelines, using federation between the pipeline platform and the cloud so that a job receives a credential only for the repository, branch and environment it runs for.

<a id="sec_1_2_4"></a>

### 1.2.4 Trust Boundaries in the Delivery Flow

**Definition.** A trust boundary in delivery is a point at which code, artefacts or decisions pass from one level of trust to another, for example from a contributor’s branch to the main branch, from a public registry to the build, or from the build to the production registry.

**Purpose.** Boundaries show where verification must happen, because nothing should cross from lower to higher trust unchecked.

**What it includes.** Typical boundaries and their checks: review and branch protection on merge; dependency policy at the build; provenance and signature verification at admission to production; approval for changes to the pipeline definition itself.

Each boundary in the delivery flow has its own check, as the table shows.

<a id="tbl-1-2"></a>



Table 1.2: Trust boundaries in the delivery flow and their checks

| Boundary | Check | What it stops |
|:---|:---|:---|
| Merge into a protected branch | Review and branch protection | Unreviewed or unauthorized changes to source |
| Dependencies entering the build | Dependency policy | Malicious, vulnerable or unapproved packages |
| Artifacts entering production | Provenance and signature verification at admission | Artifacts built outside the trusted pipeline |
| Changes to the pipeline definition | Separate approval | Tampering with the build itself |



**Why it is needed.** Controls placed away from boundaries check things that may still change afterwards. A scan of source code is of limited value if the build can fetch a different version.

A frequent gap is the boundary between the pipeline definition and the pipeline. If any contributor can change the workflow file that defines which secrets a job receives, branch protection on application code does not protect the secrets.

<a id="sec_1_2_5"></a>

### 1.2.5 Mapping the Delivery Attack Surface

**Definition.** A delivery attack surface map is a diagram and inventory of the delivery system’s components, identities, boundaries and the threats that apply to each.

**Purpose.** It turns delivery security from a list of tools into an architecture with known gaps.

**What it includes.** For each component: owner, who and what can change it, credentials it holds, boundaries it crosses, controls in place and the threat classes left untreated.

**Why it is needed.** Without a map, investment follows the most visible tools rather than the largest risks.

Mapping takes days, not months, if it starts from the paths to production of one product. A team can list every way a change reaches production, every credential involved and every person or system that can alter those paths; <a href="#sec-foundations-worked-example">Section 1.6</a> does exactly that for the retailer’s checkout.

**Example.** When the reference retailer first mapped the checkout’s delivery system, it found that production could be changed through four routes it had not listed: a manual deployment script still used during incidents, a scheduled job with a long-lived cloud key, a deployment tool’s administrator console reachable from the office network, and a workflow file that any of the 46 engineers with write access to the repositories could edit. None of the four was covered by the code review rules that the retailer considered its main delivery control.

> [!WARNING]
>
> ### Common Pitfall
>
> Protecting the code, not the path. Branch protection and code review are enforced on application code, while workflow files, build scripts, deployment tools and pipeline credentials can be changed by anyone with write access. Map every path to production and apply review and least privilege to each one, the pipeline definition included.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to manage the delivery system’s security.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each team secures its own pipeline | Few teams; strong engineers in each | Fits local needs; uneven controls and duplicated effort |
> | Shared delivery platform with built-in controls | Many teams; a platform team exists | Consistent controls once; platform becomes critical and attractive to attackers |
> | Production-grade governance of delivery tools | Delivery tools hold production credentials | Strong assurance; change processes slow tool evolution |

<a id="sec-shift-left-right"></a>

## 1.3 Shift Left, Shift Right

“Shift left” became the slogan of application security: find problems earlier, when they are cheaper to fix. It is half of the picture. Some problems can only be seen in production, and some early checks cost more than they return. This section places security activities along the delivery flow by the quality of the feedback they give. <a href="#fig-1-3">Figure 1.3</a> illustrates placing security checks along the delivery flow.



<a id="fig-1-3"></a>

![Placing security checks along the delivery flow](../../assets/diagrams/rendered/ch01-shift-left-right.png)

*Figure 1.3: Placing security checks along the delivery flow*



<a id="sec_1_3_1"></a>

### 1.3.1 The Economics of Early Feedback

**Definition.** Early feedback is information about a security problem delivered to the person who can fix it while the relevant change is still in their mind and not yet merged.

**Purpose.** It reduces the cost of a fix: no context switch, no rework of dependent code, no release to repeat.

**What it includes.** Linting and security hints in the editor, checks on pre-commit and pull request, threat modelling of a change before it is built.

**Why it is needed.** A defect fixed while the author is still working on the change costs minutes; the same defect found months later by a penetration test costs a ticket, a context switch, a fix, a retest and possibly a release.

The claim that defects cost orders of magnitude more to fix later is often quoted with precise multipliers whose original sources are weak. The direction is well established; the multiplier varies by organization. A delivery organization can measure its own: the median age of a security finding when fixed, split by where it was found.

<a id="sec_1_3_2"></a>

### 1.3.2 What Only Production Reveals

**Definition.** Shift right means placing security activities in or near production, where real configuration, data, traffic and attacks exist.

**Purpose.** It finds problems that early checks cannot see because the conditions do not exist before deployment.

**What it includes.** Configuration drift, exposed endpoints, real dependency versions in running images, abuse of business logic, behaviour under attack, and vulnerabilities disclosed after release in components already shipped.

**Why it is needed.** A component can be free of known vulnerabilities on the day it ships and critically vulnerable a week later without any change to the code. Only an inventory of what runs in production answers “are we affected?”.

Shift right is not a licence to skip earlier checks. It closes the feedback loop: findings in production become new tests, policies or requirements earlier in the flow, as <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> describes.

<a id="sec_1_3_3"></a>

### 1.3.3 Placing Activities by Feedback Quality

**Definition.** Feedback quality is the combination of how fast a check reports, how often it is right and how actionable its result is for the person who receives it.

**Purpose.** Placing each activity where its feedback quality is highest avoids both late discovery and noisy early checks that teams learn to ignore.

**What it includes.** Fast, precise checks early (secrets detection, known-bad patterns, dependency policy); slower or noisier checks on merge or nightly (deep static analysis, dynamic scans); checks that need a running system in test or production (authenticated dynamic testing, configuration verification); and human activities where judgement is needed (threat modelling, review of sensitive changes).

**Why it is needed.** A check with a high false-positive rate placed on every commit trains engineers to dismiss findings, which is worse than running it less often.

<a id="tbl-1-3"></a>



Table 1.3: Where each security activity gives the best feedback

| Activity | Best placement | Why there |
|:---|:---|:---|
| Secrets detection | Pre-commit and pull request | Fast, precise; a pushed secret must be rotated |
| Dependency policy | Pull request and build | Blocks before the component spreads |
| Deep static analysis | Pull request (incremental) and nightly (full) | Full scans too slow for every change |
| Authenticated dynamic testing | Test environment after deployment | Needs a running system and test users |
| Runtime and exposure monitoring | Production | Only production has real configuration and traffic |



<a id="sec_1_3_4"></a>

### 1.3.4 Feedback Loops Between Production and Development

**Definition.** A security feedback loop turns a finding at one point of the flow into a prevention or detection earlier in the flow.

**Purpose.** It makes the delivery system learn, so that the same class of problem is not found twice in the same place.

**What it includes.** A finding in production leads to a new test, a policy, a template change or a requirement; an incident leads to a detection and to a design change; a penetration test finding leads to a static analysis rule.

**Why it is needed.** Without loops, findings are fixed one by one and the same mistakes recur in new services.

The most valuable loop is the one from incident to template. A flaw found in one service often exists in every service generated from the same template, so the fix belongs in the template and the check in the pipeline.

<a id="sec_1_3_5"></a>

### 1.3.5 Avoiding Shift-Left Overload

**Definition.** Shift-left overload is the state in which so many security checks run on developer workstations and pull requests that they slow delivery and produce more findings than teams can triage.

**Purpose.** Naming it gives teams permission to remove or move checks rather than add more.

**What it includes.** Signs: pull request checks that take longer than the build; findings that nobody triages; engineers who bypass hooks; duplicate findings from overlapping tools.

**Why it is needed.** Every added check spends developer attention, which is the scarcest resource of a delivery organization.

The remedy is a budget. A delivery organization can decide, for example, that security checks on a pull request may add at most five minutes and must have a false-positive rate low enough that a finding is fixed or explicitly dismissed in most cases. Checks that do not fit the budget run later, on merge or nightly.

**Example.** The reference retailer’s storefront team had six security tools on every pull request, which together added 18 minutes to each run and produced about 40 findings a week, of which fewer than five were fixed. The team moved full static analysis and container scanning to the merge to main and a nightly run, kept secrets detection, dependency policy and incremental static analysis on the pull request, and added a weekly review of the nightly results. Pull request checks fell to four minutes, and the share of findings fixed or explicitly accepted rose from about one in ten to about four in five within a quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> Shift left as a slogan. Every scanner is moved to the pull request because earlier is better. The pipeline slows, false positives multiply and engineers stop reading results. Place each check by its speed, precision and actionability, and give security checks an explicit time and noise budget.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where a slow or noisy security check runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | On every pull request, blocking | Precise check; severe and common flaw class | Fast fix; delays every change |
> | On merge or nightly, reported | Slow or noisy check; findings triaged in batches | No delivery delay; fixes come later |
> | In test or production, monitored | Needs a running system or real configuration | Finds what code checks cannot; fixes are reactive |

<a id="sec-secure-by-design-default"></a>

## 1.4 Secure by Design and by Default

Security that depends on every engineer making the right choice every time fails at scale. Secure by design and secure by default move the right choice into the design of products, frameworks and platforms. This section explains the principles and what they demand of a delivery organization. <a href="#fig-1-4">Figure 1.4</a> shows the path from secure by design principles to the paved road.



<a id="fig-1-4"></a>

![From secure by design principles to the paved road](../../assets/diagrams/rendered/ch01-secure-defaults.png)

*Figure 1.4: From secure by design principles to the paved road*



<a id="sec_1_4_1"></a>

### 1.4.1 Secure by Design Principles

**Definition.** Secure by design is the principle that products are designed from the start so that whole classes of vulnerabilities cannot occur or are made unlikely, and that the manufacturer, not the customer, carries the burden of security.

**Purpose.** It shifts security from patching individual flaws to removing their causes.

**What it includes.** The principles published by CISA and partner agencies in 2023: take ownership of customer security outcomes, embrace radical transparency and accountability, and build organizational structure and leadership to achieve these goals. In engineering terms: eliminate vulnerability classes, for example through memory-safe languages or parameterized queries by construction; provide secure defaults; and publish vulnerability information openly.

**Why it is needed.** The same classes of flaws, such as injection and memory corruption, have been reported for decades. Fixing them one at a time has not reduced their share of vulnerabilities.

The *Software Architecture Handbook* applies secure-by-design thinking to software structure in [Section 18.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-threat-modeling); this section focuses on what a delivery organization must provide so that teams can design securely without being security experts.

<a id="sec_1_4_2"></a>

### 1.4.2 Secure Defaults in Products and Platforms

**Definition.** A secure default is a setting or behaviour that is secure without any action by the user, administrator or developer, and that requires a deliberate, visible action to weaken.

**Purpose.** It makes the easy path the secure path, so that security does not depend on diligence.

**What it includes.** For products: no default passwords, multi-factor authentication available without extra cost, logging on by default, least-privilege roles. For internal platforms: service templates with authentication and authorization wired in, encrypted connections by default, deny-by- default network policy, and secrets injected at runtime rather than stored in configuration.

**Why it is needed.** Most misconfigurations are defaults left unchanged. A default that must be turned on is, in practice, off for a large share of deployments.

Defaults also need a clear, logged way to deviate. If weakening a default requires an undocumented workaround, teams will find one that nobody can see.

<a id="sec_1_4_3"></a>

### 1.4.3 Eliminating Vulnerability Classes

**Definition.** Class elimination is the removal of the conditions that allow a whole category of vulnerability, rather than the detection and fixing of individual instances.

**Purpose.** It yields lasting reductions in risk and in the work of finding and fixing flaws.

**What it includes.** Memory-safe languages for new components; frameworks whose interfaces make injection impossible by construction, such as query builders that never concatenate strings; automatic output encoding in templates; centralized authorization checks; and typed interfaces that reject malformed input.

**Why it is needed.** Detection-based approaches never reach zero: tools miss instances and new code introduces new ones. Class elimination changes the default outcome.

Class elimination is a design decision with costs: migration, retraining and sometimes performance. <a href="ch05-secure-coding-practices.md#sec-secure-coding-practices">Chapter 5</a> discusses memory safety and language choice; <a href="ch05-secure-coding-practices.md#sec-secure-coding-worked-example">Section 5.6</a> shows the removal of a class of injection bugs from the retailer’s services.

<a id="sec_1_4_4"></a>

### 1.4.4 Paved Roads and Golden Paths

**Definition.** A paved road (also called a golden path) is a supported, documented and pre-secured way of building and running a common kind of software, offered by a platform team.

**Purpose.** It makes security a by-product of using the supported path, and concentrates security expertise in the platform rather than in every team.

**What it includes.** Service templates, a standard pipeline, approved base images, pre-configured security checks, standard logging and deployment to a hardened platform, with a documented way to leave the road when needed.

**Why it is needed.** Teams adopt what is easiest. If the secure path is also the fastest path to production, most teams take it without being asked.

The *Enterprise Architecture Handbook* treats paved roads as an enterprise governance mechanism in [Section 6.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads); <a href="ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">Chapter 23</a> of this book shows how to measure their adoption and their effect on security outcomes.

<a id="sec_1_4_5"></a>

### 1.4.5 Secure by Default Under the Cyber Resilience Act

**Definition.** The Cyber Resilience Act (<span data-source="eu-regulation-2024-2847">Regulation (EU) 2024/2847</span>) sets essential cybersecurity requirements for products with digital elements placed on the EU market, including that they are made available with a secure-by-default configuration.

**Purpose.** It turns secure-by-design expectations into legal obligations for manufacturers.

**What it includes.** Security requirements for the product (Annex I, Part I), such as no known exploitable vulnerabilities at release, secure default configuration, protection against unauthorized access and security updates; and vulnerability handling requirements (Annex I, Part II), such as an SBOM, coordinated vulnerability disclosure and free security updates. Reporting of actively exploited vulnerabilities applies from 11 September 2026; most other obligations apply from 11 December 2027.

**Why it is needed.** Any organization that places software products, including mobile apps and connected devices, on the EU market must be able to show it meets these requirements.

<a href="ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">Chapter 3</a> turns the essential requirements into backlog items, <a href="ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">Chapter 21</a> covers reporting and <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> conformity assessment.

**Example.** The reference retailer sells its own-brand smart kitchen scales and a loyalty mobile app, both products with digital elements. Its product security assessment found that the scales’ companion app shipped with debug logging on and that the devices accepted unsigned firmware. The retailer changed the defaults in the next release, required signed firmware and added both products’ release criteria to the secure-by-default checklist that its delivery teams apply.

> [!WARNING]
>
> ### Common Pitfall
>
> Secure by documentation. The secure configuration exists, but only as a hardening guide that users or teams must follow. Most deployments keep the defaults. Ship the secure configuration as the default and make every weakening explicit and visible.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to address a recurring vulnerability class.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Detect and fix instances | Class is rare; elimination too costly | Low upfront cost; recurring findings |
> | Secure framework or template default | Many services share the stack | Removes most instances; needs adoption and migration |
> | Language or platform change | Class is severe and frequent, such as memory corruption | Lasting elimination; long migration and retraining |

<a id="sec-shared-responsibilities"></a>

## 1.5 Shared Responsibilities Across Teams

Secure delivery involves product teams, the platform team, security specialists and suppliers. When responsibilities are implicit, each assumes another covers a control. This section divides them. <a href="#fig-1-5">Figure 1.5</a> shows shared responsibilities gathered in one responsibility matrix.



<a id="fig-1-5"></a>

![Shared responsibilities gathered in one responsibility matrix](../../assets/diagrams/rendered/ch01-raci.png)

*Figure 1.5: Shared responsibilities gathered in one responsibility matrix*



<a id="sec_1_5_1"></a>

### 1.5.1 Product Teams

**Definition.** Product teams, often stream-aligned teams, own the code, configuration and data of the services they build and run.

**Purpose.** Ownership by the team that changes the software puts security decisions where the knowledge is.

**What it includes.** Security requirements and acceptance criteria for their changes; threat models of their services and changes; fixing findings in their code and dependencies within agreed targets; reviewing each other’s changes; and running their services’ security configuration.

**Why it is needed.** No central team can understand every service well enough to secure it. Teams that do not own security for their code treat it as someone else’s problem.

Ownership does not mean expertise in every topic. A product team should know its threats and the secure path; it should not need to design a signing infrastructure. That belongs to the platform.

<a id="sec_1_5_2"></a>

### 1.5.2 Platform Teams

**Definition.** Platform teams build and run the internal developer platform: source control, pipelines, registries, runtime platforms and the paved roads on top of them.

**Purpose.** They provide security controls once, for all teams, and make them part of the default path.

**What it includes.** Pipeline and runner security; pipeline identity and secrets; artifact signing and provenance; dependency proxies and curated registries; hardened base images; admission control; the integration of security tools into the standard pipeline; and the evidence those controls produce.

**Why it is needed.** Controls implemented by each team separately drift apart and are rarely maintained. Platform controls are consistent, but the platform becomes a high-value target, which <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> addresses.

The *Software Architecture Handbook* describes team types and interaction modes in [Section 24.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-team-topologies); a platform team offering security controls “as a service” is one of the most effective of these interactions for security.

<a id="sec_1_5_3"></a>

### 1.5.3 Product Security and Application Security Teams

**Definition.** The product security team (also called application security) is the group of security specialists who set secure delivery standards, provide expertise and tools, and assure that delivery is secure.

**Purpose.** It concentrates scarce expertise and keeps an independent view of risk.

**What it includes.** Standards and requirements; threat modelling facilitation for high-risk changes; tool selection and tuning with the platform team; triage support; penetration testing and bug bounty management; the product security incident response team (PSIRT); training and the champions programme; and programme metrics.

**Why it is needed.** Without specialists, teams lack the depth to judge high-risk designs and the programme lacks direction. The role of the product security engineer is described in the front matter.

A common ratio in surveys is one application security specialist for many tens of developers. At that ratio, specialists cannot review everything; their leverage comes from standards, platforms, champions and the right review depth for each change.

<a id="sec_1_5_4"></a>

### 1.5.4 Suppliers and Open-Source Communities

**Definition.** Suppliers are external parties whose software, services or components become part of the delivered product: commercial vendors, contractors, managed service providers and open-source projects.

**Purpose.** Recognizing their share of the product makes their security a managed risk rather than an unknown.

**What it includes.** Contractual security requirements and SBOMs from commercial suppliers; secure development requirements for contractors; selection and monitoring of open-source projects; and the organization’s own contributions back to projects it depends on.

**Why it is needed.** In a typical modern service, most of the code that runs was written by someone else. The organization remains responsible for the product as a whole.

Open-source projects are not suppliers in the contractual sense: they owe their users nothing. <a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a> treats them as components to select, pin, monitor and, where they matter, support.

<a id="sec_1_5_5"></a>

### 1.5.5 A Responsibility Matrix for Secure Delivery

**Definition.** A secure delivery responsibility matrix assigns each delivery control to the team responsible for implementing it, the team accountable for its outcome, and the teams consulted or informed.

**Purpose.** It removes gaps and overlaps in control ownership.

**What it includes.** One row per control or activity, one column per team, using RACI letters, and a link to the evidence that the control works.

**Why it is needed.** Audits and incidents regularly find controls that every team believed another team owned.

<a id="tbl-1-4"></a>



Table 1.4: Responsibility matrix for secure delivery

| Control or activity | Product team | Platform team | Product security |
|:---|:---|:---|:---|
| Threat model of a service | R, A | C | C (facilitates high risk) |
| Pipeline security and identity | I | R, A | C |
| Fixing code and dependency findings | R, A | C (base images) | C |
| Security tool selection and tuning | C | R | A |
| Vulnerability disclosure and advisories | C | I | R, A |



**Example.** The reference retailer wrote its first secure delivery responsibility matrix after a review found that nobody had rotated a signing key in three years: the platform team thought key management belonged to security, and security thought it belonged to the platform. The matrix assigned signing infrastructure to the platform team (responsible and accountable) with product security consulted, and every row of the matrix now links to the dashboard or record that shows the control working.

> [!WARNING]
>
> ### Common Pitfall
>
> Responsibility given to everyone. “Security is everyone’s responsibility” is true and assigns nothing. Every control ends up with everyone and therefore with no one. Name one accountable team per delivery control and record where its evidence lives.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where delivery security controls are implemented.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In each product team | Few teams; heterogeneous stacks | High autonomy; inconsistent controls |
> | In the platform, offered as defaults | Shared stack; platform team with capacity | Consistent and cheap per team; platform is a dependency |
> | By the security team, centrally operated | Strong compliance need; small delivery organization | Independent control; bottleneck and weak ownership by teams |

<a id="sec-foundations-worked-example"></a>

## 1.6 Worked Example — Baseline of the Checkout Delivery System

**Context and constraints.** The reference retailer’s checkout is built by five stream-aligned teams (storefront, checkout, order, payments and customer accounts) and a platform team of eight. About 40 repositories hold 60 deployable services and libraries in two language families: a JVM language for back-end services and TypeScript for the storefront and its back end for front end. Code is hosted on a cloud source control service; builds run on a mix of hosted runners and self-hosted runners in the primary cloud; services run on managed Kubernetes. The checkout deploys about 120 times a week and must stay available during the annual sale, when traffic peaks at 1,500 orders per second. After a competitor disclosed a breach through a stolen pipeline token, the chief information security officer asked for a baseline of the checkout delivery system within six weeks, without stopping delivery.

**Alternatives considered.** Three ways to establish the baseline were compared.

<a id="tbl-1-5"></a>



Table 1.5: Options considered for the baseline of the checkout delivery system

| Option | Approach | Main drawback |
|:---|:---|:---|
| Tool-driven scan | Run commercial scanners on all repositories and report findings | Measures code, not the delivery system; thousands of findings, no priorities |
| Framework assessment | Assess every <span data-source="nist-2022-secure-software-development">SSDF</span> practice for the checkout | Thorough but slow; little technical depth on pipelines |
| Attack surface map plus targeted checks | Map paths to production, then check each against the four assurances | Depends on access to platform engineers’ time |



**Outcome.** The retailer chose the attack surface map with targeted checks, run by two product security engineers with one platform engineer for half their time. They mapped every path from a change to production and checked each against the four assurances. The baseline found 14 long-lived cloud credentials stored as pipeline secrets, three self-hosted runners shared across repositories that kept state between jobs, workflow files editable by every engineer with write access, branch protection on 27 of 40 repositories, no SBOM or provenance for any artefact, and a dependency policy that existed only as a wiki page. On the positive side, all services used the shared service template, which already enforced authentication and structured logging. The team ranked the gaps by the threat classes of <a href="#sec-delivery-attack-surface">Section 1.2</a> and produced a 12-month plan: federation for all pipeline identities and ephemeral runners first, then branch and workflow protection, then a curated registry, SBOM and provenance. <a href="#fig-1-6">Figure 1.6</a> shows paths to production in the checkout delivery system.



<a id="fig-1-6"></a>

![Paths to production in the checkout delivery system](../../assets/diagrams/rendered/ch01-checkout-delivery-paths.png)

*Figure 1.6: Paths to production in the checkout delivery system*



**Costs and measures.** The baseline took 5 weeks and about 60 person-days. The 12-month plan was estimated at about 0.6 million euros, mostly platform engineering time. Four measures were chosen and reported monthly to the chief information security officer: the number of long-lived credentials in pipelines (14 at baseline), the share of repositories with branch protection (27 of 40) and with protected workflow files (none), the share of production artefacts with provenance (none) and the median time to fix a critical dependency vulnerability in production (31 days at baseline).

**Failure scenario.** The first measure was met on paper within two months: all 14 credentials were moved from pipeline secrets to the cloud secrets manager. A follow-up review showed that the pipelines now read the same long-lived credentials from the secrets manager at the start of each job, so an attacker able to run a job could still obtain them. The measure counted where credentials were stored, not whether they were long-lived. The retailer redefined it as “pipeline identities without a short-lived federated credential”, which reset the count to 14, and completed federation in the following quarter.

> [!NOTE]
>
> ### Review Checklist — Secure Software Delivery Foundations
>
> - □ Every path from a change to production is mapped, including manual and emergency paths.
> - □ The four assurances (what we wrote, what we used, how we built it, what we shipped) are assessed for each product.
> - □ Pipeline identities are inventoried and use short-lived federated credentials.
> - □ Changes to pipeline definitions require the same review as production code.
> - □ Each security check is placed by speed, precision and actionability, within a time budget.
> - □ Secure defaults are shipped in templates and products, with visible, logged deviations.
> - □ Every delivery control has one accountable team and a link to its evidence.

*Developed as a case:* [Baseline and plan of the secure delivery programme](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/delivery-baseline/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Building security into software is an old idea; what has changed is the shape of the delivery process it must be built into.
- The systems that build software hold the keys to production and the power to change what runs there, so the delivery system is itself an attack surface.
- Shift left finds problems earlier, but it is only half of the picture; some checks belong later, in test or production.
- Secure by design and by default move the right choice into products, frameworks and platforms instead of relying on every engineer every time.
- When responsibilities between product teams, platform, security specialists and suppliers are implicit, each assumes another covers a control.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  What are the trade-offs between a phase-based SDL with gates, continuous checks with risk-based review and an outcome framework such as the <span data-source="nist-2022-secure-software-development">SSDF</span> (<a href="#sec-secure-sdlc-to-delivery">Section 1.1</a>)?
2.  Why is the delivery system an attack surface, and how can its security be managed (<a href="#sec-delivery-attack-surface">Section 1.2</a>)?
3.  Where should a slow or noisy security check run, and what does each choice cost (<a href="#sec-shift-left-right">Section 1.3</a>)?
4.  When is a secure framework default or a platform change a better answer to a recurring vulnerability class than fixing instances (<a href="#sec-secure-by-design-default">Section 1.4</a>)?
5.  In the checkout delivery baseline, why did moving credentials into the secrets manager not reduce the risk, and how was the measure redefined (<a href="#sec-foundations-worked-example">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- National Institute of Standards and Technology. *Secure Software Development Framework (SSDF) Version 1.1*, SP 800-218. 2022.
- National Institute of Standards and Technology. *Secure Software Development Framework (SSDF) Version 1.2*. NIST Special Publication 800-218r1, initial public draft, 2025.
- Cybersecurity and Infrastructure Security Agency and partner agencies. *Secure by Design: Shifting the Balance of Cybersecurity Risk*. 2023.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).
- Janca, T. *Alice and Bob Learn Application Security*. Wiley, 2020.
- Johnsson, D. B., Deogun, D. and Sawano, D. *Secure by Design*. Manning, 2019.
- Adkins, H., Beyer, B., Blankinship, P., Lewandowski, P., Oprea, A. and Stubblefield, A. *Building Secure and Reliable Systems*. O’Reilly, 2020.
- Kohnfelder, L. *Designing Secure Software: A Guide for Developers*. No Starch Press, 2021.
- Cybersecurity and Infrastructure Security Agency and Federal Bureau of Investigation. *Product Security Bad Practices*. Version 2, CISA, 2025.

<!-- /library -->

---

← [The Product Security Engineer Role](../front-matter/product-security-engineer-role.md) · [Contents](../../README.md) · [2. Secure Development Programmes and Maturity](ch02-secure-development-programmes-and-maturity.md) →
