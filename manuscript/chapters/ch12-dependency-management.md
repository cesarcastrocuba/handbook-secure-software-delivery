← [11. Software Supply Chain Threats](ch11-software-supply-chain-threats.md) · [Contents](../../README.md) · [13. Build Integrity and Provenance](ch13-build-integrity-and-provenance.md) →

<a id="sec-dependency-management"></a>

# 12. Dependency Management

A typical service in a modern commerce platform depends on hundreds of open source packages, most of them pulled in transitively by a few dozen direct choices. Each package is code the organization runs but did not write, maintained by people it does not employ, delivered through registries it does not control. Managing dependencies well means making deliberate choices about which packages to adopt, fixing exactly which versions are used, controlling where they come from, updating them quickly when needed, defending against attacks that exploit package naming and installation, and writing a policy that makes all of this the normal way of working. [Chapter 7](ch07-static-and-composition-analysis.qmd) covered how to find known vulnerabilities in dependencies, and [Chapter 11](ch11-software-supply-chain-threats.qmd) the threats to the supply chain; this chapter covers the practices that keep dependencies under control from selection to retirement. It builds on the dependency management overview in [Section 18.6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-supply-chain).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Developers add packages freely, without any check of quality, maintenance or licence.
> - Builds resolve versions at build time, so two builds of the same commit can contain different code.
> - Packages are installed directly from public registries on laptops and in pipelines.
> - Dependency updates pile up for months and then arrive as a risky big-bang upgrade.
> - Internal package names are not protected against lookalikes on public registries.

> [!TIP]
>
> ### Key Takeaway
>
> Choose dependencies deliberately, lock every version, install only through a controlled internal registry, update continuously in small automated steps with a short delay for new releases, protect internal names and block install scripts where possible, and publish a short open source policy that tools enforce.

<a id="sec-selecting-open-source"></a>

## 12.1 Selecting and Vetting Open Source

Every dependency is a long-term commitment. Once code relies on a package, removing it costs effort, and its risks become the organization’s risks. This section covers how to decide whether to add a dependency and how to evaluate candidates quickly and consistently. <a href="#fig-12-1">Figure 12.1</a> illustrates deciding whether to add a dependency.



<a id="fig-12-1"></a>

![Deciding whether to add a dependency](../../assets/diagrams/rendered/ch12-dependency-decision.png)

*Figure 12.1: Deciding whether to add a dependency*



<a id="sec_12_1_1"></a>

### 12.1.1 Whether to Add a Dependency

**Definition.** A dependency decision is the choice between writing functionality, using the standard library or platform, or adopting a third-party package.

**Purpose.** Deliberate decisions keep the dependency tree no larger than it needs to be.

**What it includes.** A check whether the language’s standard library, the framework or an already approved package provides the functionality; an estimate of the size of the package and its transitive dependencies relative to the need; the expected life of the code that will use it; and the cost of writing and maintaining an internal alternative.

**Why it is needed.** Every added package brings its transitive dependencies, each a potential source of vulnerabilities, malicious updates and licence obligations. Trivial packages with large trees multiply risk for little benefit.

The famous cases of tiny packages, a few lines long, depended on by thousands of projects, show how easily trees grow. A helper that pads a string or checks whether a value is an array rarely justifies a dependency in a language whose standard library already offers it. On the other hand, writing an internal replacement for a mature cryptographic or parsing library is usually worse than depending on it. The decision is about proportion: substantial functionality with a healthy project deserves a dependency; trivial functionality does not.

<a id="sec_12_1_2"></a>

### 12.1.2 Evaluating Candidate Packages

**Definition.** Package evaluation is the assessment of a candidate dependency against criteria of security, maintenance, quality and licensing before adoption.

**Purpose.** Evaluation avoids adopting packages that are abandoned, poorly maintained, insecure or legally incompatible.

**What it includes.** Maintenance activity and the number of active maintainers; responsiveness to issues and security reports; a published security policy; release practices, such as signed releases or published provenance; known vulnerabilities and their history; automated scores such as those from the OpenSSF Scorecard; the licence; popularity and the size of the user community; and the package’s own dependencies.

**Why it is needed.** Many security problems in dependencies are predictable from these signals: abandoned projects do not fix vulnerabilities, single maintainers are targets for account takeover, and packages with large trees inherit their dependencies’ risks.

The OpenSSF Concise Guide for Evaluating Open Source Software lists practical questions that a developer can answer in minutes for most packages. The evaluation should be proportionate: a short checklist for ordinary packages, a deeper review by a champion or product security for packages that will handle untrusted input, authentication or cryptography, or that will be used across many services. Automated signals help, but a human should check the important ones, such as whether the package is the real one and not a lookalike.

For products with digital elements, the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> requires due diligence when integrating third-party components, open source included (Article 13(5)). The evaluation record, the SBOM entry and the update history are the evidence. A manufacturer that finds a vulnerability in a component must report it to the maintainer (Article 13(6)). [Chapter 22](ch22-compliance-and-assurance-for-delivery.qmd) shows how this evidence enters the technical documentation.

<a id="sec_12_1_3"></a>

### 12.1.3 Approved Packages and Alternatives

**Definition.** An approved package list records the dependencies already evaluated and accepted for use, with preferred choices for common needs.

**Purpose.** An approved list saves repeated evaluations and steers teams toward a small set of well-known packages.

**What it includes.** Preferred packages per ecosystem for common functions, such as HTTP clients, JSON parsing, logging, testing and cryptography; packages approved for specific purposes; packages explicitly discouraged or banned with reasons and alternatives; and an owner who maintains the list.

**Why it is needed.** Without guidance, each team picks its own package for the same purpose, multiplying the number of dependencies the organization must track and update.

The approved list works best as guidance with a light exception path rather than a strict allow-list that blocks all other packages. Strict allow-lists in fast-moving ecosystems create queues and workarounds. Preferred choices for common functions capture most of the benefit: when every service uses the same HTTP client and JSON library, the organization updates them once and knows their behaviour. Banned packages, such as those with known malicious history or incompatible licences, can be enforced by tools.

<a id="sec_12_1_4"></a>

### 12.1.4 Transitive Dependencies

**Definition.** Transitive dependencies are the packages pulled in by the organization’s direct dependencies, and by their dependencies in turn.

**Purpose.** Understanding transitive dependencies shows the true size and risk of the dependency tree.

**What it includes.** The full resolved tree from lock files; the depth and size of the tree introduced by each direct dependency; transitive packages with weak health signals or known vulnerabilities; duplicate versions of the same package; and tools to explain why a package is present.

**Why it is needed.** Most vulnerabilities and most malicious packages reach applications transitively; teams that look only at direct dependencies see a fraction of the risk.

When a transitive dependency has a vulnerability, the fix often requires an update of the direct dependency that pulls it in, which may not yet exist. Package managers offer overrides or resolutions to force a transitive version, which is a useful emergency tool but should be recorded and removed when the direct dependency catches up. Measuring the tree size added by each direct dependency at evaluation time keeps large trees from entering unnoticed.

<a id="sec_12_1_5"></a>

### 12.1.5 Removing Dependencies

**Definition.** Dependency removal is the deliberate retirement of packages that are unused, redundant, abandoned or no longer justified.

**Purpose.** Removal shrinks the attack surface and the update workload.

**What it includes.** Detection of unused dependencies by tools; periodic review of direct dependencies per service; replacement of abandoned packages; consolidation of duplicates; and a target for the size of the tree in critical services.

**Why it is needed.** Dependency trees only grow unless someone removes things; unused packages still receive updates, generate alerts and can be compromised.

Removal is unglamorous work that rarely appears on roadmaps. Making it part of routine maintenance, for example by reviewing direct dependencies once a year per service or by removing unused ones automatically when tools detect them, keeps trees manageable. A small number of abandoned packages with known issues deserve priority, because they will never be fixed upstream.

**Example.** The reference retailer’s storefront team reviewed its direct dependencies before introducing a curated registry. Of 187 direct npm dependencies, 23 were unused, 11 duplicated functionality available in the framework or another approved package, and 4 were unmaintained for over two years. Removing or replacing them reduced the resolved tree from about 1,640 to about 1,190 packages and the number of open dependency alerts by about a third. The platform team published preferred packages for 15 common functions.

> [!WARNING]
>
> ### Common Pitfall
>
> Install first, ask later. A developer needs a small helper, installs the first package a search returns and moves on. Over years, the tree reaches thousands of packages, including lookalikes and abandoned projects. Evaluate packages before adoption, prefer standard and approved choices, measure the tree each one adds, and remove what is no longer needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how new dependencies are approved.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Developer judgement with checklist | Small teams; low-risk services | Fast; inconsistent across teams |
> | Approved list with light exception path | Many teams; common needs | Consistent; small queue for exceptions |
> | Strict allow-list for all packages | Regulated or embedded products | Tight control; slow and prone to workarounds |

<a id="sec-pinning-registries"></a>

## 12.2 Pinning, Lock Files and Private Registries

A build should produce the same result from the same source. Without locked versions and controlled sources, it does not: versions float, registries change and packages can disappear or be replaced. This section covers how to fix versions and control where dependencies come from. <a href="#fig-12-2">Figure 12.2</a> shows one internal registry for pipelines and developers.



<a id="fig-12-2"></a>

![One internal registry for pipelines and developers](../../assets/diagrams/rendered/ch12-registry-flow.png)

*Figure 12.2: One internal registry for pipelines and developers*



<a id="sec_12_2_1"></a>

### 12.2.1 Version Ranges and Pinning

**Definition.** A version range in a manifest allows a package manager to choose any version within bounds; pinning fixes an exact version, and in the strongest form a content hash.

**Purpose.** Pinning makes builds repeatable and prevents unreviewed versions from entering a build.

**What it includes.** Ranges in manifests for libraries that others consume, so that consumers can resolve compatible versions; exact versions in lock files for applications and services; content hashes or integrity values in lock files; and pinning by commit hash for pipeline actions and other references to source repositories.

How a reference is pinned depends on what it is, as the table shows.

<a id="tbl-12-1"></a>



Table 12.1: How to pin each kind of reference

| Reference | Pinning | Reason |
|:---|:---|:---|
| Library that others consume | Version range in the manifest | Consumers can resolve compatible versions |
| Application or service | Exact versions in the lock file | Every build installs the same code |
| Any locked package | Content hash or integrity value | A changed file with the same version is rejected |
| Pipeline action or source reference | Commit hash | Tags can be moved; hashes cannot |



**Why it is needed.** Without pinning, a malicious or broken new version published to a registry can enter the next build automatically, without any change in the repository.

Applications and libraries differ. A library published for others should declare ranges, so that consumers are not forced into conflicts. An application or service should lock every version, direct and transitive, so that what is tested is what is deployed. Pipeline actions and other references to repositories should be pinned to full commit hashes, because tags and branches can be moved, as the incidents of [Chapter 11](ch11-software-supply-chain-threats.qmd) showed.

<a id="sec_12_2_2"></a>

### 12.2.2 Lock Files

**Definition.** A lock file records the exact resolved version and integrity hash of every dependency, direct and transitive, used by a project.

**Purpose.** Lock files make builds reproducible and give composition analysis an exact inventory.

**What it includes.** Lock files committed to the repository for every application; builds that install strictly from the lock file and fail if it does not match the manifest; review of lock file changes in pull requests; and integrity verification during installation.

**Why it is needed.** A build that resolves dependencies afresh can include versions no one has seen, and a manifest alone does not say what was actually built.

Most ecosystems provide a strict install mode that uses the lock file only and fails on mismatch; pipelines should always use it. Lock file changes are often large and hard to review, which attackers may exploit by hiding a changed source address or hash among many lines. Tools that summarize lock file changes, listing added, removed and updated packages and any change of registry, make review practical.

<a id="sec_12_2_3"></a>

### 12.2.3 Internal Registries and Proxies

**Definition.** An internal registry or proxy is a package repository operated by the organization that caches approved packages from public registries and hosts internal packages, serving as the only source for builds and developers.

**Purpose.** A controlled registry gives the organization a single point to enforce policy, cache packages and survive registry outages or removals.

**What it includes.** Proxy repositories for each public ecosystem; hosted repositories for internal packages; policies that block known malicious, vulnerable or banned packages; quarantine periods for newly published versions; configuration of developer machines and pipelines to use only the internal registry; and network rules that block direct access to public registries from build environments.

**Why it is needed.** Installing directly from public registries means that any malicious package published there can reach developers and pipelines immediately, and that the organization has no record of what was downloaded.

The internal registry is the main enforcement point for consumption controls described in <span data-source="openssf-s2c2f">S2C2F</span>. It turns policy into something that happens automatically: a package version reported as malicious is blocked once, for everyone; a newly published version waits a few days before it can be installed; every download is logged. The value depends on coverage. If developer laptops still install from public registries, as in the failure scenario of [Chapter 11](ch11-software-supply-chain-threats.qmd), the gap remains.

<a id="sec_12_2_4"></a>

### 12.2.4 Vendoring and Mirroring

**Definition.** Vendoring copies dependency source into the organization’s repository; mirroring keeps a copy of external repositories, images or tools under the organization’s control.

**Purpose.** Vendoring and mirroring protect against upstream changes and disappearance, and allow review of exactly what is used.

**What it includes.** Vendored dependencies for languages and contexts where it is common or required, such as firmware; mirrored repositories for critical pipeline actions and build tools; mirrored base images in the internal container registry; and processes to update vendored and mirrored copies.

**Why it is needed.** Some components, such as pipeline actions, are referenced directly from source repositories rather than through a registry, and need mirroring to be controlled.

Vendoring trades update effort for control. It suits embedded products with long support periods, such as the kitchen scales firmware, where the build must be reproducible years later. For most services, an internal registry gives similar control with less effort. Mirroring of pipeline actions into an internal organization, as the reference retailer did for high-reach actions, combines pinning with review of each update.

<a id="sec_12_2_5"></a>

### 12.2.5 Reproducible Installation

**Definition.** Reproducible installation means that installing dependencies for a given commit produces the same files every time, on any machine.

**Purpose.** Reproducibility makes builds verifiable and differences detectable.

**What it includes.** Lock files with integrity hashes; installation from the internal registry only; pinned toolchain versions; disabled or controlled install scripts; and checks that compare installed dependencies with the lock file.

**Why it is needed.** If two installations of the same commit can differ, it is impossible to know whether the artefact deployed matches what was tested, and tampering cannot be detected.

Reproducible installation is a step toward the reproducible builds discussed in <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>. It also has everyday benefits: fewer “works on my machine” problems and more reliable caching. Install scripts deserve attention here, because they run arbitrary code during installation and can produce different results each time, as well as being the main way malicious packages execute.

**Example.** The reference retailer deployed an internal registry with proxy repositories for npm, Maven and container images, and hosted repositories for internal packages. Pipelines were configured to install only from it in strict lock file mode, and network rules blocked public registries from runners. After the failure described in [Chapter 11](ch11-software-supply-chain-threats.qmd), developer laptops were moved onto the registry through device management. Within a quarter, all installations in pipelines and 96% on laptops went through the internal registry.

> [!WARNING]
>
> ### Common Pitfall
>
> Floating versions in production. A service declares version ranges and the pipeline resolves them at build time. A malicious minor release is published and enters the next build without any change in the repository. Commit lock files, install strictly from them, and pin pipeline actions to commit hashes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the source of dependencies for builds and developers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public registries directly | Prototypes; no internal infrastructure | Simple; no control or record |
> | Internal proxy registry | Most organizations | Policy, caching and logging; registry to operate |
> | Vendored dependencies | Embedded products; long support periods | Full control and reproducibility; update effort |

<a id="sec-updating-at-speed"></a>

## 12.3 Updating at Speed

Dependencies that are not updated accumulate vulnerabilities and become hard to upgrade. Dependencies that are updated instantly can bring malicious or broken versions. The goal is continuous, small, automated updates with enough testing and delay to catch problems. This section covers how to achieve it. <a href="#fig-12-3">Figure 12.3</a> shows small, delayed, tested updates with a security fast path.



<a id="fig-12-3"></a>

![Small, delayed, tested updates with a security fast path](../../assets/diagrams/rendered/ch12-update-flow.png)

*Figure 12.3: Small, delayed, tested updates with a security fast path*



<a id="sec_12_3_1"></a>

### 12.3.1 Why Small, Frequent Updates

**Definition.** Continuous updating keeps dependencies close to their latest versions through frequent, small changes rather than occasional large upgrades.

**Purpose.** Small updates are easy to test, review and roll back, and they keep the organization ready to apply security fixes quickly.

**What it includes.** Automated pull requests for new versions; grouping of related updates; tests that run on every update; automatic merging where risk is low and tests are good; and measures of how far each service lags behind current versions.

**Why it is needed.** A service several major versions behind cannot apply a security fix released only for the current version without a large, risky upgrade, often under time pressure.

The worst moment to discover that an upgrade is hard is during an emergency. When a critical vulnerability is announced in a widely used library, organizations that update continuously apply the fix in hours; those that lag spend days or weeks on compatibility work. Continuous updating is therefore a security practice as much as a maintenance one, and the measure of lag is a leading indicator of exposure.

<a id="sec_12_3_2"></a>

### 12.3.2 Automated Update Tools

**Definition.** Automated update tools monitor dependencies, open pull requests for new versions and provide release notes and compatibility information.

**Purpose.** Automation removes the manual effort of tracking updates and makes small updates routine.

**What it includes.** Configuration per repository for update frequency, grouping and scheduling; security updates prioritized over others; release notes and changelogs in each pull request; limits on the number of open update pull requests; and integration with the internal registry.

**Why it is needed.** Manual tracking of hundreds of dependencies across dozens of repositories is impossible; without automation, updates happen only when something breaks.

Configuration matters. Too many update pull requests overwhelm teams; too few leave dependencies stale. Grouping minor and patch updates of related packages into one weekly pull request, with security updates opened immediately, is a common balance. Update tools should resolve packages through the internal registry so that their proposals respect its policies, including quarantine periods.

<a id="sec_12_3_3"></a>

### 12.3.3 A Short Delay for New Releases

**Definition.** A release cooldown is a minimum age that a newly published package version must reach before it can be installed or proposed as an update.

**Purpose.** A short delay lets the community and registries detect and remove malicious or broken releases before they reach the organization.

**What it includes.** A minimum release age, typically a few days, enforced in the internal registry, the update tool or the package manager; exceptions for urgent security fixes, approved explicitly; and monitoring of releases that are pulled during the delay.

**Why it is needed.** Many malicious versions published through hijacked accounts in recent years were detected and removed within hours or days; organizations that waited a few days were never exposed.

The delay is a trade-off between exposure to known vulnerabilities, which argues for fast updates, and exposure to malicious releases, which argues for waiting. A few days is usually a good balance, with a documented fast path for security fixes. Several package managers and update tools now support a minimum release age setting directly, which makes the control easy to apply consistently.

<a id="sec_12_3_4"></a>

### 12.3.4 Testing Updates

**Definition.** Update testing is the automated verification that a dependency update does not break the application or change its security behaviour.

**Purpose.** Good tests make automatic merging safe and catch breaking changes before production.

**What it includes.** Unit, integration and contract tests on every update pull request; security tests, such as the token validation and authorization suites of [Chapter 8](ch08-dynamic-interactive-and-api-testing.qmd); checks for new install scripts, new network access or new native code in updated packages; and canary deployment for updates to critical libraries.

**Why it is needed.** Updates can change behaviour subtly, for example by changing default configuration of a security feature; tests are the only scalable way to detect this.

Checking what changed in an update, beyond whether tests pass, is a useful additional signal. An update that adds an install script, a new network call or a large binary is unusual and worth a human look, because malicious versions often add exactly these. Some composition tools flag such behavioural changes automatically.

<a id="sec_12_3_5"></a>

### 12.3.5 Measuring Freshness and Lag

**Definition.** Dependency freshness measures how far a service’s dependencies are behind their latest versions, by version count, age or both.

**Purpose.** Freshness shows readiness to apply security fixes and identifies services drifting into hard upgrades.

**What it includes.** Lag in versions and days for direct dependencies; the number of major versions behind for critical frameworks; time to merge update pull requests; and lists of dependencies on unsupported versions.

**Why it is needed.** A service with fresh dependencies can apply security fixes quickly; one with stale dependencies is a future emergency.

Unsupported versions deserve specific tracking. Frameworks and runtimes have end-of-life dates after which no security fixes are released. A service running on an end-of-life runtime has accepted unbounded future risk, often without anyone deciding to. A report of services on end-of-life versions, with planned upgrade dates, belongs in the technical debt register and in leadership reporting.

**Example.** The reference retailer configured automated updates for all 40 checkout repositories, with weekly grouped pull requests for minor and patch updates and immediate pull requests for security fixes, resolving through the internal registry with a three-day minimum release age. Patch updates with passing tests in tier 2 and 3 services merged automatically. Median dependency lag fell from 210 to 35 days over two quarters, and the number of services on end-of-life framework versions from 9 to 2.

> [!WARNING]
>
> ### Common Pitfall
>
> The annual upgrade. Dependencies are left alone until a framework reaches end of life, then upgraded in a large project that takes months. Meanwhile, security fixes cannot be applied without the upgrade. Update continuously in small automated steps, with tests and a short release delay, and track lag and end-of-life versions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how dependency updates are merged.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual review of every update | Few dependencies; tier 1 critical libraries | Careful; slow, backlog grows |
> | Auto-merge patches with tests and delay | Good test coverage; internal registry | Fast and safe for most updates |
> | Auto-merge all with canary deployment | Mature testing and deployment | Fastest; relies heavily on tests and monitoring |

<a id="sec-dependency-confusion"></a>

## 12.4 Dependency Confusion and Typosquatting

Some of the most effective dependency attacks exploit names rather than code: a public package that takes the name of an internal one, or a name that differs from a popular package by one character. Others exploit installation itself, through scripts that run when a package is installed. This section covers defences against these attacks, including packages that spread themselves. <a href="#fig-12-4">Figure 12.4</a> shows defences against dependency confusion and lookalike packages.



<a id="fig-12-4"></a>

![Defences against dependency confusion and lookalike packages](../../assets/diagrams/rendered/ch12-name-attacks.png)

*Figure 12.4: Defences against dependency confusion and lookalike packages*



<a id="sec_12_4_1"></a>

### 12.4.1 Dependency Confusion

**Definition.** Dependency confusion occurs when a package manager, configured to look in both internal and public registries, installs a public package that has the same name as an internal package, often because the public one has a higher version number.

**Purpose.** Understanding the mechanism shows which configurations are vulnerable and how to fix them.

**What it includes.** Internal package names that are not reserved on public registries; package manager configurations that merge public and internal sources; version resolution that prefers higher versions regardless of source; and attackers who learn internal names from leaked manifests, error messages or client-side code.

**Why it is needed.** The 2021 research that popularized the attack showed internal packages of many large companies being replaced by public lookalikes inside their networks.

The fix is configuration, not scanning. Internal packages should be published under a namespace or scope that the organization controls on public registries, and package managers should be configured so that each namespace resolves from exactly one source. The internal registry can enforce this by never proxying public packages whose names match internal namespaces. Registering the organization’s namespace on each public registry, even if nothing is published there, prevents others from claiming it.

<a id="sec_12_4_2"></a>

### 12.4.2 Typosquatting and Lookalikes

**Definition.** Typosquatting is the publication of malicious packages with names similar to popular ones, relying on typing mistakes, confusion or automated suggestions.

**Purpose.** Recognizing typosquatting directs attention to how packages are named and chosen.

**What it includes.** Names with transposed or missing characters; names with different separators; names that add plausible words, such as “utils” or “official”; names suggested by AI assistants that do not exist until an attacker registers them; and packages that copy the description and readme of the real one.

**Why it is needed.** A developer who mistypes a package name, or accepts an assistant’s suggestion, may install malware with the same ease as the real package.

The internal registry is the best defence, because it can block packages that are newly published, have very few downloads or closely resemble popular names, and it can require evaluation for packages not yet used in the organization. Evaluation at adoption, as described in <a href="#sec-selecting-open-source">Section 12.1</a>, catches lookalikes when a human checks that the package is the intended one. Review of new dependencies in pull requests adds another check.

<a id="sec_12_4_3"></a>

### 12.4.3 Install Scripts

**Definition.** Install scripts are commands that a package manager runs automatically when a package is installed, used legitimately to compile native code or set up files.

**Purpose.** Controlling install scripts removes the most common way malicious packages execute on developer machines and build systems.

**What it includes.** Package manager settings that disable install scripts by default; allow-lists of packages whose scripts are needed; build steps that run needed scripts in isolated environments; and detection of new scripts in dependency updates.

**Why it is needed.** Most malicious packages run their payload in an install script, before any code imports them, often stealing credentials and tokens from the environment.

Disabling install scripts globally breaks some packages, usually those that compile native extensions or download binaries. An allow-list of the few packages that need scripts, maintained by the platform team, keeps the benefit for everything else. Running installation in pipelines without access to secrets, and on developer machines inside containers, limits what a script can reach even when it runs.

<a id="sec_12_4_4"></a>

### 12.4.4 Protecting the Organization’s Own Packages

**Definition.** Publisher security is the protection of packages the organization publishes, publicly or internally, against account takeover and malicious releases.

**Purpose.** The organization’s own packages are part of other people’s supply chains and of its own.

**What it includes.** Phishing-resistant authentication for maintainer accounts; publishing from CI through short-lived, federated credentials rather than personal tokens, a capability often called trusted publishing; provenance for each published version; namespace reservation on public registries; and monitoring for unexpected releases.

**Why it is needed.** A compromised maintainer account can publish a malicious version of a trusted package, which then reaches every consumer.

Publishing from CI with federated identity removes long-lived publishing tokens, which have been the target of several recent campaigns, including self-replicating malware that used tokens found on developer machines to publish infected versions. The largest JavaScript registry revoked all classic publishing tokens in December 2025 and shortened the life of the remaining ones. Registries increasingly support this model and can show consumers that a version was built and published from a specific repository and workflow. The organization’s loyalty app SDK and any open source projects it maintains should use it.

<a id="sec_12_4_5"></a>

### 12.4.5 Detecting Malicious Packages

**Definition.** Malicious package detection identifies packages that contain malware, either before installation through registry checks or after through scanning and threat feeds.

**Purpose.** Detection catches attacks that naming and installation controls miss.

**What it includes.** Feeds of known malicious packages from registries, security vendors and open source projects such as the OpenSSF malicious packages repository; checks in the internal registry before a package is served; behavioural analysis of packages for suspicious code; and alerts when an installed package is later reported as malicious.

**Why it is needed.** Malicious packages are often reported publicly within days; the organization needs to know quickly whether it installed one and where.

The response to a malicious package report differs from the response to a vulnerability. The question is not “is the vulnerable code reachable?” but “where was this installed, and what could it reach?” Logs from the internal registry show which machines and pipelines downloaded the package; those machines must be treated as compromised, and credentials available to them rotated. This is an incident, handled with the detection team as described in the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch16-incident-playbooks.md#sec-playbook-supplier).

<a id="sec_12_4_6"></a>

### 12.4.6 Packages That Spread Themselves

**Definition.** A self-spreading package steals the publishing rights of its victims and uses them to publish infected versions of their packages.

**Purpose.** Knowing the mechanism shows which control stops the chain, and what must be done first in an incident.

**What it includes.** Theft of registry, source control and cloud tokens during installation; new versions of all packages that the victim may publish; copies of the stolen data in public repositories; and spread to everyone who installs the new versions.

**Why it is needed.** A single careless installation turns the organization from a victim into a distributor. In September 2025, the United States agency CISA warned of a worm that had compromised more than 500 packages in the largest JavaScript registry. Further waves followed in November and December 2025 and in 2026.

Each link of the chain has a control. The delay for new versions (<a href="#sec_12_3_3">Section 12.3.3</a>) and disabled install scripts (<a href="#sec_12_4_3">Section 12.4.3</a>) prevent most first infections; code that runs only when the package is imported gets past the second. Some variants also write themselves into agent hooks and editor tasks, where they survive the removal of the package (<a href="ch10-securing-ai-assisted-development.md#sec_10_3_6">Section 10.3.6</a>). Restricted outbound connections make it harder to send stolen tokens away, but not impossible, because these worms also use the source control platform, which is normally allowed. An alert for new public repositories and unexpected pushes closes part of this gap. Phishing-resistant sign-in protects the accounts of the maintainers.

Publishing through the pipeline’s identity (<a href="ch15-securing-the-ci-cd-system.md#sec_15_3_1">Section 15.3.1</a>) removes the long-lived token that these worms look for first. It does not protect a pipeline that itself runs infected code: in May 2026, a variant took short-lived tokens from the memory of a build runner and published infected versions with valid provenance. The publishing job therefore runs separately from build and test, installs no unreviewed dependencies, accepts only one named workflow and environment, and waits for an approval.

In an incident, the order matters. The infected machine is disconnected from the network first, but not cleaned, and its disk is preserved. Tokens are then revoked and reissued from a clean machine. On the infected machine, the malware would read the new tokens, and some variants delete the user’s files as soon as a stolen token stops working. Then the team lists every package that the affected accounts and pipelines may publish, compares the published versions with the source, withdraws infected versions and reports them to the registry. It also searches repositories for added workflows, hooks and agent settings. The machine is rebuilt, not cleaned. Customers of an infected version are informed as described in <a href="ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">Chapter 21</a>.

**Example.** The reference retailer published all internal packages under an organization scope reserved on the public npm registry and configured the internal registry never to proxy public packages in that scope. Install scripts were disabled by default, with an allow-list of 14 packages that needed them. Internal libraries were published from CI with federated credentials, and the loyalty app SDK published provenance. In the first year, the internal registry blocked 37 package versions reported as malicious before any installation.

> [!WARNING]
>
> ### Common Pitfall
>
> Unclaimed internal names. Internal packages use plain names that are not reserved on public registries, and package managers check both internal and public sources. An attacker publishes a public package with an internal name and a higher version. Use reserved namespaces, resolve each namespace from one source only, and claim the namespace on public registries.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle install scripts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Allow all scripts | Legacy projects; no internal registry | No breakage; main malware path open |
> | Disable by default with allow-list | Most organizations | Large risk reduction; allow-list to maintain |
> | Run installation only in isolated sandboxes | High-risk environments; developer machines | Contains scripts that run; setup effort |

<a id="sec-open-source-policy"></a>

## 12.5 Open Source Policy

The practices in this chapter work best when they are written down as a short policy that developers know and tools enforce. An open source policy covers what may be used, how it is brought in, how it is kept current, how the organization contributes back and who decides. This section describes its content and how to keep it effective.

<a id="sec_12_5_1"></a>

### 12.5.1 What the Policy Covers

**Definition.** An open source policy is the organization’s set of rules for consuming, contributing to and publishing open source software.

**Purpose.** A policy gives developers clear expectations and gives the organization a basis for tooling, exceptions and audits.

**What it includes.** Criteria for adopting dependencies; allowed and forbidden licences; required sources, such as the internal registry; lock file and pinning rules; update and freshness expectations; rules for install scripts and namespaces; contribution and publication rules; roles and the exception process.

**Why it is needed.** Without a policy, practices vary by team, and the organization cannot explain to customers, auditors or regulators how it manages third-party code.

The policy should be short, two to four pages, with references to detailed guidance and to the tools that enforce each rule. A rule that no tool enforces should be questioned, as for coding standards in [Chapter 5](ch05-secure-coding-practices.qmd). The baseline in [Chapter 1](ch01-secure-software-delivery-foundations.qmd) found the reference retailer’s dependency policy to be a wiki page that nobody followed; the fix was not a longer page but a shorter one with enforcement.

<a id="sec_12_5_2"></a>

### 12.5.2 Licence Compliance

**Definition.** Licence compliance is the practice of using open source components in accordance with their licence terms.

**Purpose.** Compliance protects the organization’s rights in its own software and its relationships with the open source community.

**What it includes.** Licence categories, such as permissive, weak copyleft and strong copyleft; rules by distribution model, since obligations differ for internal services, web applications, mobile apps and device firmware; automated licence checks in composition analysis; review by legal counsel for unusual licences; and records of notices and source offers for distributed products.

Licence obligations depend on the category and on how the software is distributed, as the table summarizes.

<a id="tbl-12-2"></a>



Table 12.2: Licence categories and their obligations

| Category | Examples | Main obligation | Watch for |
|:---|:---|:---|:---|
| Permissive | MIT, Apache 2.0, BSD | Keep notices | Notice files in distributed products |
| Weak copyleft | LGPL, MPL | Share changes to the licensed component | Linking rules in mobile apps and firmware |
| Strong copyleft | GPL | Share the source of the combined work when distributed | Device firmware and distributed apps |
| Network copyleft | AGPL | Share the source of a modified version with users who interact with it over a network | Web applications and services |



**Why it is needed.** Distributed products, such as mobile apps and firmware, carry obligations that can require publishing source code or notices; failing to meet them creates legal and reputational risk.

Licence rules depend on how software is distributed. A strong copyleft library used in an internal service may create no obligation; the same library in device firmware sold to customers may require offering the source of linked code. The policy should state rules per distribution model, and composition analysis should apply them automatically, as described for gates in [Chapter 7](ch07-static-and-composition-analysis.qmd).

<a id="sec_12_5_3"></a>

### 12.5.3 Contributing Back

**Definition.** Upstream contribution is the practice of submitting fixes and improvements to the open source projects the organization depends on.

**Purpose.** Contributing improves the health of critical dependencies and reduces the cost of maintaining private patches.

**What it includes.** Rules for when and how employees may contribute; review of contributions for confidential information; preference for upstream fixes over private forks; support for maintainers of critical dependencies, through contributions, funding or staff time; and participation in security disclosures for dependencies.

**Why it is needed.** Private patches to dependencies must be reapplied with every update; projects with more contributors are healthier and less vulnerable to maintainer compromise.

The xz incident described in [Chapter 11](ch11-software-supply-chain-threats.qmd) showed what can happen when a critical project depends on one exhausted maintainer. Organizations that rely heavily on a small project can reduce their own risk by contributing to it. This need not be large: fixing bugs the organization finds, helping with security reviews or funding maintenance through foundations all help.

<a id="sec_12_5_4"></a>

### 12.5.4 Roles and the Open Source Programme Office

**Definition.** Open source governance roles assign responsibility for the policy, approvals, tooling and relationships with communities, sometimes in an open source programme office (OSPO).

**Purpose.** Clear roles make the policy someone’s job and give developers a place to ask.

**What it includes.** An owner of the policy, often in the platform team or an OSPO; product security for security criteria and malicious package response; legal counsel for licences; champions for adoption decisions in teams; and an exception process with recorded decisions.

**Why it is needed.** Without owners, the policy decays, exceptions are decided inconsistently and questions go unanswered.

Large organizations often create an OSPO to coordinate consumption, contribution and publication. Smaller ones can assign the same responsibilities to the platform team with support from legal and security. What matters is that each responsibility has a named owner and that developers know whom to ask.

<a id="sec_12_5_5"></a>

### 12.5.5 Measuring Policy Adherence

**Definition.** Policy adherence measures show how far actual practice follows the open source policy.

**Purpose.** Measures show whether the policy works and where enforcement or support is needed.

**What it includes.** Share of installations through the internal registry; share of repositories with lock files and strict installs; dependency lag and end-of-life versions; licence violations found; malicious packages blocked; and exceptions granted and expired.

**Why it is needed.** A policy that is not measured cannot be shown to work, and gaps, such as laptops outside the registry, remain invisible.

These measures belong in the delivery security scorecard described in <a href="ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">Chapter 23</a>. Most can be produced automatically from the internal registry, repository settings and composition analysis. A quarterly report to engineering leadership, with trends and the few repositories or teams furthest from the policy, keeps attention on adherence without creating a bureaucracy.

**Example.** The reference retailer replaced its wiki page with a three-page open source policy covering adoption criteria, licences by distribution model, the internal registry, lock files, updates with a release delay, install scripts, namespaces and contribution. The platform team owned it, with legal and product security. Every rule mapped to a tool check except contribution guidance. After a year, the quarterly report showed 100% of pipeline and 97% of laptop installations through the registry, lock files in all 40 checkout repositories and no licence violations in distributed products.

> [!WARNING]
>
> ### Common Pitfall
>
> The policy nobody reads. A long open source policy, written by legal counsel, describes licence categories in detail but says nothing about registries, lock files or updates, and no tool enforces it. Write a short policy that covers security as well as licences, map each rule to a tool, assign owners and report adherence.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where open source governance sits.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform team with legal and security support | Mid-sized organization | Close to tooling; limited community work |
> | Dedicated open source programme office | Large organization; significant contribution | Coordinated strategy; additional function |
> | Legal department | Licence-focused concerns only | Strong licence control; security rules neglected |

<a id="sec-dependency-worked-example"></a>

## 12.6 Worked Example — A Curated Registry for the Storefront

**Context and constraints.** The reference retailer’s storefront and backend-for-frontend, written in TypeScript, had the largest dependency tree in checkout: about 1,640 resolved npm packages across its repositories after years of growth. Developers installed packages directly from the public registry, and pipelines resolved versions with ranges in some repositories. The failure scenario of [Chapter 11](ch11-software-supply-chain-threats.qmd), a malicious test-reporting package installed on 12 laptops, had happened in this team. The storefront had to remain fast to change during the spring campaign.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-12-3"></a>



Table 12.3: Options considered for the storefront’s package registry

| Option | Approach | Main drawback |
|:---|:---|:---|
| Keep public registry, add scanning | Scan installed packages and alert on malicious ones | Detects after installation; credentials already exposed |
| Strict allow-list registry | Only reviewed packages and versions can be installed | Blocks development; queue for every new package |
| Curated proxy registry with policies | Proxy with malicious-package blocking, three-day delay, scope protection, install scripts off, evaluation for new packages | Registry to operate; some friction for new packages |



**Outcome.** The team chose a curated proxy registry. The internal registry proxied the public npm registry with policies that blocked packages on malicious feeds, held new versions for three days, refused public packages in the organization’s scope, and required a short evaluation by a champion for packages not yet used anywhere in the organization. Install scripts were disabled by default, with 14 packages on an allow-list. Pipelines installed strictly from lock files; developer machines were configured through device management. Before switching, the team removed 23 unused and 15 redundant or unmaintained dependencies, as described in <a href="#sec-selecting-open-source">Section 12.1</a>. Automated updates resolved through the registry, grouped weekly, with patch updates merging automatically when tests passed. <a href="#fig-12-5">Figure 12.5</a> shows the curated registry between public npm and the storefront.



<a id="fig-12-5"></a>

![The curated registry between public npm and the storefront](../../assets/diagrams/rendered/ch12-curated-registry.png)

*Figure 12.5: The curated registry between public npm and the storefront*



**Costs and measures.** Setting up and tuning the registry policies took about 20 person-days of platform team time, plus about five days for the storefront team to clean up dependencies and switch configurations. The resolved tree fell to about 1,190 packages. New-package evaluations averaged about 25 minutes and numbered about six a month. In the first year, the registry blocked 37 malicious versions across the organization, of which 9 were requested by storefront builds or laptops; median dependency lag in the storefront fell from 240 to 30 days.

**Failure scenario.** Three months after the switch, an urgent fix for a critical vulnerability in a server rendering library was released, and the three-day delay held it. The team waited a day before discovering how to request an exception, because the fast path was documented only in the registry’s administration guide. The fix was deployed after 26 hours. The platform team documented the security fast path in the open source policy and the update pull request template, allowed champions to approve exceptions for releases that fixed critical vulnerabilities, and added an automatic exception proposal when the update tool marked a release as a security fix.

> [!NOTE]
>
> ### Review Checklist — Dependency Management
>
> - □ New dependencies are evaluated proportionately, with preferred packages for common functions.
> - □ The tree size added by each direct dependency is known, and unused dependencies are removed.
> - □ Applications commit lock files and install strictly from them; pipeline actions are pinned to commits.
> - □ Pipelines and developer machines install only through an internal registry.
> - □ Updates are automated, small and frequent, with a short release delay and a documented fast path.
> - □ Dependency lag and end-of-life versions are tracked per service.
> - □ Internal packages use reserved namespaces resolved from one source only.
> - □ Install scripts are disabled by default, with an allow-list.
> - □ The organization’s own packages are published from CI with federated credentials and provenance.
> - □ A short open source policy maps each rule to a tool, has owners and reports adherence.
> - □ The response to a self-spreading package is rehearsed: disconnect, preserve, revoke from a clean machine, compare published versions, rebuild.

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- Every dependency is a long-term commitment whose risks become the organization’s, so new dependencies deserve vetting.
- Lock files, pinning and controlled registries make builds produce the same result from the same source.
- Dependencies not updated accumulate vulnerabilities, while instant updates can bring malicious or broken versions; update policy balances the two.
- Dependency confusion and typosquatting exploit names rather than code, and install scripts widen the damage.
- A short open source policy that developers know and tools enforce makes these practices stick.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  How should new dependencies be approved, and what does a strict allow-list cost (<a href="#sec-selecting-open-source">Section 12.1</a>)?
2.  What are the trade-offs of public registries, an internal proxy registry and vendored dependencies (<a href="#sec-pinning-registries">Section 12.2</a>)?
3.  How should dependency updates be merged to balance speed and safety (<a href="#sec-updating-at-speed">Section 12.3</a>)?
4.  How should install scripts be handled to limit name-based attacks (<a href="#sec-dependency-confusion">Section 12.4</a>)?
5.  In the curated registry, why was an urgent security fix held for 26 hours, and how was the fast path made usable (<a href="#sec-dependency-worked-example">Section 12.6</a>)?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- Open Source Security Foundation. *Concise Guide for Evaluating Open Source Software*. OpenSSF,
  2023. 
- Open Source Security Foundation. *Concise Guide for Developing More Secure Software*. OpenSSF,
  2023. 
- Open Source Security Foundation. *OpenSSF Scorecard*. OpenSSF, current version.
- Open Source Security Foundation. *Secure Supply Chain Consumption Framework (S2C2F)*. Current version.
- Birsan, A. “Dependency Confusion: How I Hacked Into Apple, Microsoft and Dozens of Other Companies”. 2021.
- Open Source Security Foundation Securing Software Repositories Working Group and CISA. *Principles for Package Repository Security*. OpenSSF, 2024.
- Cybersecurity and Infrastructure Security Agency. “Widespread Supply Chain Compromise Impacting npm Ecosystem”. CISA alert, 23 September 2025.
- Akamai Security Intelligence Group. “Mini Shai-Hulud: The Worm Returns and Goes Public”. Akamai, 15 May 2026.

<!-- /library -->

---

← [11. Software Supply Chain Threats](ch11-software-supply-chain-threats.md) · [Contents](../../README.md) · [13. Build Integrity and Provenance](ch13-build-integrity-and-provenance.md) →
