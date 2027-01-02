← [13. Build Integrity and Provenance](ch13-build-integrity-and-provenance.md) · [Contents](../../README.md) · [15. Securing the CI/CD System](ch15-securing-the-ci-cd-system.md) →

<a id="sec-sbom-vex-transparency"></a>

# 14. SBOM, VEX and Transparency

When a critical vulnerability is announced in a widely used component, every organization asks the same question: are we affected, and where? Organizations that can answer in an hour have a current, machine-readable inventory of what is inside each piece of software they build and run. Those that cannot spend days searching repositories, servers and supplier emails. A software bill of materials (SBOM) is that inventory for one piece of software, and a vulnerability exploitability exchange (VEX) document says whether a known vulnerability actually affects it. Together with security advisories, they form the transparency layer of the supply chain: what software contains, and what that means for its security. Regulations now require them for some products. This chapter covers SBOM formats, generating SBOMs across the lifecycle, VEX and advisories, consuming supplier SBOMs and the regulatory obligations. It builds on the dependency inventory of [Chapter 12](ch12-dependency-management.qmd) and the attestations of [Chapter 13](ch13-build-integrity-and-provenance.qmd), and on the overview in [Section 18.6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-supply-chain).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Answering “are we affected?” for a new vulnerability takes days of manual searching.
> - SBOMs are generated once for a compliance request and never used again.
> - Customers ask for SBOMs or VEX documents and the organization cannot produce them consistently.
> - Suppliers send SBOMs that nobody loads or checks.
> - Products with digital elements must meet SBOM obligations under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>.

> [!TIP]
>
> ### Key Takeaway
>
> Generate SBOMs automatically at build time for every artefact, attest and store them with the artefact, load them and supplier SBOMs into a searchable inventory, publish VEX statements so that consumers know which vulnerabilities matter, and meet regulatory obligations as a by-product of this everyday use.

<a id="sec-sbom-formats"></a>

## 14.1 SBOM Formats

An SBOM is useful only if machines can read it and people agree on what it contains. Two formats dominate, each with a long history and broad tool support. This section describes what an SBOM contains, the main formats and the minimum elements that public guidance expects. <a href="#fig-14-1">Figure 14.1</a> shows what an SBOM records.



<a id="fig-14-1"></a>

![What an SBOM records](../../assets/diagrams/rendered/ch14-sbom-content.png)

*Figure 14.1: What an SBOM records*



<a id="sec_14_1_1"></a>

### 14.1.1 What an SBOM Contains

**Definition.** A software bill of materials is a formal, machine-readable record of the components that make up a piece of software, with their identities, versions, relationships and supporting information.

**Purpose.** An SBOM makes the contents of software visible, so that vulnerabilities, licences and other risks in its components can be found quickly and automatically.

**What it includes.** The software described and its supplier; each component with name, version and supplier; unique identifiers such as package URLs; cryptographic hashes; relationships between components, such as “depends on” or “contains”; licence information; the author and timestamp of the SBOM; and the tool and context in which it was generated.

**Why it is needed.** Without an SBOM, knowing what a piece of software contains requires access to its source and build, which consumers of commercial software and even internal teams often lack.

An SBOM describes contents, not quality or risk. It does not say whether a component is vulnerable, only which version is present; vulnerability information comes from databases and from VEX documents discussed in <a href="#sec-vex-advisories">Section 14.3</a>. Keeping these separate is deliberate: the SBOM for a released version does not change, while knowledge about vulnerabilities in its components changes daily.

<a id="sec_14_1_2"></a>

### 14.1.2 SPDX

**Definition.** The Software Package Data Exchange (<span data-source="spdx-2024-spdx-specification-3">SPDX</span>) is an open standard for describing software components, licences, relationships and security information, maintained by the Linux Foundation; version 2.2.1 is published as ISO/IEC 5962:2021, and version 3.0 was released in 2024.

**Purpose.** SPDX provides a standard, widely supported way to exchange SBOM data, with particular strength in licence information.

**What it includes.** Documents describing packages, files and snippets; licence expressions using a standard list of licence identifiers; relationships between elements; external references such as package URLs; and, in version 3.0, a profile-based model covering security, build, AI and dataset information.

**Why it is needed.** An international standard with long history gives SBOMs legal and regulatory standing and broad tool support.

SPDX began as a licence compliance format, and its licence identifiers are used far beyond SBOMs, including in package manifests across many ecosystems. Version 3.0 reorganized the specification into profiles, allowing a document to carry security, build provenance and AI model information alongside the core component data. Tool support for version 3.0 is still maturing, and many organizations produce version 2.3 while preparing to move.

<a id="sec_14_1_3"></a>

### 14.1.3 CycloneDX

**Definition.** <span data-source="ecma-424">CycloneDX</span> is an open standard for bills of materials, developed by the OWASP community and standardized by Ecma International as ECMA-424 in 2024; the second edition, of December 2025, covers CycloneDX 1.7.

**Purpose.** CycloneDX provides a lightweight, security-focused format for SBOMs and related bills of materials.

**What it includes.** Components with identifiers, hashes and licences; dependency graphs; services and data flows; vulnerability and VEX information within the same format; and additional bill types for hardware, machine learning models, cryptographic assets and operations.

**Why it is needed.** Security tooling often needs vulnerability, service and dependency information together; CycloneDX was designed for that use.

CycloneDX’s ability to carry VEX information and to describe machine learning models and cryptographic assets makes it a common choice for security-focused uses, including the machine learning bills of materials mentioned in [Chapter 10](ch10-securing-ai-assisted-development.qmd). In practice, many tools can produce and consume both formats, and converters exist. The choice matters less than generating SBOMs consistently and using them.

<a id="sec_14_1_4"></a>

### 14.1.4 Minimum Elements

**Definition.** Minimum elements are the fields and practices that public guidance considers necessary for an SBOM to be useful.

**Purpose.** Minimum elements give producers and consumers a shared baseline for what an SBOM must contain.

**What it includes.** The <span data-source="cisa-2026-sbom-minimum-elements">2026 minimum elements</span>, published in July 2026 by CISA with the NSA, the FBI and 15 agencies of other countries, which replace the 2021 NTIA baseline: for each component its producer, name, version, identifiers, hash, licence and dependency relationships; for the SBOM itself its author and the author’s signature, a timestamp, its version, its data format and the tool and context that generated it; and practices such as frequency, depth and distribution.

**Why it is needed.** SBOMs that omit versions, identifiers or relationships cannot be matched reliably against vulnerability data.

Identifiers are the most important practical element. A component listed only by name, without a package URL or similar identifier, may be matched to the wrong project or not matched at all. Hashes allow consumers to verify that the component described is the one present. National guidance, such as the German technical guideline TR-03183 (a labelled example), sets similar or stricter requirements and is likely to influence expectations under European regulation.

<a id="sec_14_1_5"></a>

### 14.1.5 Choosing a Format

**Definition.** Format selection is the decision on which SBOM format or formats the organization produces and accepts.

**Purpose.** A clear choice simplifies tooling and makes SBOMs consistent across products.

**What it includes.** The formats required by customers, regulators and partners; the formats supported by the organization’s build, composition and inventory tools; the information the organization needs, such as licences or VEX; and a policy to accept both formats from suppliers.

**Why it is needed.** Producing several formats inconsistently, or forcing suppliers into one, creates work without benefit.

A common policy is to produce one format internally, chosen for tool support, and to be able to export the other on request, while accepting both from suppliers. The reference retailer chose <span data-source="ecma-424">CycloneDX</span> for its own artefacts because its composition analysis and inventory tools used it natively, and accepted <span data-source="spdx-2024-spdx-specification-3">SPDX</span> or CycloneDX from suppliers, as stated in the supplier requirements of [Chapter 11](ch11-software-supply-chain-threats.qmd).

**Example.** The reference retailer reviewed the first SBOMs produced by different tools for the same order service image. One listed 412 components with package URLs and hashes; another listed 280 components, missing the operating system packages in the base image; a third had no relationships. The platform team standardized on one generator integrated in the trusted build template, checked each SBOM against the minimum elements in the pipeline, and rejected SBOMs with components lacking identifiers.

> [!WARNING]
>
> ### Common Pitfall
>
> An SBOM in name only. A tool produces a file in an SBOM format, but it lists components without versions or identifiers, misses the base image and has no relationships. It satisfies a checkbox and is useless in an emergency. Check every SBOM against minimum elements, including identifiers, hashes and relationships, before accepting it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose which SBOM formats to produce.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SPDX only | Licence compliance is a primary use; ISO standard required | Strong licence data; VEX handled separately |
> | CycloneDX only | Security uses; VEX and services needed | Security-focused; licence data adequate |
> | One internal, export the other on request | Diverse customers and regulators | Flexible; conversion must be tested |

<a id="sec-generating-sboms"></a>

## 14.2 Generating SBOMs Across the Lifecycle

An SBOM can describe software at different stages: as designed, as written, as built, as deployed or as running. Each stage sees different things. This section covers when and how to generate SBOMs so that they are accurate, complete and connected to the artefacts they describe. <a href="#fig-14-2">Figure 14.2</a> shows SBOMs across the lifecycle feeding one inventory.



<a id="fig-14-2"></a>

![SBOMs across the lifecycle feeding one inventory](../../assets/diagrams/rendered/ch14-sbom-lifecycle.png)

*Figure 14.2: SBOMs across the lifecycle feeding one inventory*



<a id="sec_14_2_1"></a>

### 14.2.1 SBOM Types by Stage

**Definition.** SBOM types, as described in CISA guidance, distinguish SBOMs by the stage at which they are generated: design, source, build, analysed, deployed and runtime.

**Purpose.** Knowing the type tells consumers what an SBOM can and cannot show.

**What it includes.** Design SBOMs for planned components; source SBOMs from manifests and lock files; build SBOMs generated during the build with knowledge of exactly what was included; analysed SBOMs from inspecting a finished artefact; deployed SBOMs describing what is installed in an environment; and runtime SBOMs from observing what is loaded.

SBOMs produced at different stages describe different things and serve different uses, as the table summarizes.

<a id="tbl-14-1"></a>



Table 14.1: SBOM types by stage and their best use

| Type | Source | Best use |
|:---|:---|:---|
| Design | Planned components | Early licence and risk review |
| Source | Manifests and lock files | Dependency checks in pull requests |
| Build | The build itself | The authoritative record of what a release contains |
| Analysed | Inspection of a finished artefact | Third-party artefacts without a build SBOM |
| Deployed | What is installed in an environment | Finding where a vulnerable component runs |
| Runtime | Observation of what is loaded | Separating installed components from those in use |



**Why it is needed.** A source SBOM may list development dependencies that never ship; an analysed SBOM may miss components that are statically linked; consumers need to know which they hold.

For most organizations, the build SBOM is the most valuable, because the build knows exactly which dependencies were resolved and which files went into the artefact. Analysed SBOMs complement it by finding components the build tooling did not record, such as operating system packages in a base image or binaries copied into a container. Runtime information, such as which packages are loaded in production, helps with the reachability analysis of [Chapter 7](ch07-static-and-composition-analysis.qmd).

<a id="sec_14_2_2"></a>

### 14.2.2 Generating at Build Time

**Definition.** Build-time generation produces an SBOM as part of the build, from the resolved dependency graph and the contents of the artefact.

**Purpose.** Build-time SBOMs are accurate, consistent and tied to a specific artefact digest.

**What it includes.** An SBOM generator in the build template; input from lock files and the package manager’s resolved graph; inspection of the final artefact, including base image layers; the artefact’s digest as the SBOM’s subject; and validation against minimum elements.

**Why it is needed.** SBOMs generated later, or from source alone, drift from what was actually shipped.

Placing SBOM generation in the shared build template, as the reference retailer did, ensures that every artefact built by the template has an SBOM without each team configuring a tool. The SBOM should describe the final artefact by digest, so that consumers can match it unambiguously to what they run. Generating one SBOM per artefact, rather than one per repository, matters when a repository produces several images or packages.

<a id="sec_14_2_3"></a>

### 14.2.3 Attesting and Storing SBOMs

**Definition.** SBOM attestation signs the SBOM as a statement about a specific artefact digest; storage keeps it with the artefact for retrieval.

**Purpose.** Attestation lets consumers trust that an SBOM was produced by the expected component for the artefact they hold; storage makes it findable.

**What it includes.** An <span data-source="in-toto-attestation-framework">in-toto attestation</span> with the SBOM as predicate and the artefact digest as subject; signing by the SBOM generation job’s identity; storage in the container registry next to the artefact; copies in the central inventory; and retention for the life of the artefact and any regulatory period.

**Why it is needed.** An unsigned SBOM file can be altered or mismatched; an SBOM that cannot be found when a vulnerability is announced is useless.

The attestation framework described in [Chapter 13](ch13-build-integrity-and-provenance.qmd) applies directly. An SBOM attested by the build template’s SBOM job, stored with the image and verified at admission if policy requires, becomes part of the artefact’s evidence chain. Deployment policies can require an SBOM attestation for production artefacts, which ensures coverage.

<a id="sec_14_2_4"></a>

### 14.2.4 Operating System and Container Contents

**Definition.** Container SBOM coverage includes not only application dependencies but the operating system packages and other files in the base image and added layers.

**Purpose.** Full coverage ensures that vulnerabilities in base images and system libraries are found.

**What it includes.** Analysis of base image layers; operating system package databases; language runtimes installed in the image; binaries copied or downloaded during image build; and references to the base image’s own SBOM where available.

**Why it is needed.** Many critical vulnerabilities affect system libraries such as compression, TLS or C libraries, which application-level SBOMs do not list.

Base images are a shared dependency with high reach, as described in [Chapter 11](ch11-software-supply-chain-threats.qmd). Generating and publishing an SBOM for each internal base image, and referencing it from the SBOMs of images built on it, avoids repeating the analysis and makes clear which team owns which components. Minimal base images, with few packages, reduce both SBOM size and vulnerability count, which <a href="ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">Chapter 18</a> discusses further.

<a id="sec_14_2_5"></a>

### 14.2.5 Inventory and Search

**Definition.** An SBOM inventory is a central store that holds SBOMs for all artefacts, linked to the services and environments where they run, and supports search by component and version.

**Purpose.** The inventory turns individual SBOMs into an organization-wide answer to “where is this component?”

**What it includes.** Ingestion of build SBOMs and supplier SBOMs; linking of artefacts to deployed services through deployment records or runtime data; search by package URL and version range; continuous matching against vulnerability data; and ownership from the service catalogue.

**Why it is needed.** SBOMs scattered across registries and file shares cannot be searched quickly in an emergency.

The inventory must know not only which artefacts contain a component but which of those artefacts are running, and where. A vulnerable library in an image that was replaced months ago is not an emergency; the same library in the image running in production checkout is. Linking SBOMs to deployment records, or to runtime data from the platform, provides this. The findings store of [Chapter 7](ch07-static-and-composition-analysis.qmd) and tools such as OWASP Dependency-Track (a labelled example) provide this capability.

The inventory should answer the same questions for models as for packages. When a model is withdrawn by its publisher, found to be poisoned or released with a licence change, the team needs to know within minutes which services and products use it, at which version and from which source. Recording models and datasets in the machine learning bill of materials at build time, and loading them into the same inventory as other SBOMs, gives that answer; without it, model use is discovered by asking around, as library use was before SBOMs.

**Example.** The reference retailer’s trusted build template generated a <span data-source="ecma-424">CycloneDX</span> SBOM for every image, covering application dependencies and base image layers, attested it with the SBOM job’s identity and stored it in the registry. The inventory ingested SBOMs automatically and linked them to running workloads through the Kubernetes clusters’ records of deployed digests. After three months, 100% of checkout production images and 91% of all production images had attested SBOMs in the inventory.

> [!WARNING]
>
> ### Common Pitfall
>
> The repository SBOM. SBOMs are generated from repository manifests once a quarter and attached to a compliance folder. They miss base image packages, describe code that may not be deployed and cannot be matched to running artefacts. Generate SBOMs at build time per artefact digest, attest them, and link them to what is running.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when SBOMs are generated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | From source manifests | Quick start; no build integration | Easy; misses system packages and shipped contents |
> | At build time per artefact | Shared build templates exist | Accurate and tied to digests; template work |
> | Build time plus runtime observation | Reachability and deployment accuracy needed | Most complete picture; runtime tooling needed |

<a id="sec-vex-advisories"></a>

## 14.3 VEX and Security Advisories

An SBOM tells consumers which components are present; vulnerability databases tell them which components have known vulnerabilities. Neither tells them whether a vulnerability actually affects the product. VEX documents and security advisories fill that gap. This section covers what they contain, how to produce them and how to use them. <a href="#fig-14-3">Figure 14.3</a> illustrates producing a VEX statement.



<a id="fig-14-3"></a>

![Producing a VEX statement](../../assets/diagrams/rendered/ch14-vex-flow.png)

*Figure 14.3: Producing a VEX statement*



<a id="sec_14_3_1"></a>

### 14.3.1 What VEX Says

**Definition.** A vulnerability exploitability exchange (VEX) document is a machine-readable statement by a producer about whether specific vulnerabilities affect specific products or versions.

**Purpose.** VEX lets producers tell consumers which reported vulnerabilities they can ignore and which need action, reducing wasted effort on both sides.

**What it includes.** Product and version identifiers; vulnerability identifiers; a status for each pair, such as not affected, affected, fixed or under investigation; for “not affected”, a justification, such as the component not being present, the vulnerable code not being present, the code not being in the execution path, or the attacker being unable to control the input; and for “affected”, recommended actions.

Each VEX status tells consumers something different and carries its own detail, as the table shows.

<a id="tbl-14-2"></a>



Table 14.2: VEX statuses and the detail each requires

| Status | Meaning | Detail required |
|:---|:---|:---|
| Not affected | The vulnerability cannot be exploited in this product | Justification, such as the vulnerable code not being in the execution path |
| Affected | The product is exploitable | Recommended actions |
| Fixed | A version of the product contains the fix | The fixed versions |
| Under investigation | Analysis is not complete | An update when analysis ends |



**Why it is needed.** Composition analysis of an SBOM typically reports many vulnerabilities that do not affect the product, as discussed for reachability in [Chapter 7](ch07-static-and-composition-analysis.qmd); without VEX, every consumer repeats the same analysis.

VEX is the producer’s assessment, shared. When the reference retailer’s platform team determines that a vulnerability in a library is not exploitable in the order service because the vulnerable function is never called, a VEX statement records that decision in a form that tools can apply. The same statement can be shared with customers of distributed products, saving them the analysis and the questions.

<a id="sec_14_3_2"></a>

### 14.3.2 VEX Formats

**Definition.** VEX can be expressed in several formats: as a profile of the Common Security Advisory Framework (<span data-source="csaf-2-0">CSAF</span>), in <span data-source="ecma-424">CycloneDX</span>, or in lightweight formats such as OpenVEX.

**Purpose.** Standard formats let VEX statements be consumed automatically by vulnerability management tools.

**What it includes.** CSAF 2.0, an OASIS standard for machine-readable security advisories, with a VEX profile; CycloneDX’s vulnerability and analysis fields; OpenVEX, a minimal format designed for embedding in other systems; and the minimum requirements for VEX described in CISA guidance.

**Why it is needed.** A VEX statement in a PDF or an email cannot be applied by tools; the value comes from automation.

The choice of format often follows the SBOM format and the audience. CSAF is common for vendor security advisories and suits organizations that publish advisories for customers. CycloneDX VEX fits naturally when SBOMs are in CycloneDX. OpenVEX is lightweight for internal use and for attaching to container images. Tools increasingly read all three.

<a id="sec_14_3_3"></a>

### 14.3.3 Producing VEX Statements

**Definition.** VEX production is the process by which the organization analyses vulnerabilities in its products’ components and publishes statements about them.

**Purpose.** A defined process makes VEX statements accurate, consistent and timely.

**What it includes.** Triggers, such as a new vulnerability matching a component in a product’s SBOM; analysis using reachability data, configuration and compensating controls; approval by the product owner or product security for “not affected” statements; publication with the product; and revision when facts change.

**Why it is needed.** A wrong “not affected” statement can lead consumers to ignore a real risk; statements need analysis and accountability.

“Not affected” statements carry the most risk, because consumers act on them by doing nothing. They should be made only with evidence, such as call-graph analysis showing the vulnerable function is unreachable, or confirmation that the vulnerable component is not present in the shipped artefact. Statements should be revisited when the product changes: a code change that starts calling the vulnerable function invalidates the justification. Linking VEX statements to the triage decisions in the findings store, as described in [Chapter 7](ch07-static-and-composition-analysis.qmd), keeps them consistent.

<a id="sec_14_3_4"></a>

### 14.3.4 Security Advisories

**Definition.** A security advisory is a producer’s published notice of a vulnerability in its product, with affected versions, impact, remediation and, where relevant, workarounds.

**Purpose.** Advisories inform customers and users so they can protect themselves.

**What it includes.** Vulnerability identifiers, including CVE identifiers assigned by a CVE numbering authority; affected and fixed versions; severity; description of impact without unnecessary exploit detail; remediation and workarounds; credits to reporters; and machine-readable versions, such as <span data-source="csaf-2-0">CSAF</span> documents.

**Why it is needed.** Customers of products, including connected devices and SDKs, depend on advisories to know when to update; regulation increasingly requires them.

Organizations that ship products regularly may become CVE numbering authorities for their own products, which lets them assign identifiers promptly as part of their disclosure process. Advisories are the public end of the vulnerability handling process covered in Chapters <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> and <a href="ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a>, and of the disclosure programme of [Chapter 9](ch09-penetration-testing-bug-bounty-and-disclosure.qmd). For products under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, manufacturers must also share information about fixed vulnerabilities with users.

<a id="sec_14_3_5"></a>

### 14.3.5 Consuming VEX and Advisories

**Definition.** VEX and advisory consumption is the automated use of statements from suppliers and open source projects to filter and prioritize vulnerability findings.

**Purpose.** Consumption reduces noise by applying producers’ assessments automatically.

**What it includes.** Ingestion of VEX documents and <span data-source="csaf-2-0">CSAF</span> advisories from suppliers and projects; matching to products in the inventory; suppression of findings marked “not affected” with the justification recorded; escalation of findings marked “affected”; and policies on which producers’ statements are trusted.

**Why it is needed.** Without automation, VEX documents from suppliers are read by people, if at all, and the inventory keeps reporting vulnerabilities that suppliers have already assessed.

Trust is a decision. A “not affected” statement from a supplier with a strong security process may be applied automatically; one from an unknown source may need review. Recording the source and justification of every suppression, as for internal triage decisions, keeps the reasoning visible. Over time, the share of findings resolved by supplier VEX is a useful measure of supplier transparency.

**Example.** The reference retailer began publishing OpenVEX statements for its internal images and CSAF advisories with VEX for the loyalty app SDK and kitchen scales firmware. In one quarter, the platform team recorded 142 “not affected” statements for checkout images, each with a justification and approval, and the inventory suppressed the corresponding findings automatically. The retailer registered as a CVE numbering authority for its own products, and assigned identifiers for two firmware vulnerabilities found by fuzzing.

> [!WARNING]
>
> ### Common Pitfall
>
> Not affected, because we said so. A team marks vulnerabilities as not affected to clear a dashboard, without analysis or justification, and the statements are shared with customers. Months later, one of them turns out to be exploitable. Require evidence and approval for every “not affected” statement, record the justification, and revisit statements when the product changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how VEX statements are published.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal use only | Internal services; no external consumers | Reduces own noise; no customer benefit |
> | With products on request | Few customers ask | Low effort; inconsistent delivery |
> | Published with every release in a standard format | Distributed products; regulated | Strong transparency; process and approval needed |

<a id="sec-consuming-supplier-sboms"></a>

## 14.4 Consuming Supplier SBOMs

The organization runs software it did not build: commercial applications, appliances, libraries from vendors, software-as-a-service agents. Supplier SBOMs extend the inventory to them. This section covers how to request, validate, store and use SBOMs from suppliers. <a href="#fig-14-4">Figure 14.4</a> illustrates consuming supplier SBOMs.



<a id="fig-14-4"></a>

![Consuming supplier SBOMs](../../assets/diagrams/rendered/ch14-supplier-sbom.png)

*Figure 14.4: Consuming supplier SBOMs*



<a id="sec_14_4_1"></a>

### 14.4.1 Requesting SBOMs

**Definition.** SBOM requests are the contractual and procurement steps by which the organization obtains SBOMs from software suppliers.

**Purpose.** Clear requests produce SBOMs that are usable, consistent and delivered on time.

**What it includes.** Contract clauses specifying format, minimum elements, depth, delivery with each release and update frequency; procurement questionnaires that ask about SBOM capability; delivery mechanisms, such as a portal, an API or attachment to the artefact; and confidentiality terms where suppliers consider SBOMs sensitive.

**Why it is needed.** Vague requests produce PDFs, spreadsheets or partial lists that cannot be loaded into tools.

The supplier requirements of [Chapter 11](ch11-software-supply-chain-threats.qmd) set the frame: <span data-source="spdx-2024-spdx-specification-3">SPDX</span> or <span data-source="ecma-424">CycloneDX</span>, with each release, meeting minimum elements. Specificity helps suppliers comply: naming the formats, the required fields, whether transitive dependencies must be included, and how SBOMs are delivered avoids disputes. Some suppliers will resist, citing confidentiality; sharing under a non-disclosure agreement, or accepting VEX statements in place of full SBOMs for some products, are possible compromises.

<a id="sec_14_4_2"></a>

### 14.4.2 Validating Supplier SBOMs

**Definition.** SBOM validation checks that a received SBOM is well formed, complete and plausible for the product it describes.

**Purpose.** Validation catches SBOMs that cannot be used before they give false confidence.

**What it includes.** Schema validation against the format specification; checks for minimum elements, such as identifiers and versions; comparison with an analysed SBOM generated by the organization from the delivered artefact, where possible; checks of hashes against delivered files; and feedback to suppliers on gaps.

**Why it is needed.** Many supplier SBOMs are incomplete, missing transitive components or system packages, which leads to missed vulnerabilities.

Comparing a supplier SBOM with one generated by analysing the delivered artefact is the most revealing check. Large differences suggest that the supplier’s SBOM is a source SBOM, missing what the build added, or that it describes a different version. Not every artefact can be analysed, for example software-as-a-service, but for installable software and container images the comparison is cheap and informative.

<a id="sec_14_4_3"></a>

### 14.4.3 Storing and Linking Supplier SBOMs

**Definition.** Supplier SBOM storage places received SBOMs in the same inventory as internal ones, linked to the products and deployments where the supplier’s software runs.

**Purpose.** A single inventory lets one search answer “are we affected?” across built and bought software.

**What it includes.** Ingestion into the central inventory; linking to the supplier, product, version and the systems where it is deployed, from the configuration management database or asset inventory; version tracking as suppliers deliver new releases; and ownership assignments for bought software.

**Why it is needed.** Supplier SBOMs filed separately from internal ones are not searched in an emergency.

The link to deployments is often the hardest part, because bought software is installed and updated through processes outside the delivery pipeline. The asset inventory or configuration management database, as described in the enterprise architecture literature, should record which version of each product runs where, so that the SBOM for that version can be matched. Without this link, the organization knows that a product contains a vulnerable component but not where it runs.

<a id="sec_14_4_4"></a>

### 14.4.4 Acting on Supplier Findings

**Definition.** Acting on supplier findings means turning vulnerabilities found in supplier SBOMs into actions: requests to suppliers, compensating controls or replacement.

**Purpose.** Findings in bought software need a different response from findings in built software, because the organization cannot fix the code.

**What it includes.** Matching against vulnerability data and supplier VEX; contacting suppliers for status and timelines; applying supplier updates; compensating controls, such as network restrictions or configuration changes, while waiting; tracking supplier response against contractual times; and escalation or replacement for suppliers that do not respond.

**Why it is needed.** Without a process, findings in supplier software are noted and forgotten, because no internal team can fix them.

The owner of each bought product, from the asset inventory, is responsible for driving supplier response. The vulnerability management process of <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a> should include supplier findings, with timelines that reflect the supplier’s contractual obligations. Supplier responsiveness, measured over time, informs renewal decisions and the supplier risk assessments of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture).

<a id="sec_14_4_5"></a>

### 14.4.5 Open Source Without SBOMs

**Definition.** Open source components and projects often do not publish SBOMs; consumers generate them by analysing the source or artefacts.

**Purpose.** Generating SBOMs for open source that lacks them completes the inventory.

**What it includes.** Analysis of open source artefacts used directly, such as container images from public registries or binaries; SBOMs for internal mirrors and base images built from open source; and use of SBOMs published by projects and distributions where available.

**Why it is needed.** Open source software used outside the package manager, such as tools in images or appliances, is invisible to dependency-based SBOMs.

Many projects and distributions now publish SBOMs and provenance with their releases, encouraged by registries and by regulation. Where they do, consumers should prefer them, since producers know their contents best. Where they do not, analysed SBOMs generated by the organization fill the gap and should be labelled as such, so that users know their limitations.

**Example.** The reference retailer received SBOMs from 9 of its 14 critical delivery suppliers in the first year. Validation against analysed SBOMs found that two were missing transitive components, as noted in [Chapter 11](ch11-software-supply-chain-threats.qmd), and one described a version older than the one delivered. After feedback, all three were corrected. Supplier SBOMs were loaded into the inventory and linked to deployments through the configuration management database; supplier VEX statements resolved about 40% of findings in supplied software automatically.

> [!WARNING]
>
> ### Common Pitfall
>
> The SBOM folder. Supplier SBOMs are requested, received and saved in a shared folder for audit purposes. When a critical vulnerability is announced, nobody searches them. Load supplier SBOMs into the same inventory as internal ones, link them to deployments, validate them, and include supplier findings in vulnerability management.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what to require from suppliers who resist sharing full SBOMs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full SBOM under NDA | Critical software; supplier capable | Complete inventory; contract negotiation |
> | VEX and advisories only | Supplier refuses SBOM; lower criticality | Less visibility; still actionable statements |
> | Analyse delivered artefacts ourselves | Installable software; supplier unresponsive | Independent view; limited by analysis quality |

<a id="sec-regulatory-sbom"></a>

## 14.5 Regulatory SBOM Obligations

SBOMs have moved from good practice to legal requirement for some products. The obligations differ by jurisdiction and sector, but they share a direction: producers must know what is in their products and be able to show it. This section summarizes the main obligations relevant to software delivery and how to meet them through everyday practice. It is not legal advice.

<a id="sec_14_5_1"></a>

### 14.5.1 The EU Cyber Resilience Act

**Definition.** The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> (CRA) is the EU regulation that sets cybersecurity requirements for products with digital elements placed on the EU market, including an obligation for manufacturers to identify and document components, including by drawing up an SBOM.

**Purpose.** The CRA makes manufacturers responsible for the security of their products, including their components, throughout the support period.

**What it includes.** An SBOM in a commonly used, machine-readable format covering at least the top-level dependencies; inclusion in the technical documentation, provided to market surveillance authorities on request rather than necessarily published; vulnerability handling obligations, including regular testing, disclosure policies and security updates; reporting of actively exploited vulnerabilities, applicable from September 2026; and most other obligations applicable from December 2027.

**Why it is needed.** Manufacturers of connected products, software and components sold in the EU must comply or face penalties and market restrictions.

For the reference retailer, the CRA applies to the kitchen scales and the loyalty mobile app, as products with digital elements under its own brand. The SBOM obligation is modest in scope, top-level dependencies, but the vulnerability handling obligations are broad, and an SBOM with full transitive depth is what makes them practical. Implementing acts and harmonized standards will add detail, and organizations should follow their publication.

<a id="sec_14_5_2"></a>

### 14.5.2 Other Regulations and Frameworks

**Definition.** Other regulations and frameworks that require or encourage SBOMs include US federal procurement requirements, sector regulations and payment industry standards.

**Purpose.** Knowing the obligations in each market and sector avoids surprises and duplicate work.

**What it includes.** US Executive Order 14028 and federal guidance asking software suppliers for SBOMs on request; sector regulators that require SBOMs for regulated devices; <span data-source="pci-dss-4-0-1">PCI DSS</span> version 4.0 requirements to maintain an inventory of bespoke and custom software and its third-party components; NIS2 supply chain security requirements for essential and important entities; and national technical guidelines on SBOM content.

**Why it is needed.** Different customers and regulators ask for overlapping but not identical evidence.

The common factor is a current, accurate inventory of components. An organization that generates SBOMs for every artefact and keeps them in a searchable inventory can meet most of these requirements with reports from the same data. The mapping of requirements to controls, as described in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>, should include SBOM obligations so that evidence is produced once.

<a id="sec_14_5_3"></a>

### 14.5.3 Meeting Obligations Through Practice

**Definition.** Practice-based compliance means meeting regulatory SBOM obligations as a by-product of the everyday use of SBOMs for security, rather than through separate compliance projects.

**Purpose.** SBOMs produced for daily use are more accurate and current than those produced for audits.

**What it includes.** Build-time SBOM generation for every product release; retention for the support period; export of SBOMs in the required format for each product version; links from technical documentation to the SBOM store; and periodic checks that SBOMs meet regulatory content requirements.

**Why it is needed.** SBOMs produced once for an audit are out of date by the next release; regulators and customers expect them for each version.

Retention deserves attention for products with long support periods. The kitchen scales have a support period of six years, as recorded in [Chapter 3](ch03-security-requirements-and-abuse-cases.qmd); SBOMs, provenance and build environments for every firmware version must remain available for that time and the documentation retention period after it. Storing SBOMs and attestations with release artefacts in a long-term archive, with tests that they can still be read, meets this need.

<a id="sec_14_5_4"></a>

### 14.5.4 Sharing SBOMs With Customers

**Definition.** SBOM sharing is the provision of SBOMs, VEX statements and advisories to customers and users of the organization’s products.

**Purpose.** Sharing lets customers manage their own risk and meets contractual and regulatory expectations.

**What it includes.** A policy on which products’ SBOMs are shared and with whom; delivery through a portal, API or with the product; confidentiality terms where needed; VEX statements alongside SBOMs to prevent unnecessary concern; and a contact for questions.

**Why it is needed.** Business customers increasingly require SBOMs in contracts; consumers and their advocates may ask under regulation.

Sharing SBOMs without VEX can create work: customers’ scanners will report every vulnerability in every component, and customers will ask about each. Publishing VEX statements with SBOMs answers most questions in advance. For the loyalty app SDK, used by partners, the reference retailer published SBOMs and VEX with each release on its developer portal.

<a id="sec_14_5_5"></a>

### 14.5.5 Watching the Regulatory Landscape

**Definition.** Regulatory monitoring tracks new and changing requirements for SBOMs and related transparency artefacts.

**Purpose.** Monitoring lets the organization prepare for requirements before they apply.

**What it includes.** Tracking of implementing acts and standards under the CRA; national guidelines; sector regulations; customer contract trends; and updates to format specifications and minimum elements.

**Why it is needed.** SBOM requirements are evolving quickly; requirements discovered late become emergency projects.

The compliance function described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape) owns regulatory monitoring, but delivery teams should know which changes affect them. A short quarterly note from product security on SBOM-related changes, with any actions for the platform team, keeps the two connected.

**Example.** The reference retailer mapped its SBOM obligations: CRA for the kitchen scales and loyalty app, <span data-source="pci-dss-4-0-1">PCI DSS</span> inventory requirements for checkout, NIS2 supply chain requirements as an important entity, and contractual requests from two business partners. All were met from the same build-time SBOMs and inventory, with exports per product version and long-term retention for firmware releases. The CRA technical documentation for the kitchen scales referenced the SBOM store, and a quarterly check validated SBOMs against the German technical guideline as a proxy for future harmonized standards.

> [!WARNING]
>
> ### Common Pitfall
>
> The compliance SBOM. An SBOM is produced manually for a regulatory deadline, describing one version of a product. By the next release, it is outdated, and no process produces another. Generate SBOMs for every release as part of the build, retain them for the support period, and meet obligations by exporting from the same inventory used for security.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of SBOMs for products under regulation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Top-level dependencies only | Minimum legal requirement | Compliant; little use for vulnerability handling |
> | Full transitive depth for applications | Most products | Useful for security; larger documents |
> | Full depth including firmware, OS and hardware components | Connected devices; long support periods | Complete; demanding generation and retention |

<a id="sec-sbom-worked-example"></a>

## 14.6 Worked Example — Answering “Are We Affected?” in One Hour

**Context and constraints.** When Log4Shell was announced in December 2021, the reference retailer took nine days to establish where the vulnerable library was used across its estate, including two days to discover it in a supplier’s warehouse management appliance. The chief information security officer set a target: for the next widely exploited component vulnerability, answer “are we affected, where, and who owns it?” within one hour for built software and within one day for critical supplied software. The platform team had the SBOM generation and inventory described in this chapter partly in place.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-14-3"></a>



Table 14.3: Options considered for answering “are we affected?”

| Option | Approach | Main drawback |
|:---|:---|:---|
| Improve manual runbook | Scripts to search repositories, registries and servers | Still slow; misses supplied software and running state |
| Commercial asset scanning | Agents scan servers and containers for components | Runtime-only view; no supplier software without agents |
| SBOM inventory linked to deployments, supplier SBOMs and VEX | Build SBOMs, supplier SBOMs, deployment links, VEX, rehearsed query | Depends on coverage of SBOMs and deployment links |



**Outcome.** The platform team chose the SBOM inventory. It completed build-time SBOMs for all production images, linked artefacts to running workloads through cluster records and to bought software through the configuration management database, loaded supplier SBOMs and VEX, and wrote a runbook with a saved query by package URL and version range that returned affected services, environments, owners and existing VEX statements. The runbook was rehearsed quarterly with a recent real vulnerability. Six months later, a critical vulnerability was announced in a widely used XML processing library. Within 40 minutes, the inventory showed 23 production images containing affected versions, 9 of them in checkout, and 2 supplied products; VEX analysis by the end of the day classified 14 images as not affected because the vulnerable feature was disabled, and the remaining 9 were patched within three days. <a href="#fig-14-5">Figure 14.5</a> shows the path from vulnerability announcement to owners in under an hour.



<a id="fig-14-5"></a>

![From vulnerability announcement to owners in under an hour](../../assets/diagrams/rendered/ch14-are-we-affected.png)

*Figure 14.5: From vulnerability announcement to owners in under an hour*



**Costs and measures.** Completing SBOM coverage, deployment links and supplier ingestion took about 45 person-days over two quarters, plus about two days per quarter for rehearsals. Time to answer “are we affected?” for built software fell from nine days to 40 minutes; for critical supplied software, one supplier had delivered an SBOM covering the affected component, and the other answered within a day after a contractual request. The board’s risk committee received the timeline as evidence for the supply chain scenario in its risk register.

**Failure scenario.** During the same event, a store system team reported, two days after the inventory query, that the affected library was also present in a reporting tool deployed on virtual machines in the remaining data centre. The tool was built by a pipeline outside the trusted template and had no SBOM, and the virtual machines were not linked to the inventory. It was patched the same day. The platform team added analysed SBOMs for virtual machine images, required SBOMs for every artefact deployed to production regardless of platform, and added a coverage measure, the share of production workloads with an SBOM in the inventory, to the quarterly security report.

> [!NOTE]
>
> ### Review Checklist — SBOM, VEX and Transparency
>
> - □ SBOMs meet minimum elements, including identifiers, hashes and relationships.
> - □ A build-time SBOM is generated for every artefact, including base image contents, and attested.
> - □ SBOMs are stored with artefacts and in a central inventory linked to running workloads and owners.
> - □ “Not affected” VEX statements require evidence and approval and are revisited when products change.
> - □ Products publish advisories and VEX in standard formats.
> - □ Supplier SBOMs are requested specifically, validated, loaded into the inventory and linked to deployments.
> - □ Regulatory SBOM obligations are mapped and met from the same inventory, with retention for support periods.
> - □ The “are we affected?” query is rehearsed, and SBOM coverage of production workloads is measured.

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- An SBOM is useful only if machines can read it and people agree on what it contains; <span data-source="spdx-2024-spdx-specification-3">SPDX</span> and <span data-source="ecma-424">CycloneDX</span> dominate.
- SBOMs can describe software as designed, written, built, deployed or running, and each stage sees different things.
- VEX statements tell consumers whether a known vulnerability actually affects a product.
- Supplier SBOMs extend the inventory to software the organization runs but did not build.
- SBOMs have moved from good practice to legal requirement for some products, with obligations that differ by jurisdiction and sector.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Which SBOM formats should an organization produce, and why (<a href="#sec-sbom-formats">Section 14.1</a>)?
2.  When should SBOMs be generated, and what does runtime observation add to build-time SBOMs (<a href="#sec-generating-sboms">Section 14.2</a>)?
3.  How should VEX statements be published, and what do they add to an SBOM (<a href="#sec-vex-advisories">Section 14.3</a>)?
4.  What can be required from suppliers who resist sharing full SBOMs (<a href="#sec-consuming-supplier-sboms">Section 14.4</a>)?
5.  In answering “are we affected?” in one hour, why was a reporting tool missed, and which SBOM requirements followed (<a href="#sec-sbom-worked-example">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- SPDX. *SPDX Specification 3.0*, AI and Dataset profiles. 2024.
- Ecma International. *ECMA-424: CycloneDX Bill of Materials Specification*. 2nd edition (CycloneDX 1.7), December 2025.
- Cybersecurity and Infrastructure Security Agency, NSA, FBI and international partners. *2026 Minimum Elements for a Software Bill of Materials (SBOM)*. July 2026.
- CISA. *Types of Software Bill of Materials (SBOM) Documents*. 2023.
- CISA. *Minimum Requirements for Vulnerability Exploitability eXchange (VEX)*. 2023.
- OASIS. *Common Security Advisory Framework (CSAF) Version 2.0*. OASIS Standard, 2022.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).
- Cybersecurity and Infrastructure Security Agency. *Framing Software Component Transparency: Establishing a Common Software Bill of Materials (SBOM)*. 3rd edition, CISA, 2024.
- OWASP Foundation. *Software Component Verification Standard (SCVS)*. Version 1.0, OWASP, 2020.
- Hughes, C. and Turner, T. *Software Transparency: Supply Chain Security in an Era of a Software-Driven Society*. Wiley, 2023.

<!-- /library -->

---

← [13. Build Integrity and Provenance](ch13-build-integrity-and-provenance.md) · [Contents](../../README.md) · [15. Securing the CI/CD System](ch15-securing-the-ci-cd-system.md) →
