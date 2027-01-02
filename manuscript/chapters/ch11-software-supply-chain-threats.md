← [10. Securing AI-Assisted Development](ch10-securing-ai-assisted-development.md) · [Contents](../../README.md) · [12. Dependency Management](ch12-dependency-management.md) →

<a id="sec-supply-chain-threats"></a>

# 11. Software Supply Chain Threats

The software an organization ships is assembled from far more than its own code: open source packages, container base images, build tools, pipeline actions, compilers, commercial libraries, models and the services that build and distribute all of them. Each of these is a link in a supply chain, and attackers have learned that compromising one link can reach thousands of downstream victims at once. A trojanized build of a network monitoring product, a backdoor planted over years in a compression library, a popular pipeline action rewritten to dump secrets, and self-spreading malware in a package registry have each shown a different way in. This chapter opens Part III by describing the threats: a taxonomy of attacks, lessons from public incidents, the frameworks that organize defences, how to assess an organization’s own exposure and what to require from software suppliers. The following chapters address dependencies, build integrity, transparency and the CI/CD system in turn. The chapter builds on the supply chain overviews in [Section 13.5.6 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5_6), [Section 18.6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-supply-chain) and the third-party risk perspective of [Section 15.2.5 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_2_5).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Supply chain security is discussed only as dependency vulnerability scanning.
> - Nobody can draw the path from a developer’s commit to a running service with all the tools it passes.
> - Pipeline actions, base images and build tools are taken from public sources without review.
> - Suppliers of software components and services are assessed with generic questionnaires.
> - Leadership asks whether the organization could be hit by an incident like one in the news.

> [!TIP]
>
> ### Key Takeaway
>
> Map the whole supply chain, from source to running service, and consider attacks on every link: sources, dependencies, build, distribution and the delivery system itself; use frameworks such as <span data-source="slsa-spec">SLSA</span> and NIST SP 800-161 and 800-204D to organize controls; rank exposure by where a compromise would reach furthest; and write specific, verifiable requirements for suppliers.

<a id="sec-supply-chain-taxonomy"></a>

## 11.1 A Taxonomy of Supply Chain Attacks

Supply chain attacks are diverse, but they can be organized by where in the chain the attacker intervenes. A taxonomy helps an organization check that its controls cover each link rather than only the one that was in the news most recently. This section describes the main classes. <a href="#fig-11-1">Figure 11.1</a> shows the links of the software supply chain.



<a id="fig-11-1"></a>

![The links of the software supply chain](../../assets/diagrams/rendered/ch11-chain-links.png)

*Figure 11.1: The links of the software supply chain*



<a id="sec_11_1_1"></a>

### 11.1.1 The Chain From Source to Service

**Definition.** The software supply chain is the sequence of people, systems and artefacts through which code moves from authorship to production: source repositories, dependencies, build systems, artefact registries, deployment systems and the runtime platform, together with the identities that act on each.

**Purpose.** A clear model of the chain shows every point where an attacker could insert, alter or steal something.

**What it includes.** Producers (the organization’s developers and agents); sources (repositories and their hosting); dependencies (packages, images, actions, tools, models); the build (pipelines, runners, compilers); artefacts (packages, images, binaries) and their registries; distribution and deployment; and consumers, including the organization’s own services and its customers.

Each link of the chain can be attacked in its own way, as the table summarizes.

<a id="tbl-11-1"></a>



Table 11.1: Links of the software supply chain and their typical attacks

| Link | Examples | Typical attack |
|:---|:---|:---|
| Producers | Developers and agents | Stolen credentials or tokens |
| Sources | Repositories and their hosting | Unauthorized or malicious changes |
| Dependencies | Packages, images, actions, tools, models | Typosquatting, dependency confusion, maintainer takeover |
| Build | Pipelines, runners, compilers | Code injected during compilation, poisoned caches |
| Artefacts and registries | Packages, images, binaries | Replaced or tampered artefacts |
| Distribution and deployment | Release channels, update servers | Malicious updates |



**Why it is needed.** Controls focused on one link, such as dependency scanning, leave the others open, and attackers choose the weakest link.

The <span data-source="slsa-spec">SLSA</span> framework describes the chain in similar terms and uses it to name threats at each step: an attacker may submit unauthorized changes to source, compromise the source repository, build from modified source, compromise the build process, use a compromised dependency, upload a modified package or compromise the package registry. This book uses that model throughout Part III. It applies equally to the software the organization builds and to the software it buys.

<a id="sec_11_1_2"></a>

### 11.1.2 Attacks on Sources

**Definition.** Source attacks introduce malicious changes into a repository, either by abusing legitimate access or by compromising the repository platform or its accounts.

**Purpose.** Recognizing source attacks directs attention to who can change code and how changes are approved.

**What it includes.** Stolen developer credentials or tokens used to push code; malicious contributions from insiders or social engineering of maintainers; bypass of review through weak branch protection; compromise of the source control platform or its integrations; and tampering with history or tags.

**Why it is needed.** Code that enters a repository through a trusted path is built, signed and deployed by every later step, so a source compromise defeats all downstream controls.

For open source projects, social engineering of maintainers is a recurring pattern: an attacker builds trust through helpful contributions, gains maintainer rights and then introduces malicious code. For organizations, stolen credentials and tokens are the more common route. The source protections of [Chapter 6](ch06-secure-code-review.qmd), such as required independent review and ownership rules, and the platform hardening in <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> are the main defences.

<a id="sec_11_1_3"></a>

### 11.1.3 Attacks Through Dependencies

**Definition.** Dependency attacks deliver malicious code through components that the organization consumes, by compromising legitimate packages or by tricking consumers into installing malicious ones.

**Purpose.** Understanding these attacks shows why consumption controls matter as much as vulnerability scanning.

**What it includes.** Typosquatting, with names similar to popular packages; dependency confusion, in which a public package takes the name of an internal one and is installed instead; account takeover of maintainers to publish malicious versions; malicious maintainers or handovers of abandoned projects; protestware; hallucinated package names registered by attackers; and malicious install scripts.

**Why it is needed.** Most organizations install thousands of open source packages, often automatically, and a single malicious version can run code on developer machines and build systems within hours.

Dependency attacks differ from dependency vulnerabilities. A vulnerability is a mistake, discovered and disclosed; a malicious package is a deliberate attack, often designed to steal credentials during installation and removed from the registry within days. Vulnerability databases may never list it. Defences are therefore about controlling what can be installed, from where and when, as described in <a href="ch12-dependency-management.md#sec-dependency-management">Chapter 12</a>, rather than about scanning after installation.

<a id="sec_11_1_4"></a>

### 11.1.4 Attacks on Build and Distribution

**Definition.** Build and distribution attacks alter software after it leaves the source repository: in the build process, in the artefact registry or during delivery to consumers.

**Purpose.** These attacks show why the integrity of the build and of artefacts must be verifiable, not assumed.

**What it includes.** Compromised build servers or runners that inject code during compilation; poisoned build caches; malicious build tools or plug-ins; tampering with artefacts in registries; substitution of release archives that differ from the source repository; and compromise of update servers.

**Why it is needed.** A build compromise produces a correctly signed, apparently legitimate artefact that passes every check based on trust in the producer.

Build attacks are the hardest to detect, because the source code looks clean and the artefact carries the producer’s signature. The defences are build isolation, hermetic and reproducible builds, and provenance that records exactly how an artefact was produced, so that consumers can verify it. <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a> covers these in depth. Release archives that differ from the source repository deserve specific mention, because they were the hiding place for one of the most sophisticated attacks described in <a href="#sec-supply-chain-incidents">Section 11.2</a>.

<a id="sec_11_1_5"></a>

### 11.1.5 Attacks on the Delivery System Itself

**Definition.** Delivery system attacks target the tools and services that build and deploy software, such as CI/CD platforms, pipeline actions, runners, secrets stores and deployment credentials, to gain access to the systems they reach.

**Purpose.** Recognizing the delivery system as a target treats it as production infrastructure with the highest privileges.

**What it includes.** Compromised third-party pipeline actions or plug-ins; theft of secrets from pipeline environments and logs; abuse of workflows triggered by untrusted pull requests; persistence on shared, long-lived runners; and use of deployment credentials to reach cloud accounts and production.

**Why it is needed.** CI/CD systems often hold credentials to every environment and can change any artefact, making them among the most valuable targets in an organization.

Attackers increasingly aim at delivery systems not to change software but to steal what the pipeline can reach: cloud credentials, registry tokens and signing keys. A compromised pipeline action that prints secrets into public logs, for example, gives an attacker access to every system those secrets protect. The CI/CD hardening of <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> and the secrets reduction of [Chapter 7](ch07-static-and-composition-analysis.qmd) address this class.

**Example.** The reference retailer’s product security team used the <span data-source="slsa-spec">SLSA</span> threat model to classify the supply chain risks recorded in its risk register and found that 14 of 17 entries were about dependency vulnerabilities. There were no entries for source compromise, build compromise, malicious packages or pipeline actions. The team rewrote the register using the taxonomy, producing 23 entries across all five classes, and assigned owners for each in the platform and product teams.

> [!WARNING]
>
> ### Common Pitfall
>
> Supply chain means vulnerable dependencies. The organization equates supply chain security with composition analysis. Malicious packages, compromised pipeline actions and build tampering are not considered, and no control addresses them. Use a taxonomy of the whole chain and check that every link has controls and owners.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of supply chain security.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Dependencies only | Starting out; few internal builds | Familiar tooling; other links unprotected |
> | Dependencies, build and delivery system | Organization builds and deploys its own software | Covers own chain; suppliers less visible |
> | Whole chain including suppliers and distribution | Producer of products for customers | Complete view; largest programme |

<a id="sec-supply-chain-incidents"></a>

## 11.2 Lessons from Public Incidents

Public incidents are the best teachers of supply chain security because they show what attackers actually do. This section summarizes a selection of well-documented incidents, grouped by the lesson each teaches. The facts are drawn from public reports by the affected organizations, government agencies and researchers; details beyond those reports are deliberately omitted. <a href="#fig-11-2">Figure 11.2</a> shows public incidents grouped by the link they attacked.



<a id="fig-11-2"></a>

![Public incidents grouped by the link they attacked](../../assets/diagrams/rendered/ch11-incident-classes.png)

*Figure 11.2: Public incidents grouped by the link they attacked*



<a id="sec_11_2_1"></a>

### 11.2.1 Build System Compromise

**Definition.** A build system compromise, illustrated by the SolarWinds Orion incident disclosed in December 2020, occurs when attackers gain access to a producer’s build environment and insert malicious code into legitimate releases.

**Purpose.** This class shows that clean source code and a valid signature do not prove an artefact is safe.

**What it includes.** In the SolarWinds case, attackers placed an implant on the build system that inserted a backdoor into Orion during compilation; the signed updates were distributed to thousands of customers, of which a smaller number were selected for further intrusion, including government agencies.

**Why it is needed.** The incident changed public policy, leading among other things to the US Executive Order 14028 of 2021 and to NIST’s <span data-source="nist-2022-secure-software-development">Secure Software Development Framework</span>.

The lessons are build isolation, so that a compromised build system cannot persist between builds; provenance that records the inputs and process of each build; and ideally reproducible builds that allow an independent rebuild to detect tampering. These are the build levels of <span data-source="slsa-spec">SLSA</span> and the subject of <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>. The incident also showed the value of monitoring software behaviour after installation, since the backdoor was eventually found through its network activity.

<a id="sec_11_2_2"></a>

### 11.2.2 Long-Term Maintainer Compromise

**Definition.** A maintainer compromise, illustrated by the xz utils backdoor discovered in March 2024 (CVE-2024-3094), occurs when an attacker gains the trust and rights of a project maintainer and uses them to introduce a backdoor.

**Purpose.** This class shows that open source trust is built on people, and that patient attackers can exploit overburdened maintainers.

**What it includes.** In the xz case, a contributor built credibility over about two years, with pressure on the original maintainer from other accounts, became a co-maintainer, and added a backdoor in test files and in release archives that did not match the repository, targeting remote login on some Linux distributions. An engineer noticed it by chance, investigating unusual slowness, before it reached most stable releases.

**Why it is needed.** Many critical projects depend on one or two unpaid maintainers, and no scanner would have found the backdoor before its discovery.

Several lessons follow for consumers. Building from source repositories rather than release archives, or verifying that archives match the repository, would have exposed the hidden code. Reproducible builds by distributions would have helped. More broadly, the incident made the health of critical dependencies, including the number of active maintainers, a security concern; projects such as the OpenSSF Scorecard measure some of these signals. Funding and support for maintainers is also a supply chain control, if an indirect one.

<a id="sec_11_2_3"></a>

### 11.2.3 Compromised Pipeline Components

**Definition.** A pipeline component compromise, illustrated by the Codecov uploader incident of 2021 and the tj-actions/changed-files incident of March 2025 (CVE-2025-30066), occurs when a tool or action used in many CI pipelines is modified to steal secrets.

**Purpose.** This class shows that third-party pipeline components run with the pipeline’s privileges and must be controlled like dependencies.

**What it includes.** In the Codecov case, attackers modified a script that many customers downloaded and ran in their pipelines, collecting environment variables, including credentials, for several months. In the tj-actions case, attackers changed the version tags of a popular action to point to a malicious commit that printed pipeline secrets into build logs, which were public for open source projects; the compromise was traced to another action used by the project’s maintainers.

**Why it is needed.** Pipelines commonly reference actions by mutable tags and run scripts fetched at build time, so a change upstream reaches every consumer on their next run.

The direct lessons are to pin pipeline components to immutable commits, mirror or vendor critical ones, limit the secrets available to each job, and prefer short-lived, federated credentials so that stolen secrets expire quickly. The tj-actions case also shows cascading compromise: the attackers reached the action through another action its maintainers used. Each organization’s pipeline components have their own dependencies, which is why pinning alone does not remove the need for review.

<a id="sec_11_2_4"></a>

### 11.2.4 Malicious Packages at Scale

**Definition.** Malicious package campaigns publish harmful code to public registries, through typosquats, dependency confusion or hijacked maintainer accounts, sometimes with self-propagating behaviour.

**Purpose.** This class shows the speed and scale at which registry attacks spread.

**What it includes.** The dependency confusion research of 2021, in which a researcher placed packages with the names of internal packages of large companies on public registries and saw them installed inside those companies; the hijacking of popular packages such as ua-parser-js in 2021; the compromise of widely used npm packages after a maintainer was phished in September 2025; and self-replicating npm malware in 2025 that stole tokens from developers and used them to publish infected versions of further packages.

**Why it is needed.** Registry attacks can reach developer machines and build systems worldwide within hours, often before any advisory exists.

Defences focus on consumption: install only from an internal mirror or proxy, enforce scoped or reserved names for internal packages, delay adoption of newly published versions for a short period, block install scripts where possible, and require phishing-resistant authentication for maintainers of the organization’s own published packages. The self-replicating campaigns also show why developer tokens should be short-lived and narrowly scoped: the malware spread by using tokens it found on infected machines.

<a id="sec_11_2_5"></a>

### 11.2.5 Vulnerable Components and Cascading Products

**Definition.** Vulnerable component incidents, illustrated by Log4Shell in December 2021, and cascading product compromises, illustrated by the 3CX incident of 2023, show how a weakness or compromise in one component spreads through products that include it.

**Purpose.** This class shows the importance of knowing what is in every product, the organization’s own and those it buys.

**What it includes.** In the Log4Shell case, a critical vulnerability in a ubiquitous logging library affected countless applications and products, and many organizations spent weeks finding where it was used. In the 3CX case, a compromised desktop application was traced to a trojanized third-party software package installed on an employee’s machine at the vendor, which led to the compromise of the vendor’s build environment.

**Why it is needed.** Without an inventory of components, response to a widespread vulnerability is slow and incomplete; without supplier assurance, compromises in a supplier’s environment reach the organization’s own.

The lesson from Log4Shell is the value of a current inventory of components, by product and service, which software bills of materials provide, as described in <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a>. The lesson from 3CX is that a supplier’s own supply chain is part of the organization’s, and requirements for suppliers, discussed in <a href="#sec-supplier-requirements">Section 11.5</a>, must cover how they build and protect their software.

**Example.** The reference retailer ran a tabletop exercise for each of the five incident classes with the checkout teams and the platform team. For the pipeline component scenario, the teams found that 31 of 40 repositories referenced third-party actions by mutable tags and that pipeline jobs had access to cloud credentials that would have been exposed. For the malicious package scenario, they found that developer machines installed packages directly from public registries. Both findings went into the supply chain improvement plan.

> [!WARNING]
>
> ### Common Pitfall
>
> Fighting the last incident. After a widely reported incident, the organization adds a control for that exact case, such as scanning for one library, and considers supply chain risk handled. The next incident uses a different link. Use incidents to test controls across the whole taxonomy, not to add one control at a time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to use public incidents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Respond to each incident as it happens | No supply chain programme yet | Fast reaction; patchwork of controls |
> | Tabletop exercises per incident class | Programme exists; teams engaged | Tests controls broadly; needs facilitation |
> | Exercises plus red team on delivery system | Mature controls; high exposure | Realistic assurance; costly |

<a id="sec-supply-chain-frameworks"></a>

## 11.3 Frameworks: SLSA, NIST SP 800-161 and SP 800-204D

Several frameworks organize supply chain controls. They differ in scope and audience: some describe technical levels for builds and sources, others enterprise processes for managing suppliers, others how to integrate controls into DevSecOps pipelines. This section introduces the main ones and how they fit together. <a href="#fig-11-3">Figure 11.3</a> shows supply chain frameworks mapped to one control set.



<a id="fig-11-3"></a>

![Supply chain frameworks mapped to one control set](../../assets/diagrams/rendered/ch11-frameworks.png)

*Figure 11.3: Supply chain frameworks mapped to one control set*



<a id="sec_11_3_1"></a>

### 11.3.1 SLSA

**Definition.** Supply-chain Levels for Software Artifacts (<span data-source="slsa-spec">SLSA</span>) is a framework from the Open Source Security Foundation that defines tracks and levels of increasing assurance about how software artefacts are produced.

**Purpose.** SLSA gives producers a roadmap for hardening their builds and sources, and gives consumers a way to specify and verify the assurance they need.

**What it includes.** A build track with levels from basic provenance to hardened, isolated build platforms; a source track, introduced in version 1.2 published in November 2025, with levels for source control practices; provenance and verification summary formats; and a threat model naming attacks at each step of the chain.

**Why it is needed.** Before SLSA, there was no common vocabulary for how much trust a build process deserved; producers and consumers could not agree on what “secure build” meant.

SLSA is deliberately incremental. Build level 1 asks only that provenance exists, describing how an artefact was built. Level 2 requires the provenance to be generated and signed by a hosted build platform. Level 3 requires the platform to isolate builds from each other and to protect signing material from build steps. Most organizations can reach level 2 quickly with hosted CI platforms and work toward level 3 for critical artefacts. The levels are a practical target for <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>.

<a id="sec_11_3_2"></a>

### 11.3.2 NIST SP 800-161

**Definition.** NIST Special Publication 800-161 Revision 1, *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*, describes how organizations identify, assess and mitigate cybersecurity risks throughout their supply chains.

**Purpose.** SP 800-161 provides the enterprise process for supply chain risk management, including suppliers of software, hardware and services.

**What it includes.** Supply chain risk management integrated into enterprise risk management at organization, mission and system levels; controls that extend the NIST SP 800-53 catalogue; guidance on supplier assessment, contracts and monitoring; and appendices on software, including material added in response to Executive Order 14028.

**Why it is needed.** Technical controls on builds do not address the risks of buying software and services; an enterprise process is needed for those.

For most delivery teams, SP 800-161 is background: it shapes how procurement, risk and architecture functions handle suppliers. Its importance for delivery is that it connects the technical controls of this book to the organization’s risk management, so that decisions about suppliers of components, tools and services are made consistently. The enterprise architecture view of third-party risk in [Section 15.2.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_2_5) covers the same ground from the enterprise perspective.

<a id="sec_11_3_3"></a>

### 11.3.3 NIST SP 800-204D

**Definition.** NIST Special Publication 800-204D, *Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*, published in 2024, describes how to build supply chain security into CI/CD pipelines.

**Purpose.** SP 800-204D translates supply chain principles into pipeline practices for cloud-native applications.

**What it includes.** Securing build processes, artefacts and repositories; generating and verifying attestations such as provenance and SBOMs; securing the CI/CD pipeline itself, including its credentials; and integration with zero trust principles.

**Why it is needed.** Organizations need guidance on how to apply supply chain controls in the pipelines they actually run, not only in principle.

SP 800-204D aligns closely with the structure of Part III: source and dependency controls, build integrity, attestations and pipeline hardening. Its value is less in new ideas than in a coherent, citable statement of practice that auditors and customers recognize. Organizations can use it to check the completeness of their pipeline controls.

<a id="sec_11_3_4"></a>

### 11.3.4 Other Frameworks and Standards

**Definition.** Other supply chain frameworks address specific aspects, such as consumption of open source, component verification or regulatory obligations.

**Purpose.** These frameworks fill gaps and provide detailed controls for particular audiences.

**What it includes.** The OpenSSF Secure Supply Chain Consumption Framework (<span data-source="openssf-s2c2f">S2C2F</span>), which describes maturity levels for consuming open source; the OWASP Software Component Verification Standard (<span data-source="owasp-scvs">SCVS</span>); the <span data-source="nist-2022-secure-software-development">Secure Software Development Framework</span> (NIST SP 800-218) practices on protecting software and verifying third-party components; and regulatory frameworks such as the EU <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, which requires manufacturers to exercise due diligence on third-party components.

The main supply chain frameworks focus on different parts of the chain, as the table compares.

<a id="tbl-11-2"></a>



Table 11.2: Software supply chain frameworks and standards compared

| Framework | Focus | Form |
|:---|:---|:---|
| <span data-source="slsa-spec">SLSA</span> | Build and source integrity | Tracks with levels |
| OpenSSF S2C2F | Consuming open source | Maturity levels of practices |
| OWASP SCVS | Verifying components and their supply chain | Verification requirements |
| NIST SP 800-218 (SSDF) | Secure development as a whole | Practices and tasks |
| NIST SP 800-204D | Supply chain security in CI/CD pipelines | Strategies for build, artefacts and attestations |
| EU Cyber Resilience Act | Products placed on the EU market | Legal duties, including due diligence on components |



**Why it is needed.** No single framework covers consumption, production, verification and regulation; organizations combine them.

S2C2F is particularly useful for organizations that mainly consume open source, because it focuses on ingestion: how packages enter the organization, how they are scanned, inventoried, updated and, at higher levels, rebuilt from source. It complements SLSA, which focuses on how artefacts are produced. Together they describe both sides of each link.

<a id="sec_11_3_5"></a>

### 11.3.5 Combining Frameworks

**Definition.** A combined framework mapping relates the controls of several frameworks to the organization’s own control set, so that one implementation satisfies several sources.

**Purpose.** Mapping avoids duplicate work and shows gaps.

**What it includes.** A control catalogue for supply chain security; mappings to <span data-source="slsa-spec">SLSA</span> levels, <span data-source="openssf-s2c2f">S2C2F</span> practices, <span data-source="nist-2022-secure-software-development">SSDF</span> tasks, SP 800-204D strategies and regulatory requirements; owners and evidence for each control; and a roadmap prioritized by risk.

**Why it is needed.** Teams faced with several frameworks either implement one and ignore the others or try to satisfy each separately, wasting effort.

The organization’s control framework, as described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch05-security-requirements-and-control-design.md#sec-control-catalogues), is the natural home for this mapping. For delivery teams, the practical outcome is a short list of controls with clear owners: pin and mirror dependencies, isolate builds, generate provenance and SBOMs, harden pipelines, and assess suppliers. Each control then carries its mapping to the frameworks for evidence.

**Example.** The reference retailer’s platform team assessed checkout against SLSA build levels and S2C2F. Its main artefacts reached build level 1 at best, because provenance was not generated; consumption was at S2C2F level 1, with packages installed directly from public registries. The team set targets of SLSA build level 3 for the order, payments and checkout services within a year, level 2 for all others, and S2C2F level 2 for consumption, mapping each target to the SSDF tasks and CRA requirements it supported.

> [!WARNING]
>
> ### Common Pitfall
>
> Framework shopping. The organization picks the framework whose highest level it already meets and reports compliance, ignoring the links it does not cover. Use frameworks together for the parts they each cover best, map them to one control set, and set level targets by risk.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary supply chain framework.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SLSA as main reference | Organization builds and ships own software | Clear build and source levels; consumption less covered |
> | S2C2F as main reference | Mainly a consumer of open source | Strong on ingestion; production less covered |
> | Own control set mapped to several | Regulated; many audiences for evidence | Complete and reusable; mapping effort |

<a id="sec-assessing-supply-chain-risk"></a>

## 11.4 Assessing Supply Chain Risk

Not every link carries the same risk. A compromise of a pipeline component used in every repository reaches further than a compromise of a library used by one internal tool. This section describes how to map an organization’s supply chain, identify the links with the widest reach and rank risks for action. <a href="#fig-11-4">Figure 11.4</a> shows the path from the supply chain map to risk scenarios.



<a id="fig-11-4"></a>

![From the supply chain map to risk scenarios](../../assets/diagrams/rendered/ch11-supply-chain-map.png)

*Figure 11.4: From the supply chain map to risk scenarios*



<a id="sec_11_4_1"></a>

### 11.4.1 Mapping the Chain

**Definition.** Supply chain mapping is the identification of every component, tool, service and identity involved in producing and delivering the organization’s software.

**Purpose.** A map makes the chain visible and gives a basis for assessing risk link by link.

**What it includes.** Source repositories and their platform; dependencies by ecosystem; base images; pipeline actions, plug-ins and scripts; build runners and caches; artefact registries; signing and deployment credentials; deployment tools; and the external services each step calls.

**Why it is needed.** Most organizations do not know all the third-party components in their pipelines; the first map almost always reveals surprises.

Much of the map can be generated automatically: dependency manifests and lock files, pipeline definitions, image manifests and registry configurations. The remainder, such as scripts fetched at build time or tools installed on runners, needs inspection. The map should be kept current, because pipelines change frequently, and is itself a sensitive document, since it describes an attacker’s options.

<a id="sec_11_4_2"></a>

### 11.4.2 Reach and Privilege

**Definition.** The reach of a supply chain component is the number of systems and artefacts it can affect; its privilege is the access it has when it runs.

**Purpose.** Reach and privilege together identify the components whose compromise would cause the most harm.

**What it includes.** Counting the repositories, pipelines and services that use each component; recording the secrets and permissions available where it runs; identifying components that run on developer machines; and noting components that affect many artefacts, such as base images and build tools.

**Why it is needed.** Effort is limited; it should go to the components with the greatest reach and privilege.

A pipeline action used in every repository, running in jobs with deployment credentials, has very high reach and privilege. A base image used by all services has high reach. A test library used in one repository without secrets has low reach. Ranking components this way often reveals that a handful of shared components, such as a common action, a base image and the build tool, account for most of the risk, and that controls on them have large effect.

<a id="sec_11_4_3"></a>

### 11.4.3 Component Health

**Definition.** Component health is a set of signals about how likely a third-party component is to be compromised, abandoned or slow to fix vulnerabilities.

**Purpose.** Health signals add likelihood to the reach and privilege assessment.

**What it includes.** Number of active maintainers; maintainer authentication practices, such as multi-factor authentication; release practices, such as signed releases and provenance; responsiveness to vulnerabilities; project security practices as measured by tools such as the OpenSSF Scorecard; and the backing organization, if any.

**Why it is needed.** A critical component maintained by one volunteer, with no signed releases, is more likely to be compromised or abandoned than one maintained by a foundation with a security process.

Health signals should be used with care. Small projects are not inherently unsafe, and large ones are not immune. But for components with high reach, low health is a reason to act: pin and mirror the component, review updates more carefully, contribute to its maintenance, or replace it. Scorecard results are an automated starting point, not a verdict.

<a id="sec_11_4_4"></a>

### 11.4.4 Scenario-Based Assessment

**Definition.** Scenario-based assessment estimates the impact of specific supply chain compromise scenarios on the organization, using the map, reach and health information.

**Purpose.** Scenarios make risk concrete for leadership and test whether controls would detect or limit a compromise.

**What it includes.** Scenarios for each class in the taxonomy, applied to the organization’s own components; estimates of what an attacker could reach; the controls that would prevent, detect or limit each scenario; and, where the organization uses quantitative risk methods, estimates of loss.

**Why it is needed.** Abstract supply chain risk is hard to prioritize; a scenario such as “a malicious version of our build plug-in steals deployment credentials” leads to clear decisions.

The scenario approach connects supply chain risk to the risk quantification described in the *Security Architecture Handbook*. For example, the reference retailer’s top risk scenarios included ransomware against stores; a supply chain scenario that gives an attacker deployment credentials for the online platform could be estimated in the same way, allowing leadership to compare investments in supply chain controls with other security spending.

<a id="sec_11_4_5"></a>

### 11.4.5 Continuous Risk Monitoring

**Definition.** Continuous monitoring keeps the supply chain map and risk assessment current as components, pipelines and threats change.

**Purpose.** Monitoring ensures that new high-reach components and new threats are noticed quickly.

**What it includes.** Automated updates of the map from manifests and pipeline definitions; alerts when a new third-party action or base image appears; feeds of malicious package reports and supply chain advisories; periodic review of health signals for high-reach components; and an owner for the assessment.

**Why it is needed.** A one-time assessment becomes outdated within weeks in an active delivery organization.

Alerts on new third-party components in pipelines are especially valuable, because they catch the moment when a team adds a component with high privilege. A policy check, as described in <a href="ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a>, can require that new actions come from an approved list or are pinned and reviewed before use. Monitoring of external advisories ensures that the organization learns quickly when a component it uses is reported as compromised.

**Example.** The reference retailer generated a supply chain map for checkout from manifests, lock files, pipeline definitions and image manifests. It found 2,860 distinct packages, 64 pipeline actions, 9 base images and 23 tools installed on runners. Ranking by reach and privilege showed that 6 pipeline actions used in more than 30 repositories ran in jobs with cloud credentials; three of them were maintained by single individuals. Those six were forked into an internal organization, pinned and reviewed on each update.

> [!WARNING]
>
> ### Common Pitfall
>
> Assessing what is easy to list. The supply chain assessment covers application dependencies, which tools list easily, and ignores pipeline actions, runner tools and scripts fetched at build time, which carry the highest privilege. Map the whole chain, including the delivery system, and rank by reach and privilege.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a high-reach third-party component with weak health signals.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pin and review updates | Component is stable and needed | Limits sudden changes; review effort per update |
> | Fork or vendor internally | Component is small; high privilege | Full control; maintenance burden |
> | Replace | Alternative with better health exists | Removes risk; migration effort |

<a id="sec-supplier-requirements"></a>

## 11.5 Requirements for Software Suppliers

Organizations buy software, components and services as well as building their own. Each supplier is part of the supply chain, and the organization’s assurance depends on theirs. This section describes how to write requirements that suppliers can meet and the organization can verify.

<a id="sec_11_5_1"></a>

### 11.5.1 Which Suppliers Matter

**Definition.** Supplier classification ranks software suppliers by the risk their products and services bring to the organization.

**Purpose.** Classification focuses assessment and contractual effort on suppliers whose compromise would cause the most harm.

**What it includes.** Suppliers of software running in critical services; suppliers of development and delivery tools, such as CI/CD platforms, source control and package registries; suppliers of components embedded in the organization’s products; suppliers of software-as-a-service holding sensitive data; and suppliers with privileged access to the organization’s systems.

**Why it is needed.** Assessing all suppliers equally wastes effort on low-risk ones and gives too little attention to the few that matter most.

Suppliers of delivery tools are easily overlooked. A CI/CD platform, a source control service or a commercial package registry has access to all the organization’s source code and often to its deployment credentials. Their security is as important as that of any production supplier, and their incidents, such as those described in <a href="#sec-supply-chain-incidents">Section 11.2</a>, affect many customers at once.

<a id="sec_11_5_2"></a>

### 11.5.2 Secure Development Attestations

**Definition.** A secure development attestation is a supplier’s formal statement that its software is developed according to specified secure practices, such as those of the NIST <span data-source="nist-2022-secure-software-development">SSDF</span>.

**Purpose.** Attestations give buyers a standard, comparable statement of practice and a basis for contractual accountability.

**What it includes.** Attestation forms such as the US government’s secure software development attestation form, which refers to SSDF practices; statements about build environments, provenance, vulnerability management and component inventories; signature by an accountable officer; and references to supporting evidence. The US form has been optional for federal agencies since January 2026 (OMB memorandum M-26-05).

**Why it is needed.** Generic security questionnaires ask about policies, not about how software is built; attestations focus on development and delivery practices.

Attestations are statements, not proof. Their value is in focusing the supplier on specific practices and creating accountability. For the most critical suppliers, the organization may ask for supporting evidence, such as SBOMs, provenance for releases or third-party assessments. <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> describes how attestations fit into the organization’s own assurance model, including the attestations it gives its customers.

<a id="sec_11_5_3"></a>

### 11.5.3 Transparency Artefacts

**Definition.** Transparency artefacts are machine-readable documents that describe what software contains and how it was built, such as software bills of materials, vulnerability exploitability exchange documents and build provenance.

**Purpose.** These artefacts let the organization verify supplier claims and respond quickly to new vulnerabilities in supplied software.

**What it includes.** SBOMs in a standard format, such as <span data-source="spdx-2024-spdx-specification-3">SPDX</span> or <span data-source="ecma-424">CycloneDX</span>, for each release; VEX documents stating whether known vulnerabilities affect the product; provenance for releases; and delivery of these artefacts with each version.

**Why it is needed.** Without transparency artefacts, the organization depends on suppliers to tell it when a new vulnerability affects their products, which in practice often takes weeks.

The Log4Shell experience showed the value of knowing which purchased products contained a vulnerable component. Organizations with SBOMs from their suppliers could answer within hours; others waited for supplier statements. <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a> covers SBOM and VEX in detail, including how to receive and use them from suppliers. Requirements should specify formats, content and update frequency rather than simply asking for “an SBOM”.

<a id="sec_11_5_4"></a>

### 11.5.4 Contractual Requirements

**Definition.** Contractual supply chain requirements are clauses that oblige suppliers to follow specific practices, notify incidents and vulnerabilities, and provide evidence.

**Purpose.** Contracts turn expectations into enforceable obligations.

**What it includes.** Secure development practices with reference to recognized frameworks; delivery of transparency artefacts; vulnerability notification within defined times; incident notification, including compromises of the supplier’s development or build environment; support periods for security updates; right to audit or to receive third-party assessments; and obligations that flow down to the supplier’s own suppliers.

**Why it is needed.** Without contractual terms, the organization has no basis to require action from a supplier that is slow to fix or disclose.

Requirements should be specific and verifiable. “The supplier shall follow industry best practice” cannot be checked; “the supplier shall provide a <span data-source="ecma-424">CycloneDX</span> or <span data-source="spdx-2024-spdx-specification-3">SPDX</span> SBOM with each release and notify the customer of vulnerabilities rated critical within five working days” can. Regulatory requirements, such as the Cyber Resilience Act’s obligations on manufacturers and NIS2’s requirements on supply chain security, also shape these terms, and procurement and legal teams need guidance from security on what to ask.

<a id="sec_11_5_5"></a>

### 11.5.5 Ongoing Supplier Assurance

**Definition.** Ongoing assurance is the monitoring of suppliers after contract signature, through evidence, events and periodic review.

**Purpose.** Ongoing assurance detects changes in supplier risk and checks that obligations are met.

**What it includes.** Receipt and checking of transparency artefacts with each release; monitoring of public incidents and vulnerability disclosures for supplier products; periodic reassessment of critical suppliers; tracking of notification performance; and exit plans for suppliers whose risk becomes unacceptable.

**Why it is needed.** Supplier risk changes: acquisitions, financial trouble, staff turnover and incidents can all degrade a supplier’s security after the contract is signed.

Automation helps. SBOMs and VEX documents received from suppliers can be loaded into the same findings store as the organization’s own, so that a new vulnerability in a supplied component appears as a finding with an owner. Supplier incidents should trigger a defined assessment: what the organization uses from the supplier, what access the supplier has and what actions to take, connected to the incident response processes of the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch16-incident-playbooks.md#sec-playbook-supplier).

**Example.** The reference retailer classified its software suppliers and identified 14 critical ones for delivery, including the source control and CI/CD platform, the payment provider’s client libraries, the commercial static analyser and the content delivery service. New contracts and renewals for these 14 included SSDF-based attestation, SBOMs with each release in <span data-source="spdx-2024-spdx-specification-3">SPDX</span> or <span data-source="ecma-424">CycloneDX</span>, notification of critical vulnerabilities within five working days and of build environment compromises within 24 hours. In the first year, 9 of the 14 supplied SBOMs; two were missing transitive components and were returned.

> [!WARNING]
>
> ### Common Pitfall
>
> The generic questionnaire. Every supplier receives the same long security questionnaire about policies and certifications. Answers are copied from previous responses and say nothing about how the software is built. Classify suppliers, ask the critical ones for specific, verifiable attestations and transparency artefacts, and write notification obligations into contracts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what to require from critical software suppliers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Certifications and questionnaire | Low-risk suppliers | Little effort; little assurance about development |
> | Attestation plus SBOM and notification terms | Critical suppliers | Specific and verifiable; supplier pushback possible |
> | Attestation, artefacts, provenance and audit rights | Suppliers of components in own products | Strongest assurance; few suppliers can meet it yet |

<a id="sec-supply-chain-worked-example"></a>

## 11.6 Worked Example — Mapping the Checkout’s Supply Chain

**Context and constraints.** After the baseline assessment described in [Chapter 1](ch01-secure-software-delivery-foundations.qmd), which found no SBOMs or provenance and a dependency policy that existed only in a wiki, the reference retailer’s chief information security officer asked for a supply chain risk assessment of checkout to support the year’s investment plan. The board’s risk committee had asked, after reading about a pipeline action compromise in the news, whether the retailer could be affected. The platform team had six weeks and could not slow delivery before the spring campaign.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-11-3"></a>



Table 11.3: Options considered for mapping the checkout’s supply chain

| Option | Approach | Main drawback |
|:---|:---|:---|
| Composition analysis report | Summarize dependency vulnerabilities across repositories | Answers the wrong question; ignores pipelines and build |
| External supply chain audit | Consultancy assesses the chain against frameworks | Costly; findings arrive after the planning cycle |
| Internal map, reach ranking, scenarios and framework gaps | Generate the map, rank components, run scenarios, assess against <span data-source="slsa-spec">SLSA</span> and <span data-source="openssf-s2c2f">S2C2F</span> | Platform team time; depends on automated discovery |



**Outcome.** The platform team built the map from manifests, lock files, pipeline definitions, image manifests and runner configurations, as described in <a href="#sec-assessing-supply-chain-risk">Section 11.4</a>. It ranked components by reach and privilege, ran tabletop scenarios for the five attack classes, and assessed checkout against SLSA build levels and S2C2F. The answer to the board’s question was yes: six pipeline actions used across most repositories ran with long-lived cloud credentials, so a compromise like the one in the news would have exposed production access. The team proposed a plan with five measures: pin and internalize high-reach actions; replace long-lived credentials with federation; install packages only through an internal mirror; generate provenance and SBOMs for all artefacts; and add supplier requirements for the 14 critical delivery suppliers. <a href="#fig-11-5">Figure 11.5</a> shows the checkout supply chain ranked by reach and privilege.



<a id="fig-11-5"></a>

![The checkout supply chain ranked by reach and privilege](../../assets/diagrams/rendered/ch11-checkout-chain-map.png)

*Figure 11.5: The checkout supply chain ranked by reach and privilege*



**Costs and measures.** The assessment took about 30 person-days. The plan was funded at about 0.8 million euros over 12 months, mostly platform team time and an internal registry and mirror. Within six months, all high-reach actions were pinned to commits in an internal organization, the 14 long-lived cloud credentials identified in the baseline were replaced by federation in 11 pipelines with three remaining, and 70% of package installations went through the internal mirror. The board received a one-page summary with the scenarios, the measures and their status each quarter.

**Failure scenario.** Four months into the plan, a malicious version of a widely used test-reporting package was published to the public registry and installed on 12 developer laptops, because laptops were not yet configured to use the internal mirror; only pipelines were. The package collected environment variables, including two developers’ source control tokens with write access. The tokens were revoked within hours of the advisory, and audit logs showed no misuse. The platform team moved developer machines onto the mirror ahead of schedule, shortened token lifetimes for developers, and added developer workstations to the supply chain map as a link in their own right.

> [!NOTE]
>
> ### Review Checklist — Software Supply Chain Threats
>
> - □ The supply chain is mapped from source to running service, including pipelines, runners and tools.
> - □ Risks are recorded for every class: sources, dependencies, build, distribution and delivery system.
> - □ Components are ranked by reach and privilege, and high-reach components have specific controls.
> - □ Health signals are reviewed for high-reach third-party components.
> - □ Tabletop exercises have tested the organization’s response to each class of public incident.
> - □ Targets are set against SLSA build levels and S2C2F, mapped to the organization’s control set.
> - □ Developer workstations are treated as a link in the supply chain.
> - □ Critical software suppliers are identified, including delivery tool suppliers.
> - □ Contracts with critical suppliers require attestations, transparency artefacts and notification times.

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- A taxonomy of supply chain attacks by where the attacker intervenes helps check that controls cover each link.
- Public incidents are the best teachers of supply chain security because they show what attackers actually do.
- <span data-source="slsa-spec">SLSA</span>, NIST SP 800-161, SP 800-204D and <span data-source="openssf-s2c2f">S2C2F</span> differ in scope and audience, and an organization’s own control set can map to several.
- Not every link carries the same risk; reach and health signals decide how a component is handled.
- Suppliers are part of the supply chain, so requirements for them range from questionnaires to attestations, artefacts, provenance and audit rights.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  What scope should supply chain security cover, and what does each scope leave out (<a href="#sec-supply-chain-taxonomy">Section 11.1</a>)?
2.  How can public incidents be used beyond responding to each one as it happens (<a href="#sec-supply-chain-incidents">Section 11.2</a>)?
3.  When should <span data-source="slsa-spec">SLSA</span> or <span data-source="openssf-s2c2f">S2C2F</span> be the main reference, and when an own control set mapped to several frameworks (<a href="#sec-supply-chain-frameworks">Section 11.3</a>)?
4.  How should a high-reach third-party component with weak health signals be handled (<a href="#sec-assessing-supply-chain-risk">Section 11.4</a>)?
5.  In mapping the checkout’s supply chain, how did a malicious package reach developer laptops, and what changed for developer machines (<a href="#sec-supply-chain-worked-example">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- OpenSSF. *Supply-chain Levels for Software Artifacts (SLSA) Specification*, version 1.2. 2025.
- Boyens, J. et al. *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*. NIST SP 800-161 Revision 1, 2022.
- Chandramouli, R. and others. *Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*. NIST SP 800-204D, 2024.
- Open Source Security Foundation. *Secure Supply Chain Consumption Framework (S2C2F)*. Current version.
- Crossley, C. *Software Supply Chain Security*. O’Reilly, 2024.
- ENISA. *Threat Landscape for Supply Chain Attacks*. ENISA, 2021.
- ICT Supply Chain Risk Management Task Force. *Software Acquisition Guide for Government Enterprise Consumers: Software Assurance in the Cyber-Supply Chain Risk Management (C-SCRM) Lifecycle*. CISA,
  2024. 
- ENISA. *Good Practices for Supply Chain Cybersecurity*. ENISA, 2023.
- Cybersecurity and Infrastructure Security Agency and Federal Bureau of Investigation. *Secure by Demand Guide: How Software Customers Can Drive a Secure Technology Ecosystem*. CISA, 2024.

<!-- /library -->

---

← [10. Securing AI-Assisted Development](ch10-securing-ai-assisted-development.md) · [Contents](../../README.md) · [12. Dependency Management](ch12-dependency-management.md) →
