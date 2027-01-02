← [15. Securing the CI/CD System](ch15-securing-the-ci-cd-system.md) · [Contents](../../README.md) · [17. Policy as Code and Guardrails](ch17-policy-as-code-and-guardrails.md) →

<a id="sec-iac-security"></a>

# 16. Infrastructure as Code Security

Most infrastructure in a modern delivery organization is created from code: networks, accounts, clusters, databases, queues, identity policies and the pipelines themselves are described in declarative files and applied by tools. This brings infrastructure into the delivery system, with the same benefits as for application code: review, testing, history and repeatability. It also brings the same risks, and some new ones. A single misconfigured module can expose storage to the internet in every account that uses it; a state file can hold every database password in plain text; a pipeline that applies infrastructure changes holds the power to delete production. This chapter covers security for infrastructure as code (IaC): the threats and common misconfigurations, scanning and testing, drift and immutable change, secure modules that make the right configuration the easy one, and the protection of state and secrets. It extends the infrastructure automation overview in [Section 12.5.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_5_1) and the move from gates to guardrails in [Section 18.4.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch18-enterprise-architecture-governance.md#sec_18_4_1), and applies to the landing zones described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-secure-landing-zones).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Cloud misconfigurations, such as public storage or open security groups, appear in audits and incidents.
> - Infrastructure is partly code and partly changed by hand in consoles.
> - Each team writes its own infrastructure code for the same resources.
> - State files are stored without encryption or with broad access.
> - Pipelines that apply infrastructure changes hold administrator credentials for all environments.

> [!TIP]
>
> ### Key Takeaway
>
> Make infrastructure changes flow only through reviewed code and pipelines: scan and test IaC on every change, detect and remove drift, offer secure, versioned modules that teams prefer to writing their own, protect state as a secret store, and give apply pipelines narrowly scoped, federated identities.

<a id="sec-iac-threats"></a>

## 16.1 IaC Threats and Misconfigurations

Infrastructure code can be wrong in ways that application code cannot: one line can make a database public, grant administrator rights to every workload or disable logging for an account. This section describes the main threats and the most common misconfigurations. <a href="#fig-16-1">Figure 16.1</a> shows apply pipelines separated by layer.



<a id="fig-16-1"></a>

![Apply pipelines separated by layer](../../assets/diagrams/rendered/ch16-apply-layers.png)

*Figure 16.1: Apply pipelines separated by layer*



<a id="sec_16_1_1"></a>

### 16.1.1 Why Misconfiguration Dominates

**Definition.** A cloud misconfiguration is an infrastructure setting that weakens security relative to the organization’s intent or standards, such as public access, excessive permissions or disabled logging.

**Purpose.** Understanding why misconfigurations are common shows where IaC controls should focus.

**What it includes.** Defaults that favour ease over security in some services; complex permission models; many settings per resource; copy-paste of examples from documentation and forums; and changes made under time pressure.

**Why it is needed.** Industry reports and public incidents have consistently shown misconfiguration as a leading cause of cloud data exposure, more often than exploited software vulnerabilities.

IaC both helps and hurts here. It helps because configurations are visible, reviewable and testable before they are applied. It hurts because a mistake in a widely reused module or template is replicated everywhere, at the speed of automation. The controls in this chapter aim to keep the benefits while catching mistakes before they spread.

<a id="sec_16_1_2"></a>

### 16.1.2 Common Misconfigurations

**Definition.** Common misconfigurations are the recurring categories of insecure settings found in cloud and platform infrastructure.

**Purpose.** A list of common misconfigurations gives scanning, review and module design a concrete target.

**What it includes.** Storage buckets or blobs readable or writable publicly; network rules open to the internet on administrative ports; databases with public endpoints; encryption disabled or using provider-managed keys where customer-managed keys are required; logging and monitoring disabled; identity policies with wildcards; workloads with administrator roles; missing backups or retention; and Kubernetes clusters with public control planes.

Each common misconfiguration has a check that catches it before apply, as the table shows.

<a id="tbl-16-1"></a>



Table 16.1: Common infrastructure misconfigurations and their checks

| Misconfiguration | Risk | Check |
|:---|:---|:---|
| Publicly readable or writable storage | Data exposure or tampering | Block public access settings |
| Administrative ports open to the internet | Direct attack on management interfaces | Deny rules for administrative ports from any address |
| Databases with public endpoints | Data exposure | Require private endpoints |
| Missing customer-managed keys where required | Weaker control of encryption | Require the approved key type by data class |
| Identity policies with wildcards | Excessive privilege | Reject wildcard actions and resources |
| Logging disabled | Attacks go unseen | Require logging on supported resources |



**Why it is needed.** Most of these can be detected automatically, and most can be prevented by secure defaults in modules.

The <span data-source="cis-benchmarks">CIS Benchmarks</span> for cloud providers and Kubernetes describe recommended configurations in detail and are the basis for many scanning rule sets. The organization’s own standards, derived from its security architecture, add specific requirements, such as which regions may be used, which encryption keys are required and which logging destinations must receive events.

Misconfigurations also cluster by service. Storage and identity policies account for a large share of serious findings in most cloud estates, because they combine powerful defaults with complex options. Starting with the few resource types that hold sensitive data or grant access, rather than trying to cover every service at once, gives the fastest reduction in real exposure and builds the rule sets and modules that later work extends.

<a id="sec_16_1_3"></a>

### 16.1.3 Threats to the IaC Pipeline

**Definition.** IaC pipeline threats target the code, tools, modules and pipelines that create infrastructure, rather than the infrastructure itself.

**Purpose.** Recognizing these threats extends supply chain thinking to infrastructure.

**What it includes.** Malicious or vulnerable third-party modules and providers; compromised IaC tools or plug-ins; changes to infrastructure code that bypass review; pipelines with excessive privileges; state file theft or tampering; and injection of values into plans through variables.

**Why it is needed.** An attacker who can change infrastructure code or the pipeline that applies it can create backdoor accounts, open networks or exfiltrate data, with changes that look like routine infrastructure work.

Third-party modules and providers are dependencies in the sense of [Chapter 12](ch12-dependency-management.qmd). A provider plug-in runs with the credentials of the apply pipeline, which may be administrator credentials for an entire cloud organization. Pinning providers and modules by version and hash, mirroring them internally and reviewing updates applies the same controls as for application dependencies, at higher privilege.

<a id="sec_16_1_4"></a>

### 16.1.4 Privilege of the Apply Pipeline

**Definition.** The apply pipeline is the automation that executes infrastructure changes against real environments, using credentials with permission to create, change and delete resources.

**Purpose.** Understanding the apply pipeline’s privilege shows why it must be among the most protected parts of the delivery system.

**What it includes.** Credentials for each environment and account; permissions to change identity policies, networks and security settings; the ability to delete resources and data; and access to state files containing secrets.

**Why it is needed.** An apply pipeline with organization-wide administrator rights is a single point of compromise for the entire cloud estate.

Scoping is the main control. Rather than one pipeline with administrator rights everywhere, apply pipelines should be split by environment and by layer: a pipeline for the landing zone and identity, owned by the platform team, with the highest protection; pipelines for shared services; and pipelines for application infrastructure, owned by teams, with permissions limited to their own resources. Federation, as described in [Chapter 15](ch15-securing-the-ci-cd-system.qmd), with trust policies requiring the protected branch and the right workflow, prevents others from using these identities.

<a id="sec_16_1_5"></a>

### 16.1.5 Destructive Changes

**Definition.** Destructive changes are infrastructure changes that delete or replace resources, potentially losing data or availability.

**Purpose.** Controls on destructive changes protect against both mistakes and attackers using IaC to cause harm.

**What it includes.** Plan review that highlights deletions and replacements; protection flags on critical resources such as databases and key vaults; separation between plan and apply with approval for destructive changes; organization policies that prevent deletion of logging, backup and security resources; and backups that IaC cannot delete.

**Why it is needed.** A mistaken or malicious change can delete a production database or a backup vault in seconds, and IaC makes it easy to do at scale.

The resilience design of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-ransomware-resilient-design) protects logging, security and backup accounts with organization policies and two-person controls, precisely so that a compromised pipeline or administrator cannot delete them. IaC pipelines should not have the rights to remove those protections. This is defence in depth: even if the pipeline is fully compromised, the most critical resources survive.

**Example.** The reference retailer scanned its checkout cloud accounts against the <span data-source="cis-benchmarks">CIS Benchmarks</span> and its own standards. It found 212 misconfigurations, of which 31 were rated high, including three storage buckets with public read access used for marketing assets, an administrative port open to the internet on a forgotten test instance and 19 workloads with broad administrator roles. Of the high findings, 24 traced to two shared templates copied across teams. The apply pipelines for checkout used one role with administrator rights across all checkout accounts.

> [!WARNING]
>
> ### Common Pitfall
>
> One pipeline to rule them all. A single infrastructure pipeline applies every change in every account with administrator credentials. A compromised module or a stolen pipeline identity gives control of the entire cloud estate. Split apply pipelines by layer and environment, scope their identities, and protect logging, backup and security resources with organization policies they cannot change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how apply pipelines are scoped.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One pipeline, broad rights | Small estate; one platform team | Simple; single point of compromise |
> | Per environment | Several environments; shared ownership | Contains blast radius by environment |
> | Per layer and environment | Landing zone, shared services and team infrastructure | Strongest isolation; more pipelines to manage |

<a id="sec-scanning-iac"></a>

## 16.2 Scanning and Testing IaC

Infrastructure code can be checked before it is applied, which is far cheaper than finding problems in running infrastructure. This section covers static scanning of IaC, plan-based checks, testing infrastructure behaviour and how to integrate these into the delivery flow. <a href="#fig-16-2">Figure 16.2</a> shows checks on an infrastructure change from source to runtime.



<a id="fig-16-2"></a>

![Checks on an infrastructure change from source to runtime](../../assets/diagrams/rendered/ch16-iac-checks.png)

*Figure 16.2: Checks on an infrastructure change from source to runtime*



<a id="sec_16_2_1"></a>

### 16.2.1 Static Scanning of IaC

**Definition.** Static IaC scanning analyses infrastructure code files for insecure configurations without applying them, using rule sets based on benchmarks and organizational standards.

**Purpose.** Static scanning finds misconfigurations in pull requests, before they reach any environment.

**What it includes.** Scanners for the IaC languages in use, such as declarative cloud templates, configuration languages and Kubernetes manifests; rule sets aligned with the <span data-source="cis-benchmarks">CIS Benchmarks</span> and internal standards; custom rules for organization-specific requirements; results in the pull request on changed lines; and baselines for existing findings.

**Why it is needed.** Most common misconfigurations are visible in code and can be caught automatically.

The practices of [Chapter 7](ch07-static-and-composition-analysis.qmd) apply directly: curated rule sets, custom rules, reporting on changed code, baselines, suppressions with reasons and gates on high-confidence conditions. Open source scanners for IaC are mature and widely used (labelled examples include several projects that support multiple IaC languages). As with application code, the value comes from tuning and integration rather than from the choice of tool.

Scanning infrastructure code also finds problems that are not security misconfigurations in the narrow sense but matter for security operations: resources without owner or data classification tags, logs sent to the wrong destination, or retention shorter than the organization’s standard. Tags in particular drive routing of findings, cost reporting and incident response, so a rule that every resource carries an owner and a classification pays for itself many times over.

<a id="sec_16_2_2"></a>

### 16.2.2 Plan-Based Checks

**Definition.** Plan-based checks evaluate the planned changes produced by an IaC tool, which show the exact resources and attributes that will be created, changed or deleted, against policy.

**Purpose.** Plan checks see the resolved configuration, including values from variables and modules, which static scanning of source may miss.

**What it includes.** Generation of a machine-readable plan in the pipeline; policy evaluation on the plan with a policy engine; checks for prohibited resource types, regions, public exposure and missing encryption; detection of destructive changes; and results attached to the pull request.

**Why it is needed.** Configurations assembled from modules and variables may only become insecure when values are combined; the plan shows the final result.

Plan checks are where policy as code, the subject of <a href="ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a>, meets infrastructure. A policy such as “no storage may be publicly readable unless it is tagged as a public website and in the designated account” is easier to express and verify on the plan than on source files. Plans may contain sensitive values, so they should be handled with the same care as state, discussed in <a href="#sec-state-secrets">Section 16.5</a>.

<a id="sec_16_2_3"></a>

### 16.2.3 Testing Infrastructure Behaviour

**Definition.** Infrastructure testing verifies that infrastructure, once created, behaves as intended, for example that a network blocks traffic it should block or that a role cannot perform actions it should not.

**Purpose.** Behavioural tests catch problems that configuration checks cannot see, such as interactions between resources.

**What it includes.** Tests of modules in ephemeral environments; network reachability tests; permission tests that attempt forbidden actions; checks that logs and alerts are produced; and compliance tests against running infrastructure.

**Why it is needed.** A configuration can look correct and still allow unintended access through a combination of rules, policies and defaults.

Module tests are the most valuable investment here. When the platform team publishes a module, tests that create it in a sandbox account, check that storage is private, that encryption uses the right keys and that logs flow to the central account, then destroy it, give confidence to every team that uses the module. These tests run on every module change, as unit tests do for libraries.

<a id="sec_16_2_4"></a>

### 16.2.4 Kubernetes and Platform Configuration

**Definition.** Platform configuration includes Kubernetes manifests, Helm charts and similar descriptions of workloads and platform settings, which carry security-relevant settings such as privileges, network policies and resource limits.

**Purpose.** Scanning and policy for platform configuration prevent insecure workloads from being deployed.

**What it includes.** Checks for privileged containers, host access, missing resource limits, missing network policies, writable root file systems and use of default service accounts; validation of manifests against Kubernetes security standards such as the <span data-source="kubernetes-pod-security-standards">Pod Security Standards</span>; and admission policies that enforce the same rules at deployment.

**Why it is needed.** Insecure workload settings allow container escapes, lateral movement and resource exhaustion.

The same rules should run in two places: in the pull request, for fast feedback, and at admission, for enforcement, as described for artefact verification in [Chapter 13](ch13-build-integrity-and-provenance.qmd). Writing rules once in a shared policy repository and evaluating them in both places avoids drift between what the pipeline checks and what the cluster enforces. <a href="ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">Chapter 18</a> covers Kubernetes delivery security in more depth.

<a id="sec_16_2_5"></a>

### 16.2.5 Integrating IaC Checks in the Flow

**Definition.** IaC check integration places scanning, plan checks and tests in the delivery flow for infrastructure changes, with gates proportionate to risk.

**Purpose.** Integration makes secure infrastructure the default outcome of the normal process.

**What it includes.** Static scanning on every pull request; plan generation and policy checks before approval; module tests on module changes; blocking gates for high-confidence, high-impact conditions such as public storage or administrator roles; and advisory findings for the rest.

Each IaC check runs at the point where its input exists, as the table summarizes.

<a id="tbl-16-2"></a>



Table 16.2: Where each infrastructure-as-code check runs

| Stage | Check | Mode |
|:---|:---|:---|
| Pull request | Static scan of IaC source | Blocking for high-confidence, high-impact rules |
| Before approval | Plan generation and policy checks on the plan | Blocking for conditions such as public storage or administrator roles |
| Module change | Module tests in ephemeral environments | Blocking for the module’s release |
| Running environment | Drift detection and configuration monitoring | Alerts and reconciliation |



**Why it is needed.** Checks run outside the flow, such as periodic audits, find problems after they are deployed.

Gates for infrastructure can often be stricter than for application code, because the conditions are clearer and the impact larger. “No new public storage outside the designated account” and “no new wildcard identity policies” are unambiguous and high impact. As always, an exception path with recorded approval and expiry is needed for legitimate cases, such as a public website bucket.

**Example.** The reference retailer added static IaC scanning and plan-based policy checks to all checkout infrastructure repositories through the shared baseline workflow. Five conditions blocked merges: public storage outside the website account, administrative ports open to the internet, unencrypted databases, wildcard identity policies and disabled audit logging. In the first quarter, the gates blocked 27 changes, all true positives, and two exceptions were approved for public marketing assets.

> [!WARNING]
>
> ### Common Pitfall
>
> Scanning only the source. IaC scanning runs on source files, but the insecure value comes from a variable or a module default and is visible only in the plan. The scan passes and public storage is created. Check plans as well as source, test modules in sandboxes, and enforce platform rules again at admission.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where IaC policy is evaluated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Static scan of source only | Simple templates; early adoption | Fast; misses resolved values |
> | Source scan plus plan checks | Modules and variables in use | Sees final configuration; plan handling needed |
> | Source, plan and runtime compliance | Regulated estate; drift possible | Complete coverage; most tooling |

<a id="sec-drift-immutable"></a>

## 16.3 Drift and Immutable Change

Infrastructure code describes intended state. Real infrastructure can diverge from it through manual changes, automated processes or attacks. This section covers how to detect and prevent drift and how immutable infrastructure makes change safer. <a href="#fig-16-3">Figure 16.3</a> illustrates detecting and resolving drift.



<a id="fig-16-3"></a>

![Detecting and resolving drift](../../assets/diagrams/rendered/ch16-drift.png)

*Figure 16.3: Detecting and resolving drift*



<a id="sec_16_3_1"></a>

### 16.3.1 What Drift Is

**Definition.** Drift is the difference between the infrastructure described in code and the infrastructure that actually exists.

**Purpose.** Understanding drift shows why code alone is not proof of configuration.

**What it includes.** Manual changes in consoles; changes by scripts or tools outside IaC; changes made during incidents and not reverted; resources created outside IaC altogether; and changes made by attackers.

**Why it is needed.** If real infrastructure differs from code, scanning and review of code give false assurance, and the next apply may undo or conflict with undocumented changes.

Drift is sometimes legitimate, for example an emergency change during an incident, but it should always be temporary and visible. Unknown drift is a security problem in itself: a security group opened by hand during troubleshooting and never closed is a common finding in incident investigations.

<a id="sec_16_3_2"></a>

### 16.3.2 Detecting Drift

**Definition.** Drift detection compares the state described in code with the real infrastructure, on a schedule or continuously.

**Purpose.** Detection finds divergence quickly so it can be reverted or codified.

**What it includes.** Scheduled plans that report differences without applying them; cloud configuration monitoring that reports changes made outside pipelines; detection of resources not managed by any IaC; alerts for drift in security-relevant settings; and owners for each detected drift.

**Why it is needed.** Without detection, drift accumulates silently until an audit or incident reveals it.

Cloud providers’ configuration and audit services can show who made each change and through which interface. A change to a security setting made through the console rather than by the pipeline’s identity is a signal worth alerting on, not only for drift but as a possible sign of compromise. Connecting these alerts to the security operations team turns drift detection into a detection control.

<a id="sec_16_3_3"></a>

### 16.3.3 Preventing Manual Change

**Definition.** Manual change prevention restricts the ability of people to change infrastructure outside IaC, especially in production.

**Purpose.** Prevention removes the main source of drift and narrows the paths by which infrastructure can be changed.

**What it includes.** Read-only console access for most people in production; changes only through pipelines; break-glass access for emergencies with logging and review; organization policies that deny certain changes except by pipeline identities; and periodic review of who has write access.

**Why it is needed.** If anyone can change production through the console, IaC becomes documentation rather than control.

Break-glass access must exist, because incidents sometimes require immediate changes. It should be rare, logged, time-limited and followed by codifying or reverting the change. The resilience patterns of the *Security Architecture Handbook*, such as two-person break-glass for critical accounts, apply. Over time, the share of production changes made through pipelines is a useful measure of IaC maturity.

<a id="sec_16_3_4"></a>

### 16.3.4 Immutable Infrastructure

**Definition.** Immutable infrastructure replaces resources rather than changing them in place: a new server image, container or environment is built and deployed, and the old one is destroyed.

**Purpose.** Immutability makes infrastructure predictable, removes configuration drift on hosts and makes rollback simple.

**What it includes.** Golden images built by pipelines with hardening and patches; containers rebuilt and redeployed for every change; no in-place patching or configuration of running hosts; automated replacement of instances; and short instance lifetimes.

**Why it is needed.** Hosts changed in place accumulate differences over time, and an attacker’s changes can persist unnoticed.

Short lifetimes are a security control in their own right. An instance replaced every few days from a known image cannot keep an attacker’s persistence for long. Combined with build integrity for images, as described in [Chapter 13](ch13-build-integrity-and-provenance.qmd), immutability ensures that what runs is what was built and verified. Not every resource can be immutable, databases being the obvious exception, but compute layers usually can.

Golden images need their own pipeline with the same controls as application artefacts: a defined base, pinned packages, hardening steps from the benchmarks, an SBOM, provenance and signing. Images should be rebuilt on a schedule, even without changes to their definition, so that security updates are picked up, and older images should be retired so that new instances never start from a version with known vulnerabilities.

<a id="sec_16_3_5"></a>

### 16.3.5 Reconciliation and GitOps

**Definition.** Reconciliation continuously compares desired state, stored in a repository, with actual state and corrects differences; GitOps is a common name for this model applied to platforms such as Kubernetes.

**Purpose.** Reconciliation removes drift automatically and makes the repository the single source of truth.

**What it includes.** Agents that pull desired state from repositories and apply it; automatic reversion of manual changes; repository protections as the main control on change; and alerts when reconciliation fails or is paused.

**Why it is needed.** Reconciliation turns drift from something detected and fixed later into something corrected in minutes.

Reconciliation shifts the security focus to the repository and the agent. If desired state lives in a repository, the repository’s protections, described in [Chapter 15](ch15-securing-the-ci-cd-system.qmd), become production controls. The agent’s credentials must be scoped and protected, and pausing reconciliation should require approval, because an attacker who pauses it can make changes that persist.

**Example.** The reference retailer enabled scheduled drift detection for all checkout accounts and found 46 drifted resources, including an open security group added during an incident eight months earlier and two storage buckets created by hand. Production console access was made read-only for all but a break-glass role requiring two approvers. Kubernetes workloads moved to reconciliation from repositories. Within two quarters, 98% of production infrastructure changes went through pipelines, and drift alerts averaged two a month, each resolved within a week.

> [!WARNING]
>
> ### Common Pitfall
>
> The console fix. During an incident, an engineer opens a firewall rule in the console to restore service, intending to codify it later. Nobody does. Months later, the rule is still open and the next apply would remove it, causing another outage. Detect drift continuously, restrict console changes, and codify or revert every emergency change within days.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how drift is handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Periodic detection and manual fix | Early IaC adoption | Visibility; drift persists between checks |
> | Continuous detection with alerts | Most production estates | Fast awareness; humans still fix |
> | Automatic reconciliation | Kubernetes and declarative platforms | Drift removed in minutes; repository becomes production control |

<a id="sec-secure-modules"></a>

## 16.4 Secure Modules and Golden Paths

Scanning catches mistakes; good modules prevent them. A secure module packages a resource or pattern with the organization’s standards built in, so that teams get a secure configuration by default. This section covers how to design, publish and govern secure modules as part of golden paths. <a href="#fig-16-4">Figure 16.4</a> shows a golden path built on secure modules.



<a id="fig-16-4"></a>

![A golden path built on secure modules](../../assets/diagrams/rendered/ch16-golden-path.png)

*Figure 16.4: A golden path built on secure modules*



<a id="sec_16_4_1"></a>

### 16.4.1 Modules as Secure Defaults

**Definition.** A secure IaC module is a reusable, versioned unit of infrastructure code that creates a resource or pattern with security settings fixed or defaulted to the organization’s standards.

**Purpose.** Modules make the secure configuration the easiest one to use.

**What it includes.** Modules for common resources such as storage, databases, queues, clusters and networks; security settings such as encryption with the right keys, private access, logging and backup fixed in the module; a small set of parameters for legitimate variation; documentation and examples; and tests.

**Why it is needed.** Teams writing their own infrastructure code for common resources repeat the same mistakes; the reference retailer found most high findings in copied templates.

The design principle mirrors safe-by-default frameworks in [Chapter 5](ch05-secure-coding-practices.qmd): make the secure path the easy one and the insecure path explicit and visible. A storage module that is private by default and requires an explicit, reviewed parameter with a justification to become public, available only in the designated account, prevents most public exposure by construction.

<a id="sec_16_4_2"></a>

### 16.4.2 Golden Paths

**Definition.** A golden path, or paved road, is a supported, opinionated way to build and run a common kind of service, combining modules, templates, pipelines and documentation.

**Purpose.** Golden paths let teams deliver quickly while inheriting security, reliability and compliance controls.

**What it includes.** Service templates that create the repository, pipeline, infrastructure and observability for a new service; secure modules underneath; the shared build and deployment templates of [Chapter 13](ch13-build-integrity-and-provenance.qmd) and [Chapter 15](ch15-securing-the-ci-cd-system.qmd); and support from the platform team.

**Why it is needed.** Controls that each team must assemble are adopted unevenly; controls built into the easiest way to work are adopted by default.

Golden paths work only if they are genuinely easier than the alternative. A path that is slow, restrictive or poorly documented drives teams to build their own. The platform team should treat its paths as products, with users, feedback and improvement, as discussed in the platform engineering literature. Security’s role is to make sure the controls on the path are right, not to own the path.

A golden path also gives the security team a small number of places to make improvements that reach every service. When the organization decides to require a new logging field, a stricter network rule or a different encryption key, the change is made once in the path and its modules and reaches teams through their normal update flow, instead of through dozens of separate requests and reminders to individual teams.

<a id="sec_16_4_3"></a>

### 16.4.3 Module Versioning and Distribution

**Definition.** Module versioning and distribution are the practices by which modules are released, published to a registry and consumed at pinned versions.

**Purpose.** Versioning lets the platform team improve modules and teams adopt changes deliberately.

**What it includes.** Semantic versions; a private module registry or repository; pinning of module versions by consumers; release notes that highlight security changes; automated update proposals, as for dependencies; and deprecation of insecure versions.

**Why it is needed.** Unversioned modules change under consumers without warning; consumers that never update miss security fixes.

The update practices of [Chapter 12](ch12-dependency-management.qmd) apply: automated pull requests for new module versions, tests on update and tracking of lag. When a module version is found to be insecure, the registry should mark it deprecated, and the platform team should be able to list every consumer still on it. Module provenance and signing, where tools support them, extend build integrity to infrastructure.

<a id="sec_16_4_4"></a>

### 16.4.4 Escape Hatches and Exceptions

**Definition.** Escape hatches are the ways teams can deviate from modules and golden paths when their needs are not met.

**Purpose.** Controlled escape hatches let teams handle legitimate edge cases without abandoning the path entirely.

**What it includes.** Parameters for supported variations; a process to request new features in modules; permission to write custom infrastructure with the same scanning and policy checks; recorded exceptions for policy violations; and periodic review of custom code to find candidates for new modules.

**Why it is needed.** A path with no exits forces teams with unusual needs to work around it entirely, losing all its controls.

Custom infrastructure code is not forbidden; it is held to the same checks as module-based code. The difference is that modules pass those checks by design, while custom code must pass them on its own. Over time, custom code that appears in several teams is a signal that a module is missing, and the platform team should build it.

<a id="sec_16_4_5"></a>

### 16.4.5 Measuring Module Adoption

**Definition.** Module adoption measures how much infrastructure is created through secure modules and golden paths.

**Purpose.** Adoption shows whether secure defaults are reaching the estate and where custom code concentrates risk.

**What it includes.** Share of resources created by approved modules, by type and team; module version lag; findings per resource for module-based and custom infrastructure; and time to create a new service on the golden path.

**Why it is needed.** Modules that are published but not used do not improve security.

Comparing findings for module-based and custom infrastructure makes the value of modules visible. If custom storage has ten times the findings of module-based storage, the case for adoption is clear, and teams can see it in their own data. Time to create a new service measures whether the path is attractive: if it takes a day on the path and a week off it, teams will choose the path.

**Example.** The reference retailer’s platform team published secure modules for storage, databases, queues, Kubernetes namespaces and service identities, with encryption, private access, logging and backup fixed. Public storage required a parameter available only in the website account. A golden path created a new checkout service with repository, pipelines, infrastructure and dashboards in about two hours, against about a week before. After two quarters, 78% of checkout cloud resources were created by modules, and high findings per resource were about eight times lower for module-based resources than for custom ones.

> [!WARNING]
>
> ### Common Pitfall
>
> The copied template. A team writes infrastructure code for a database, another copies it, and a third copies the copy. A missing encryption setting spreads to every copy, and fixing it means finding them all. Publish versioned, tested secure modules, make them easier than copying, and measure adoption and findings by origin.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strongly modules are required.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Modules recommended | Early platform; few modules | Teams free; adoption uneven |
> | Modules default, custom code checked equally | Mature modules for common resources | High adoption; exceptions visible |
> | Modules mandatory for regulated resources | Payment and personal data infrastructure | Strong control; module gaps block teams |

<a id="sec-state-secrets"></a>

## 16.5 State Files and Secrets

Many IaC tools keep a state file that records the resources they manage and their attributes. State often contains sensitive values, such as database passwords, keys and connection strings, sometimes in plain text. This section covers how to protect state and how to keep secrets out of infrastructure code.

<a id="sec_16_5_1"></a>

### 16.5.1 What State Contains

**Definition.** IaC state is the record, kept by some tools, of the resources they manage, their identifiers and attributes, used to plan changes.

**Purpose.** Understanding state contents shows why it must be protected as a secret store.

**What it includes.** Resource identifiers and configuration; outputs of modules; attributes returned by providers, which may include generated passwords, keys, certificates and connection strings; and dependencies between resources.

**Why it is needed.** Anyone who can read state may be able to read secrets for every resource it manages; anyone who can write it can cause the tool to make damaging changes.

Many teams treat state as a technical detail and store it wherever is convenient. In practice, state for a production environment can be one of the most sensitive files the organization holds. Some tools now support marking values as sensitive or ephemeral so that they are not stored, but coverage varies, and the safe assumption is that state contains secrets.

<a id="sec_16_5_2"></a>

### 16.5.2 Protecting State

**Definition.** State protection is the set of controls on where state is stored, who can read and write it, and how changes to it are tracked.

**Purpose.** Protection prevents state from becoming a route to secrets or to tampering with infrastructure.

**What it includes.** Remote state storage with encryption at rest using customer-managed keys; access limited to the apply pipeline’s identity and a small break-glass group; locking to prevent concurrent changes; versioning and backups; audit logging of access; and separate state per environment and layer.

**Why it is needed.** State stored on laptops, in repositories or in broadly accessible storage has been the source of real credential leaks.

Separation of state follows the separation of apply pipelines. The landing zone’s state should not be readable by application teams, and one team’s state should not be readable by another. Audit logs of state access should be monitored: a read of production state by an unexpected identity is as significant as a read of the secrets manager.

Locking deserves a word because it is often seen only as a reliability feature. Without locking, two concurrent applies can corrupt state or apply conflicting changes, and an attacker who can run an apply at the same time as a legitimate one may hide their changes in the confusion. Locks held by the pipeline identity, with alerts on locks held unusually long, support both reliability and detection.

<a id="sec_16_5_3"></a>

### 16.5.3 Keeping Secrets Out of Code and State

**Definition.** Secret avoidance in IaC means that infrastructure code does not contain secrets and, where possible, does not cause secrets to be stored in state.

**Purpose.** Avoiding secrets reduces the impact of state or code exposure.

**What it includes.** References to secrets in a secrets manager rather than values in code; generation of secrets by the secrets manager or the service itself rather than by the IaC tool; managed identities instead of passwords for service-to-service access; ephemeral or write-only attributes where tools support them; and secrets scanning on IaC repositories.

**Why it is needed.** Secrets in IaC code end up in repositories, plans, logs and state, multiplying exposure.

The pattern is the same as for applications in [Chapter 15](ch15-securing-the-ci-cd-system.qmd): prefer identities to secrets, and where secrets are needed, keep them in a secrets manager and reference them. A database created by IaC can have its administrator password generated and stored by the cloud provider’s secrets service, with applications using managed identities to connect, so that no password passes through IaC at all.

<a id="sec_16_5_4"></a>

### 16.5.4 Plans, Logs and Outputs

**Definition.** Plans, pipeline logs and module outputs are intermediate artefacts of IaC that may contain sensitive values.

**Purpose.** Protecting these artefacts closes leaks that state protection alone does not.

**What it includes.** Marking sensitive values so that tools redact them in plans and logs; restricted access to plan files and apply logs; short retention; secrets scanning on logs; and avoidance of outputs that expose secrets.

**Why it is needed.** A plan attached to a pull request for review, or an apply log retained for months, may contain the same secrets as state, with broader access.

Plan review is valuable but should show what reviewers need: resources, changes and security-relevant attributes, not secret values. Tools that render plans for review should redact sensitive fields. Pipeline logs for apply jobs should have the same access restrictions as deployment logs, as discussed in [Chapter 15](ch15-securing-the-ci-cd-system.qmd).

<a id="sec_16_5_5"></a>

### 16.5.5 Recovering From State Exposure

**Definition.** State exposure response is the process followed when state, plans or logs containing secrets may have been read by unauthorized parties.

**Purpose.** A prepared response limits the damage of exposure.

**What it includes.** Identification of secrets in the exposed state; rotation of each; review of access logs for the affected resources; investigation of how exposure happened; and correction of state access controls.

**Why it is needed.** Exposed state may give an attacker credentials for many resources at once; slow response multiplies the risk.

Knowing which secrets each state file contains, ideally through a regular automated scan of state for secret values, makes response faster. It also measures progress: as secrets move out of state into secrets managers and managed identities, the number of secrets in state should fall toward zero.

**Example.** The reference retailer found checkout state files in a shared storage account readable by all engineers, with 37 secrets in plain text, including database administrator passwords. State moved to per-layer, per-environment storage encrypted with customer-managed keys, readable only by the matching apply pipeline identity and a two-person break-glass role. Database passwords were rotated, moved to the cloud provider’s secrets service and replaced by managed identities for 11 of 14 services. A monthly scan of state for secrets showed the count falling from 37 to 6 over two quarters.

> [!WARNING]
>
> ### Common Pitfall
>
> State as a shared file. IaC state is kept in a storage location that every engineer can read, for convenience when debugging. It contains every database password in plain text. Treat state as a secret store: encrypt it, restrict it to apply pipelines, separate it by layer, and move secrets out of it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how secrets for IaC-managed resources are handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Generated by IaC, stored in protected state | Tool has no alternative | Works; state is a secret store |
> | Generated by secrets manager, referenced | Secrets manager integrated | Fewer secrets in state; integration effort |
> | Managed identities, no secrets | Services support identity-based access | No secrets to leak; not available everywhere |

<a id="sec-iac-worked-example"></a>

## 16.6 Worked Example — Secure Modules for the Landing Zone

**Context and constraints.** The reference retailer’s cloud landing zone, described in the *Security Architecture Handbook*, provided accounts, networks, identity and logging for all workloads. Product teams created their own resources inside the accounts with infrastructure code, mostly copied from two old templates. The misconfiguration scan in <a href="#sec-iac-threats">Section 16.1</a> traced 24 of 31 high findings to those templates. The platform team wanted to replace copied code with secure modules without slowing checkout teams before the spring campaign.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-16-3"></a>



Table 16.3: Options considered for securing the landing zone modules

| Option | Approach | Main drawback |
|:---|:---|:---|
| Fix the two templates | Correct the templates and ask teams to recopy | Copies already diverged; no update path |
| Central infrastructure team creates all resources | Teams request resources from the platform team | Bottleneck; slows delivery |
| Secure modules on a golden path, with plan checks | Versioned modules with fixed security settings, golden path, plan policy, migration support | Module development effort; migration of existing resources |



**Outcome.** The platform team built secure modules for the five most used resource types and a golden path for new services, as described in <a href="#sec-secure-modules">Section 16.4</a>. Plan-based policy checks blocked the five high-impact conditions of section 16.2 for all infrastructure, whether module-based or custom. Existing resources were migrated team by team, using the IaC tool’s import features to adopt resources into module-managed state without recreating them. Each migration pull request showed a plan with no destructive changes. Apply pipelines were split by layer and environment, with federated identities limited to each team’s resources, and state moved to protected per-layer storage. <a href="#fig-16-5">Figure 16.5</a> shows secure modules and policy checks in the landing zone.



<a id="fig-16-5"></a>

![Secure modules and policy checks in the landing zone](../../assets/diagrams/rendered/ch16-landing-zone-modules.png)

*Figure 16.5: Secure modules and policy checks in the landing zone*



**Costs and measures.** Module development and testing took about 50 person-days; migration support about 30 person-days of platform time and about three days per product team. High misconfigurations in checkout accounts fell from 31 to 3 in two quarters; 78% of resources were module-based; and new services were created in about two hours on the golden path. No incident or outage was caused by the migration. The PCI assessor accepted plan policy results and module tests as evidence for configuration standards in the checkout environment.

**Failure scenario.** Five months later, a team used the storage module’s new version, which added an option for cross-account replication for disaster recovery. The option granted the replication role access to all buckets in the destination account, not only the replica, because of a wildcard in the module’s policy. Module tests checked that replication worked but not that the role was limited. A quarterly permission review found the broad grant. The platform team fixed the policy, added a test that the replication role could not read other buckets, released a patch version, and used the registry’s consumer list to update the four teams using the affected version within a week.

> [!NOTE]
>
> ### Review Checklist — Infrastructure as Code Security
>
> - □ Common misconfigurations are known from benchmarks and standards, and scans run on code and plans.
> - □ Apply pipelines are split by layer and environment with scoped, federated identities.
> - □ Logging, backup and security resources are protected by organization policies that pipelines cannot change.
> - □ High-impact misconfigurations block merges, with recorded exceptions.
> - □ Modules are tested in sandboxes, including tests that permissions are limited.
> - □ Drift is detected continuously, and console changes in production are restricted to break-glass.
> - □ Secure modules and golden paths exist for common resources, and adoption is measured.
> - □ Module versions are pinned, updated automatically and deprecated when insecure.
> - □ State is encrypted, separated by layer and environment, and readable only by apply pipelines.
> - □ Secrets are kept out of IaC code and state through secrets managers and managed identities.

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- One line of infrastructure code can make a database public or grant administrator rights, so IaC carries its own threats.
- Checking infrastructure code before it is applied, by scanning source and plans, is far cheaper than finding problems in running infrastructure.
- Real infrastructure drifts from its code through manual changes, automation or attacks, and drift needs a defined response.
- Secure modules and golden paths prevent mistakes that scanning would only catch.
- State files often contain sensitive values and need protection, or secrets should be kept out of them altogether.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  How should apply pipelines be scoped, and why do broad rights matter (<a href="#sec-iac-threats">Section 16.1</a>)?
2.  Where should IaC policy be evaluated, and what does each stage catch (<a href="#sec-scanning-iac">Section 16.2</a>)?
3.  What are the trade-offs of periodic detection, continuous detection and automatic reconciliation of drift (<a href="#sec-drift-immutable">Section 16.3</a>)?
4.  How strongly should secure modules be required (<a href="#sec-secure-modules">Section 16.4</a>)?
5.  In the landing zone modules, how did a replication option grant access to all buckets, and which test was added (<a href="#sec-iac-worked-example">Section 16.6</a>)?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- Center for Internet Security. *CIS Benchmarks*. Consulted December 2026.
- Kief Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age*, 3rd edition. O’Reilly Media, 2025.
- Chandramouli, R. and others. *Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*. NIST SP 800-204D, 2024.
- Kubernetes project. *Pod Security Standards* and *Pod Security Admission*. Current versions.
- HashiCorp and OpenTofu project documentation on sensitive values and state, as labelled examples. Current versions.

<!-- /library -->

---

← [15. Securing the CI/CD System](ch15-securing-the-ci-cd-system.md) · [Contents](../../README.md) · [17. Policy as Code and Guardrails](ch17-policy-as-code-and-guardrails.md) →
