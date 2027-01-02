← [12. Dependency Management](ch12-dependency-management.md) · [Contents](../../README.md) · [14. SBOM, VEX and Transparency](ch14-sbom-vex-and-transparency.md) →

<a id="sec-build-integrity-provenance"></a>

# 13. Build Integrity and Provenance

Between a reviewed commit and a running service sits the build: the process that fetches dependencies, compiles code, runs tests and produces an artefact such as a container image or a package. Most organizations trust their builds implicitly. If the source is reviewed and the pipeline is theirs, the artefact must be what they intended. Build system attacks, described in [Chapter 11](ch11-software-supply-chain-threats.qmd), break that assumption: a compromised build produces a correctly signed artefact containing code nobody reviewed. Build integrity replaces implicit trust with evidence. Builds become isolated, hermetic and, where possible, reproducible; they produce signed provenance describing exactly how each artefact was made; artefacts are signed with keys or identities that build steps cannot steal; and deployment platforms verify all of this before running anything. This chapter covers each of these and how <span data-source="slsa-spec">SLSA</span> build levels organize them. It extends the packaging practices of [Section 21.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-packaging-containers), and its signing practices rely on the key management and PKI described in the *Security Architecture Handbook*.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say, for a running container image, which commit and pipeline produced it.
> - Builds run on shared, long-lived runners where one job can affect another.
> - Artefacts are unsigned, or signed with a long-lived key stored in the pipeline.
> - Deployment platforms run any image from the registry without checks.
> - Customers or regulators ask for evidence of how software is built.

> [!TIP]
>
> ### Key Takeaway
>
> Make every artefact carry evidence of its origin: build on isolated, ephemeral platforms with declared inputs, generate signed provenance outside the control of build steps, sign artefacts with short-lived identities rather than stored keys, and verify provenance and signatures at deployment so that only artefacts built by the trusted process can run.

<a id="sec-hermetic-reproducible"></a>

## 13.1 Hermetic and Reproducible Builds

A build is trustworthy if its inputs are known and its process cannot be influenced from outside. Hermetic builds control the inputs; reproducible builds allow anyone to check the output. This section covers both, along with the isolation of build environments that underpins them. <a href="#fig-13-1">Figure 13.1</a> shows a hermetic build split into fetch and build phases.



<a id="fig-13-1"></a>

![A hermetic build split into fetch and build phases](../../assets/diagrams/rendered/ch13-build-phases.png)

*Figure 13.1: A hermetic build split into fetch and build phases*



<a id="sec_13_1_1"></a>

### 13.1.1 Ephemeral and Isolated Build Environments

**Definition.** An ephemeral build environment is created fresh for each build and destroyed afterwards; an isolated environment cannot be influenced by other builds running at the same time or before.

**Purpose.** Ephemeral, isolated environments prevent one build, or an attacker in one build, from tampering with another.

**What it includes.** Fresh virtual machines or containers per job; no shared writable state between jobs, such as caches without integrity checks or persistent workspaces; separate environments for builds of untrusted contributions; and runners that cannot reach other runners or production systems.

**Why it is needed.** On long-lived shared runners, a malicious or compromised job can leave behind files, processes or modified tools that affect later builds, as in the SolarWinds case, where an implant on the build system altered every build.

The baseline assessment in [Chapter 1](ch01-secure-software-delivery-foundations.qmd) found three shared, stateful self-hosted runners in the reference retailer’s checkout pipelines. Such runners are convenient, because caches and tools persist, but they turn every job into a potential attacker of every later job. Hosted runners that provide a fresh virtual machine per job solve this by design; self-hosted runners can be made ephemeral by creating them per job from a clean image. <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> covers runner hardening in detail.

<a id="sec_13_1_2"></a>

### 13.1.2 Hermetic Builds

**Definition.** A hermetic build declares all its inputs, such as source, dependencies, tools and configuration, in advance, fetches them with integrity checks, and does not access the network or other undeclared resources during the build.

**Purpose.** Hermeticity ensures that the build’s output depends only on known, verified inputs.

**What it includes.** Dependencies resolved from lock files with hashes before the build starts; pinned toolchains and base images by digest; network access disabled during compilation and packaging; build definitions that list every input; and build systems that enforce declared inputs, such as those designed for hermetic builds.

**Why it is needed.** A build that downloads scripts or packages during execution can be altered by anyone who controls those sources, and its output cannot be reliably reproduced.

Full hermeticity is demanding, and many build systems were not designed for it. A practical path starts with the steps described in [Chapter 12](ch12-dependency-management.qmd): lock files, installation from the internal registry, and pinned versions. The next steps are pinning base images and toolchains by digest and separating a dependency fetch phase, with network access, from a build phase without it. Each step reduces the number of undeclared inputs that could change the output.

<a id="sec_13_1_3"></a>

### 13.1.3 Reproducible Builds

**Definition.** A build is reproducible if building the same source with the same declared environment always produces bit-for-bit identical artefacts.

**Purpose.** Reproducibility allows independent parties to rebuild an artefact and confirm that it matches the published one, detecting tampering in the original build.

**What it includes.** Elimination of non-determinism, such as timestamps, file ordering, random identifiers and build paths embedded in outputs; fixed timestamps, for example through a source date convention; documented build environments; and independent rebuilders that compare results.

Ephemeral, hermetic and reproducible builds are three distinct properties, each answering a different threat, as the table compares.

<a id="tbl-13-1"></a>



Table 13.1: Ephemeral, hermetic and reproducible builds compared

| Property | Means | Protects against | Main technique |
|:---|:---|:---|:---|
| Ephemeral and isolated | Each job runs in a fresh environment | One build tampering with a later one | Fresh virtual machine or container per job |
| Hermetic | The build uses only declared inputs | Unexpected or swapped inputs | Hashed lock files, pinned toolchains, no network |
| Reproducible | The same inputs give the same output, bit for bit | A compromised builder going unnoticed | Removing non-determinism, independent rebuilders |



**Why it is needed.** Provenance and signatures prove who built an artefact and how, but not that the build was not compromised. An independent rebuild that produces the same bytes does.

The Reproducible Builds project has driven this practice in open source distributions, where a large share of packages can now be rebuilt bit for bit. For an organization’s own services, full reproducibility is valuable mainly for the most critical artefacts and for distributed products, such as the kitchen scales firmware, where customers or regulators may ask for evidence years later. Even where full reproducibility is not achieved, reducing non-determinism makes differences between builds easier to explain.

<a id="sec_13_1_4"></a>

### 13.1.4 Build Caches and Their Risks

**Definition.** A build cache stores intermediate results, such as compiled modules or downloaded dependencies, so that later builds can reuse them.

**Purpose.** Caches make builds faster, but they are also a channel through which one build can affect another.

**What it includes.** Content-addressed caches keyed by the hash of inputs; integrity verification when cached items are reused; separation of caches between trusted and untrusted builds, such as main branch builds and builds of external pull requests; and limits on who can write to caches.

**Why it is needed.** A poisoned cache entry, written by a malicious build, can be picked up by a trusted build and included in a release, bypassing source review.

The most important rule is that untrusted builds must never write to caches used by trusted builds. A pull request from a fork, or from an agent identity, should use a separate cache or a read-only view. Some CI platforms have had vulnerabilities in which cache scoping allowed exactly this kind of poisoning, which is why cache configuration belongs in the CI/CD hardening of <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a>.

<a id="sec_13_1_5"></a>

### 13.1.5 Build Definitions as Code

**Definition.** Build definitions are the files that describe how software is built, such as pipeline workflows, build scripts and container build files, stored and reviewed as code.

**Purpose.** Treating build definitions as code makes changes to the build visible, reviewed and attributable.

**What it includes.** Build definitions in the same repository as the code or in a shared, versioned template; code ownership rules on build files; required review for changes; reusable, centrally maintained build templates for common artefact types; and detection of changes to build definitions in pull requests.

**Why it is needed.** An attacker who can change a build definition can change what is built without touching application code.

Reusable build templates, maintained by the platform team and referenced by commit, give consistency and make it possible to reach higher <span data-source="slsa-spec">SLSA</span> levels across many repositories at once. When the provenance generation and signing happen in a template that application teams reference but cannot modify, the build platform can vouch for them in a way that a repository-specific script cannot. This is the basis of the approach in the worked example of <a href="#sec-build-integrity-worked-example">Section 13.6</a>.

**Example.** The reference retailer replaced its three shared self-hosted runners with ephemeral runners created per job from a hardened image, and moved most checkout builds to hosted runners. Base images and toolchains were pinned by digest, and builds were split into a fetch phase through the internal registry and a build phase without network access. Non-determinism was removed from the order service build, which became reproducible; an independent rebuild in a separate cloud account compared digests nightly.

> [!WARNING]
>
> ### Common Pitfall
>
> The pet build server. A self-hosted build server has run for years, accumulating tools, caches and credentials that every job can reach. Nobody knows exactly what is on it, and a single compromised job could alter every later build. Use ephemeral, isolated build environments, separate caches for untrusted builds and pinned, declared inputs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how far to take build determinism.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Ephemeral builds with locked inputs | Most services | Large risk reduction; output may still vary |
> | Hermetic builds without network | Tier 1 services; mature build tooling | Known inputs only; build changes required |
> | Reproducible builds with independent rebuild | Critical artefacts; distributed products | Tampering detectable; most engineering effort |

<a id="sec-slsa-build-levels"></a>

## 13.2 SLSA Build Levels

The <span data-source="slsa-spec">SLSA</span> framework, introduced in [Chapter 11](ch11-software-supply-chain-threats.qmd), organizes build integrity into levels of increasing assurance. Each level addresses specific threats and has requirements for the build platform and for provenance. This section explains the levels of the build track in SLSA version 1.2 and how to use them as targets. <a href="#fig-13-2">Figure 13.2</a> shows the SLSA build levels 1 to 3.



<a id="fig-13-2"></a>

![SLSA build levels 1 to 3](../../assets/diagrams/rendered/ch13-slsa-levels.png)

*Figure 13.2: SLSA build levels 1 to 3*



<a id="sec_13_2_1"></a>

### 13.2.1 Build Level 1: Provenance Exists

**Definition.** At <span data-source="slsa-spec">SLSA</span> build level 1, the build process produces provenance: a document describing how the artefact was built, including the source, the build platform and the top-level inputs.

**Purpose.** Level 1 gives consumers basic information about where an artefact came from, helping with debugging, inventory and detecting mistakes.

**What it includes.** Provenance generated for each artefact in the SLSA provenance format or an equivalent; distribution of provenance with the artefact; and a consistent build process.

**Why it is needed.** Without provenance, an artefact in a registry carries no information about its origin; teams cannot tell which commit or pipeline produced it.

Level 1 provides little protection against tampering, because the provenance can be forged by anyone who controls the build, but it is the foundation for everything else. It also has immediate operational value: when an incident involves a container image, provenance tells responders which commit, pipeline run and dependencies produced it. Most CI platforms can generate level 1 provenance with little effort.

<a id="sec_13_2_2"></a>

### 13.2.2 Build Level 2: Hosted Build Platform

**Definition.** At <span data-source="slsa-spec">SLSA</span> build level 2, builds run on a hosted build platform that generates and signs the provenance itself.

**Purpose.** Level 2 makes provenance harder to forge, because it is signed by the platform rather than written by the build’s own steps.

**What it includes.** A dedicated build platform, hosted or self-managed as a service, rather than a developer machine; provenance generated by the platform with its own signing identity; and consumers who can verify the signature against the platform’s identity.

**Why it is needed.** Provenance written by build steps can be altered by a compromised step; provenance signed by the platform cannot be forged without compromising the platform.

Level 2 protects against tampering after the build, such as replacing an artefact in the registry, and against builds outside the trusted platform, such as a developer pushing an image built on a laptop. Consumers who verify level 2 provenance know that the artefact came from the organization’s build platform. They do not yet know that the build itself was free from interference by other builds or by the build’s own steps, which level 3 addresses.

<a id="sec_13_2_3"></a>

### 13.2.3 Build Level 3: Hardened Builds

**Definition.** At <span data-source="slsa-spec">SLSA</span> build level 3, the build platform isolates builds from one another and prevents build steps from accessing the secret material used to sign provenance.

**Purpose.** Level 3 protects against tampering during the build, including by a compromised or malicious build step, and against influence from other builds.

**What it includes.** Isolation so that a build cannot affect concurrent or later builds, such as ephemeral environments and no shared writable caches; signing keys or identities for provenance that user-defined build steps cannot access; and provenance that accurately reflects the build, generated by a trusted component.

**Why it is needed.** At level 2, a malicious dependency running during the build could influence the provenance or the output; at level 3, the platform’s provenance generation is out of its reach.

Hosted CI platforms increasingly provide level 3 capabilities, often by running provenance generation in a separate, trusted job or reusable workflow that application steps cannot modify, and by signing with a short-lived identity issued to that trusted component. Reaching level 3 is therefore often a matter of configuration and templates rather than building a new platform. It does not make the build hermetic or reproducible, which SLSA treats as separate properties.

<a id="sec_13_2_4"></a>

### 13.2.4 Setting Level Targets

**Definition.** A <span data-source="slsa-spec">SLSA</span> level target is the build level an organization requires for a class of artefacts, based on their risk.

**Purpose.** Targets focus effort on the artefacts where build tampering would cause the most harm.

**What it includes.** Level 3 for artefacts of tier 1 services, distributed products and widely consumed internal libraries and images; level 2 for other production artefacts; level 1 as a minimum for everything built; and a timeline and owners for each target.

**Why it is needed.** Applying the highest level everywhere at once is rarely feasible; without targets, effort is spread thin.

Base images and shared libraries deserve higher targets than their own risk suggests, because their reach is large: a tampered base image affects every service built on it. The reach and privilege ranking of [Chapter 11](ch11-software-supply-chain-threats.qmd) is a good input for targets. Targets should also cover the software the organization publishes for customers, since they may ask for evidence of the level.

<a id="sec_13_2_5"></a>

### 13.2.5 Beyond the Build Track

**Definition.** <span data-source="slsa-spec">SLSA</span>’s tracks address different parts of the chain; version 1.2 adds a source track to the build track, and other properties, such as hermeticity and dependency assurance, are addressed by related practices.

**Purpose.** Understanding what the build track does not cover prevents overconfidence in a level.

**What it includes.** The source track, with levels for source control practices such as history retention, protected branches and review; dependency controls from [Chapter 12](ch12-dependency-management.qmd); hermetic and reproducible builds from <a href="#sec-hermetic-reproducible">Section 13.1</a>; and the verification of provenance at deployment from <a href="#sec-verification-admission">Section 13.5</a>.

**Why it is needed.** An artefact built at level 3 from unreviewed source, or with a malicious dependency, is still compromised; the build track guarantees the build, not its inputs.

The combination is what matters: reviewed source at an appropriate source level, dependencies controlled through an internal registry, a level 3 build platform and verification at deployment. Each covers a different link of the chain described in [Chapter 11](ch11-software-supply-chain-threats.qmd). Reporting a single SLSA level as “the supply chain level” hides this; reporting levels per track and per artefact class is more honest.

**Example.** The reference retailer set targets of build level 3 for the order, payments and checkout services, the shared base images and the kitchen scales firmware, and level 2 for all other production artefacts, as introduced in [Chapter 11](ch11-software-supply-chain-threats.qmd). At the start, no artefact reached level 1. Within six months, all checkout artefacts reached level 2 through the platform’s provenance generation, and the first three reached level 3 through a shared, trusted build template.

> [!WARNING]
>
> ### Common Pitfall
>
> One level to rule them all. The organization announces that it has reached SLSA level 3, meaning that one pipeline template produces level 3 provenance. Source review, dependency controls and deployment verification are not covered, and many artefacts are built outside the template. Report levels per track and artefact class, and verify at deployment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the SLSA build level for a class of artefacts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Level 1 | Internal tools; first step | Traceability; little tamper protection |
> | Level 2 | Production artefacts on hosted CI | Forgery after build prevented; build-time tampering possible |
> | Level 3 | Tier 1 services, base images, products | Build-time tampering prevented; trusted templates needed |

<a id="sec-provenance-attestations"></a>

## 13.3 Provenance and Attestations

Provenance is one kind of attestation: a signed statement about an artefact. Others describe test results, scans, SBOMs or reviews. A common framework for attestations lets the organization record many kinds of evidence and verify them consistently. This section covers provenance content, the attestation framework and how attestations are stored and used. <a href="#fig-13-3">Figure 13.3</a> shows attestations about one artefact, each signed by its producer.



<a id="fig-13-3"></a>

![Attestations about one artefact, each signed by its producer](../../assets/diagrams/rendered/ch13-attestations.png)

*Figure 13.3: Attestations about one artefact, each signed by its producer*



<a id="sec_13_3_1"></a>

### 13.3.1 What Provenance Records

**Definition.** Build provenance is a structured statement that records which artefact was built, by which build platform and process, from which source and inputs, and when.

**Purpose.** Provenance lets consumers check that an artefact came from the expected source through the expected process.

**What it includes.** The artefact’s digest; the builder’s identity; the build type and the external parameters that defined the build, such as the repository, commit and workflow; resolved dependencies where recorded; and metadata such as start and finish times and an invocation identifier.

**Why it is needed.** Policies such as “only deploy images built from the main branch of this repository by the trusted workflow” need exactly this information to be enforceable.

The <span data-source="slsa-spec">SLSA</span> provenance format defines these fields precisely. The most important for verification are the artefact digest, the builder identity and the external parameters, because they answer the questions consumers ask: is this the artefact I have, did the trusted platform build it, and from which source? Fields such as resolved dependencies are useful for investigation and inventory but are not always complete.

<a id="sec_13_3_2"></a>

### 13.3.2 The in-toto Attestation Framework

**Definition.** The <span data-source="in-toto-attestation-framework">in-toto attestation</span> framework defines a standard envelope for signed statements about software artefacts, consisting of a subject (the artefact, identified by digest), a predicate type and a predicate containing the details.

**Purpose.** A common framework allows many kinds of evidence to be produced, stored and verified with the same tools.

**What it includes.** The statement layer identifying subjects by digest; predicate types for <span data-source="slsa-spec">SLSA</span> provenance, SBOMs, vulnerability scan results, test results, code review and others; a signature envelope; and bundles that group attestations with verification material.

**Why it is needed.** Without a common framework, each tool produces evidence in its own format, and verification needs custom code for each.

The framework makes evidence composable. A container image can carry provenance from the build platform, an SBOM from the SBOM generator, a vulnerability scan result from the scanner and a test summary from the test stage, each as a separate signed attestation about the same digest. Deployment policies can then require any combination, such as level 3 provenance and a scan without known exploited vulnerabilities, and verify each signature against the identity of the component that should have produced it.

<a id="sec_13_3_3"></a>

### 13.3.3 Generating Attestations in Pipelines

**Definition.** Attestation generation is the creation and signing of attestations by trusted pipeline components at the moment the evidence is produced.

**Purpose.** Attestations generated where evidence is produced, by components that application steps cannot modify, are trustworthy.

**What it includes.** Provenance generated by the build platform or a trusted template; SBOMs and scan results attested by the scanning step with its own identity; test summaries attested by the test stage; and review attestations generated from source control data.

**Why it is needed.** An attestation produced by a step that the attested build could influence gives little assurance; separation of producer and attested subject is what gives it value.

The identity of the signer is the key element. If every attestation is signed by the same pipeline identity that ran the build steps, a compromised step could sign anything. If provenance is signed by the platform, scan results by the scanning job’s identity and so on, verification can check that each attestation came from the component that should have produced it. Short-lived identities, discussed in <a href="#sec-signing-artifacts">Section 13.4</a>, make this practical without managing many keys.

<a id="sec_13_3_4"></a>

### 13.3.4 Storing and Distributing Attestations

**Definition.** Attestation storage keeps attestations available alongside artefacts for verification by deployment platforms, consumers and auditors.

**Purpose.** Attestations are useful only if verifiers can find them reliably when needed.

**What it includes.** Storage in the container registry next to the image, using the registry’s support for associated artefacts; transparency logs that record signatures publicly or privately; bundles shipped with packages; retention aligned with artefact retention and regulatory periods; and indexing to find attestations by artefact, repository or time.

**Why it is needed.** Attestations stored in a pipeline’s temporary workspace disappear; those scattered across systems cannot be checked at deployment.

Storing attestations in the same registry as the artefacts they describe is now common and simplifies verification: the deployment platform fetches the image and its attestations from one place. Retention matters for regulated products: the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s documentation obligations, for example, extend over the support period of a product, and evidence of how each version was built should remain available for as long.

<a id="sec_13_3_5"></a>

### 13.3.5 Using Attestations Beyond Deployment

**Definition.** Secondary uses of attestations include incident investigation, audit evidence, customer transparency and measurement.

**Purpose.** Attestations produced for deployment verification can answer many other questions at little extra cost.

**What it includes.** Tracing a running artefact back to its commit, pipeline run and dependencies during an incident; producing audit evidence of build and test practices; sharing provenance with customers of distributed products; and measuring the share of artefacts with each kind of attestation.

**Why it is needed.** The same evidence is often requested by several audiences; producing it once, consistently, saves effort.

During an incident, provenance answers questions that otherwise take hours: which version of the service is running, which commit and pipeline produced it, and which dependencies it includes. For audits, attestations replace screenshots and manual statements as evidence that builds followed the defined process, as discussed in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>. For customers of products such as the loyalty app SDK, published provenance lets them verify what they receive.

**Example.** The reference retailer’s trusted build template generated <span data-source="slsa-spec">SLSA</span> provenance signed by the template’s own identity, and separate steps attested SBOMs and vulnerability scan results with their own identities. All attestations were stored in the container registry next to the images and recorded in a private transparency log. During a later incident investigation, responders traced a running image to its commit and pipeline run in minutes, against about half a day in a similar case the year before.

> [!WARNING]
>
> ### Common Pitfall
>
> Self-signed evidence. The build pipeline generates provenance and scan attestations and signs them all with the same pipeline key that its build steps can use. A compromised step can sign whatever it likes. Generate each attestation in a component that the attested build cannot modify, and sign with that component’s own identity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose which attestations to require for production artefacts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provenance only | First step toward verification | Origin verified; no evidence of checks |
> | Provenance and SBOM | Inventory and regulatory needs | Origin and contents known |
> | Provenance, SBOM, scan and test attestations | Tier 1 services; regulated products | Full evidence chain; more pipeline components |

<a id="sec-signing-artifacts"></a>

## 13.4 Signing Artifacts

A signature binds an artefact or attestation to an identity, so that verifiers can check who produced it and that it has not changed. Traditional signing relies on long-lived keys, which are hard to protect and rotate. Newer approaches use short-lived certificates tied to workload identities. This section covers both and how to choose. <a href="#fig-13-4">Figure 13.4</a> shows keyless signing with short-lived certificates and a transparency log.



<a id="fig-13-4"></a>

![Keyless signing with short-lived certificates and a transparency log](../../assets/diagrams/rendered/ch13-keyless-signing.png)

*Figure 13.4: Keyless signing with short-lived certificates and a transparency log*



<a id="sec_13_4_1"></a>

### 13.4.1 Why Sign

**Definition.** Artefact signing applies a cryptographic signature to an artefact or its digest using a private key or identity, so that anyone with the corresponding verification material can check its origin and integrity.

**Purpose.** Signatures let consumers and platforms reject artefacts that were not produced by trusted identities or that changed after production.

**What it includes.** Signatures on container images, packages, binaries and attestations; verification material such as public keys or certificates; a policy saying which identities may sign which artefacts; and verification at the points where artefacts are consumed.

**Why it is needed.** Without signatures, anyone who can write to a registry can replace an artefact, and consumers cannot tell.

Signing is only half of the control. A signature that nobody verifies provides no protection, and organizations sometimes invest in signing while leaving deployment platforms to run unsigned images. Section <a href="#sec-verification-admission">13.5</a> covers verification; signing and verification should be planned together, with the verification policy deciding which identities must sign what.

<a id="sec_13_4_2"></a>

### 13.4.2 Long-Lived Keys and Their Problems

**Definition.** Key-based signing uses a private key held by the producer, often for years, with the public key distributed to verifiers.

**Purpose.** Key-based signing is well understood and works offline, which suits some distribution models.

**What it includes.** Generation of key pairs; storage in hardware security modules or key management services; access controls for signing; rotation and revocation processes; and distribution of public keys to verifiers.

**Why it is needed.** Some ecosystems and regulations expect key-based signing, for example for firmware updates verified by devices.

The difficulty is protecting and rotating the key. A key stored as a pipeline secret can be stolen by any compromised step; a key in a hardware module is safer but harder to use from ephemeral builds. Rotation is often neglected: the baseline in [Chapter 1](ch01-secure-software-delivery-foundations.qmd) found a signing key unrotated for three years, with no clear owner. Where long-lived keys are needed, they belong in a key management service or hardware module, with signing performed by a trusted component and the key never exposed to build steps, as described in the PKI and key management chapters of the *Security Architecture Handbook*.

<a id="sec_13_4_3"></a>

### 13.4.3 Keyless Signing With Short-Lived Certificates

**Definition.** Keyless signing uses short-lived certificates issued to a workload or person based on an identity token, typically from an OpenID Connect provider, so that no long-lived private key needs to be stored.

**Purpose.** Keyless signing removes the burden of protecting and rotating long-lived keys and ties signatures to verifiable identities such as a specific repository and workflow.

**What it includes.** A certificate authority that issues certificates valid for minutes based on an identity token; an ephemeral key pair generated for each signing; a transparency log that records each signature and certificate so that signatures can be verified after the certificate expires; and verification against the expected identity, such as the repository, workflow and branch.

**Why it is needed.** Pipelines already have workload identities through federation; using them for signing avoids creating a new class of secrets to steal.

The Sigstore project provides an open implementation of this model, with a certificate authority, a transparency log and client tools, used by several major package ecosystems and available as a public service or for private deployment. The identity in the certificate, such as “the release workflow of this repository on the main branch”, becomes the thing verifiers trust, rather than a key. This aligns signing with the workload identity practices of <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a>.

<a id="sec_13_4_4"></a>

### 13.4.4 Private or Public Transparency

**Definition.** A transparency log is an append-only, verifiable record of signatures and certificates; it can be public, run by a community, or private, run by the organization.

**Purpose.** Transparency logs let anyone detect signatures made with an identity, including unauthorized ones, and allow verification after short-lived certificates expire.

**What it includes.** Recording of each signature with its certificate; inclusion proofs that verifiers check; monitoring of the log for signatures made with the organization’s identities; and decisions about which artefacts are recorded publicly.

**Why it is needed.** Without a log, a signature made by a stolen identity is indistinguishable from a legitimate one; with a monitored log, it is visible.

The choice between public and private logs depends on what is signed. For open source releases and products distributed to customers, a public log provides transparency that customers can check. For internal artefacts, recording in a public log may reveal information such as repository names, and a private deployment is often preferred. Monitoring the log for unexpected signatures with the organization’s identities is a detection control worth connecting to the security operations team.

<a id="sec_13_4_5"></a>

### 13.4.5 Key and Identity Governance

**Definition.** Signing governance defines which identities may sign which artefacts, who owns them and how they are reviewed, rotated and revoked.

**Purpose.** Governance keeps signing trustworthy over time, beyond the initial setup.

**What it includes.** An inventory of signing identities and keys with owners; a policy mapping artefact types to permitted signing identities; rotation schedules for any long-lived keys; revocation procedures and their testing; and responsibility assignments recorded in a RACI.

**Why it is needed.** Signing setups decay: keys outlive their owners, identities accumulate permissions, and nobody knows how to revoke a compromised key until it happens.

The RACI introduced after the reference retailer’s baseline failure, in which a signing key had no owner, is a small but essential artefact. It names who is responsible for each signing identity, who approves changes, who must be consulted and who is informed of rotations and incidents. Revocation should be rehearsed, because the first time a compromised key needs revoking is a bad time to discover that half the verifiers cache the old key indefinitely.

**Example.** The reference retailer moved container image and attestation signing for checkout to keyless signing with a privately deployed certificate authority and transparency log, using the trusted build template’s workload identity. The kitchen scales firmware kept key-based signing, because devices verify updates offline, with the key moved into a hardware security module and signing performed by a dedicated release job. Every signing identity and key was listed with an owner, and firmware key revocation was rehearsed once a year.

> [!WARNING]
>
> ### Common Pitfall
>
> The signing key in the pipeline. A long-lived signing key is stored as a pipeline secret, available to every job, and never rotated. A compromised dependency in any job can sign malicious artefacts that pass all verification. Prefer keyless signing with workload identities; where keys are needed, keep them in hardware or a key service, used only by a trusted component.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how artefacts are signed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Long-lived key in a key service | Offline verification, such as device firmware | Works offline; key protection and rotation burden |
> | Keyless with public infrastructure | Open source and published artefacts | No keys to protect; public record of signatures |
> | Keyless with private infrastructure | Internal artefacts at scale | No keys; private record; infrastructure to run |

<a id="sec-verification-admission"></a>

## 13.5 Verification at Admission

Provenance and signatures protect nothing until someone checks them. The most effective place to check is the point where artefacts enter production: the deployment platform. This section covers how to verify artefacts at admission, how to write policies and how to handle exceptions. <a href="#fig-13-5">Figure 13.5</a> shows verification at promotion and admission.



<a id="fig-13-5"></a>

![Verification at promotion and admission](../../assets/diagrams/rendered/ch13-admission.png)

*Figure 13.5: Verification at promotion and admission*



<a id="sec_13_5_1"></a>

### 13.5.1 Where to Verify

**Definition.** Verification points are the places where artefacts are checked against policy before use: artefact promotion between registries, deployment pipelines and the runtime platform’s admission control.

**Purpose.** Verification at the right points ensures that only artefacts meeting policy reach production, however they arrive.

**What it includes.** Verification when promoting an artefact from a build registry to a production registry; verification in deployment pipelines before rollout; admission control in the runtime platform, such as a Kubernetes admission controller, that rejects non-compliant workloads; and verification by customers or devices for distributed artefacts.

Each verification point stops a different path for an unverified artefact, as the table shows.

<a id="tbl-13-2"></a>



Table 13.2: Where artefacts are verified and what each point stops

| Point | Who verifies | What it stops |
|:---|:---|:---|
| Promotion between registries | Promotion pipeline | Unverified artefacts reaching the production registry |
| Deployment pipeline | Pipeline before rollout | Unverified artefacts deployed through the normal path |
| Runtime admission | Platform admission controller | Workloads started by any path, including manual ones |
| Customer or device | The receiving system | Tampered artefacts in distribution |



**Why it is needed.** If verification happens only in the deployment pipeline, anyone who can deploy directly to the platform bypasses it.

Admission control in the runtime platform is the strongest point, because it applies to every workload regardless of how it was deployed: through the pipeline, by an operator with cluster access, or by an attacker who stole credentials. Verification earlier, at promotion, gives faster feedback and keeps non-compliant artefacts out of production registries. Using both is common: early checks for feedback, final checks for enforcement. <a href="ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">Chapter 18</a> covers the Kubernetes side in more depth.

<a id="sec_13_5_2"></a>

### 13.5.2 Writing Verification Policies

**Definition.** A verification policy states, for a set of workloads, which signatures and attestations an artefact must carry and what their content must be.

**Purpose.** Policies turn the abstract goal of “trusted artefacts” into precise, enforceable conditions.

**What it includes.** Required signer identities, such as the trusted build template of a specific repository; required provenance fields, such as source repository and branch; required attestations, such as an SBOM or a scan without known exploited vulnerabilities; scope by namespace, cluster or environment; and versioned policies stored as code.

**Why it is needed.** A policy that checks only for any valid signature accepts artefacts signed by any identity the certificate authority trusts, which may include identities an attacker can obtain.

Identity matching is the most common source of weak policies. With keyless signing, a policy must check not only that a certificate is valid but that its identity is the expected one: the right organization, repository, workflow and branch. A policy that accepts any identity from the CI provider would accept images signed by any repository on that provider, including an attacker’s. Policies should be tested with deliberately non-compliant artefacts, as any security control should. Policy as code in general is the subject of <a href="ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a>.

<a id="sec_13_5_3"></a>

### 13.5.3 Rolling Out Enforcement

**Definition.** Enforcement rollout is the staged introduction of verification from audit mode, which logs violations, to enforce mode, which rejects them.

**Purpose.** Staged rollout finds workloads that would be rejected before enforcement causes outages.

**What it includes.** Audit mode across all environments; reports of violations by workload and team; remediation of violations, such as rebuilding images through the trusted template; enforcement first in lower environments, then in production namespaces by tier; and monitoring of rejections after enforcement.

**Why it is needed.** Production platforms run many workloads, including third-party ones, that may not meet a new policy; enforcing without preparation stops them.

Third-party workloads, such as monitoring agents, ingress controllers and vendor images, are a common obstacle. They are not built by the organization’s pipeline and carry their vendors’ signatures, if any. Policies need explicit rules for them: verification against the vendor’s published identity where available, mirroring and re-signing after review where not, or a documented exception. The gradual introduction pattern for gates described in [Chapter 7](ch07-static-and-composition-analysis.qmd) applies here as well.

<a id="sec_13_5_4"></a>

### 13.5.4 Exceptions and Break-Glass

**Definition.** Verification exceptions allow specific workloads to run without meeting policy, under recorded conditions; break-glass allows bypass in emergencies.

**Purpose.** Exceptions and break-glass keep production operable when the verification system fails or a legitimate workload cannot comply.

**What it includes.** Exceptions scoped to a workload, digest and period, with an owner and reason; break-glass procedures requiring two people and generating alerts; review of every use; and monitoring of the verification system itself so that its failure is noticed.

**Why it is needed.** A verification system that fails closed during an incident can prevent the fix from being deployed; without a controlled bypass, teams will disable verification entirely.

The failure mode of the verification system needs a deliberate decision, as discussed for security controls in [Chapter 5](ch05-secure-coding-practices.qmd). Admission control that fails open when the policy engine is unavailable is easy to bypass by making it unavailable; failing closed risks blocking deployments during an outage of the policy engine. Many organizations fail closed for production namespaces, with a tested break-glass path, and fail open with alerts for lower environments.

<a id="sec_13_5_5"></a>

### 13.5.5 Verifying Distributed Artefacts

**Definition.** Consumer-side verification is the checking of signatures and provenance by customers, partners or devices that receive the organization’s artefacts.

**Purpose.** Consumer verification extends trust to people and devices outside the organization’s platforms.

**What it includes.** Published verification material and identities for each product; instructions and tools for customers; device firmware that verifies updates before installing; and provenance for published packages and SDKs.

**Why it is needed.** Customers of distributed products, and regulators, increasingly expect to verify what they receive rather than trust the distribution channel.

For connected devices, verification on the device is essential: the kitchen scales must refuse firmware that is not signed by the manufacturer’s release identity, or an attacker who reaches the update channel could install anything. This is a requirement of secure-by-design product regulation as much as a delivery practice, and it ties build integrity to the vulnerability handling obligations of products with digital elements.

**Example.** The reference retailer deployed an admission controller in the checkout Kubernetes clusters in audit mode for six weeks, which reported 41 workloads without valid provenance, mostly third-party agents and two images pushed manually by an operator. Third-party images were mirrored, reviewed and signed by a platform identity; the manual images were rebuilt through the template. Enforcement started in staging, then in production namespaces for tier 1 services, with a two-person break-glass procedure.

> [!WARNING]
>
> ### Common Pitfall
>
> Any valid signature. The admission policy checks that an image has a valid signature from the public certificate authority but not whose identity signed it. An attacker signs a malicious image with their own repository’s identity, and it is admitted. Match the expected organization, repository, workflow and branch, and test policies with non-compliant artefacts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how admission control behaves when the policy engine is unavailable.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fail open with alerts | Lower environments; immature setup | Availability preserved; bypass by outage possible |
> | Fail closed with break-glass | Production tier 1 namespaces | Strong enforcement; break-glass must be tested |
> | Fail closed with cached decisions | High deployment volume; stable images | Enforcement with resilience; cache must be bounded |

<a id="sec-build-integrity-worked-example"></a>

## 13.6 Worked Example — Reaching SLSA Build Level 3 for the Order Service

**Context and constraints.** At the time of the supply chain assessment, before the platform was hardened ([Chapter 15](ch15-securing-the-ci-cd-system.qmd)), the reference retailer’s order service was tier 1, deployed about 25 times a week, and built by a repository-specific pipeline on a shared self-hosted runner with a long-lived signing key stored as a pipeline secret. The supply chain assessment of [Chapter 11](ch11-software-supply-chain-threats.qmd) set a target of <span data-source="slsa-spec">SLSA</span> build level 3 within a year. The order team could not afford slower builds during the sale preparation, and the platform team wanted a solution that other services could reuse.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-13-3"></a>



Table 13.3: Options considered for reaching SLSA Build Level 3

| Option | Approach | Main drawback |
|:---|:---|:---|
| Harden the existing pipeline | Move key to a key service, make runner ephemeral, add provenance step | Provenance still generated by steps the build controls, which is level 1; from level 2 the hosted platform generates and signs it |
| Dedicated build service | Separate build platform for tier 1 services | Large platform investment; different from other pipelines |
| Trusted reusable build template | Shared template on hosted runners that builds, generates provenance and signs keylessly in isolated jobs | Teams lose some pipeline flexibility; template must be maintained |



**Outcome.** The platform team built a trusted reusable build template. Application repositories referenced it by commit and supplied parameters but could not modify it. The template ran the build on ephemeral hosted runners, with dependencies fetched from the internal registry using the lock file and the build phase without network access. A separate job, which application steps could not influence, generated SLSA provenance and signed the image and provenance keylessly with the template’s workload identity. SBOM and scan attestations were added by their own jobs. The admission controller required, for the order service namespace, provenance from the template identity with the order service repository and main branch. The long-lived signing key was revoked. <a href="#fig-13-6">Figure 13.6</a> shows the trusted build template for the order service.



<a id="fig-13-6"></a>

![The trusted build template for the order service](../../assets/diagrams/rendered/ch13-order-slsa3.png)

*Figure 13.6: The trusted build template for the order service*



**Costs and measures.** Building and testing the template took about 40 person-days of platform team time; migrating the order service took about five days. Build time rose from about 9 to about 10 minutes, then fell to 8 after caching was redesigned with content-addressed, integrity-checked caches separated for pull requests. The order service reached level 3 within four months; payments and checkout followed within two months each using the same template. The admission controller rejected no legitimate deployments after enforcement and two attempts to deploy images built locally.

**Failure scenario.** Two months after enforcement, the admission policy for the order namespace was copied to a new namespace for a returns service, but the copy matched the identity on the organization and template only, not the repository. A developer, testing a fix, built an image of the order service from a personal branch of another repository that used the template, and it was admitted to the returns namespace in staging. A policy review spotted the gap. The platform team made the repository and branch mandatory fields in a policy generator, added tests that tried to admit images from other repositories, and reviewed all namespaces’ policies against the generator.

> [!NOTE]
>
> ### Review Checklist — Build Integrity and Provenance
>
> - □ Builds run in ephemeral, isolated environments, with no writable state shared with untrusted builds.
> - □ Inputs are declared and pinned, and critical builds run without network access during compilation.
> - □ Critical artefacts and distributed products are reproducible or on a path toward it.
> - □ SLSA build level targets are set per artefact class, including base images and products.
> - □ Provenance is generated and signed by a component that build steps cannot modify.
> - □ Attestations are stored with artefacts and kept for the required retention period.
> - □ Signing uses short-lived workload identities, or keys held in hardware and used only by trusted jobs.
> - □ Every signing identity and key has an owner, and revocation is rehearsed.
> - □ Admission control verifies signer identity, repository and branch, and is tested with non-compliant artefacts.
> - □ Devices and customers can verify distributed artefacts.

*Developed as a case:* [Trusted builds for tier 1 services](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/trusted-build/index.html).

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- A build is trustworthy if its inputs are known and its process cannot be influenced from outside; hermetic builds control inputs and reproducible builds let anyone check outputs.
- <span data-source="slsa-spec">SLSA</span> build levels organize build integrity into levels of increasing assurance, each addressing specific threats.
- Provenance is one kind of attestation; others describe tests, scans, SBOMs or reviews.
- Signatures bind artefacts to identities, and keyless signing avoids long-lived keys that are hard to protect.
- Provenance and signatures protect nothing until they are verified, most effectively at admission to production.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  How far should build determinism go, and what does each step cost (<a href="#sec-hermetic-reproducible">Section 13.1</a>)?
2.  Which <span data-source="slsa-spec">SLSA</span> build level suits which class of artefacts (<a href="#sec-slsa-build-levels">Section 13.2</a>)?
3.  Which attestations should production artefacts carry (<a href="#sec-provenance-attestations">Section 13.3</a>)?
4.  What are the trade-offs between a long-lived key and keyless signing with public or private infrastructure (<a href="#sec-signing-artifacts">Section 13.4</a>)?
5.  In reaching SLSA Build Level 3 for the order service, how was an image from another repository admitted to staging, and how was the admission policy tightened (<a href="#sec-build-integrity-worked-example">Section 13.6</a>)?

<a id="sec_13_8"></a>

## 13.8 Further Reading

<!-- library:further-reading ch13 -->

- OpenSSF. *Supply-chain Levels for Software Artifacts (SLSA) Specification*, version 1.2. 2025.
- in-toto project. *in-toto Attestation Framework*. Current specification.
- Sigstore project (OpenSSF). *Sigstore documentation*. Consulted December 2026.
- Reproducible Builds project. *Reproducible Builds documentation*. Current version.
- Torres-Arias, S. and others. “in-toto: Providing Farm-to-Table Guarantees for Bits and Bytes”. *USENIX Security Symposium*, 2019.
- Newman, Z., Meyers, J. S. and Torres-Arias, S. “Sigstore: Software Signing for Everybody”. *ACM Conference on Computer and Communications Security*, 2022.

<!-- /library -->

---

← [12. Dependency Management](ch12-dependency-management.md) · [Contents](../../README.md) · [14. SBOM, VEX and Transparency](ch14-sbom-vex-and-transparency.md) →
