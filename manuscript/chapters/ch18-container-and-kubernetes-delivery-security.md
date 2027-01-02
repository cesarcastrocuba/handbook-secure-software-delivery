← [17. Policy as Code and Guardrails](ch17-policy-as-code-and-guardrails.md) · [Contents](../../README.md) · [19. Secure Release, Deployment and Runtime Feedback](ch19-secure-release-deployment-and-runtime-feedback.md) →

<a id="sec-container-kubernetes-security"></a>

# 18. Container and Kubernetes Delivery Security

Containers changed what a delivery team ships. Instead of an application package installed on a server that someone else maintains, the team ships an image that carries its own operating system libraries, language runtime and tools, and a set of manifests that tell the orchestrator how much privilege, network access and storage the workload gets. Every vulnerability in that image and every permissive setting in those manifests is now the delivery team’s responsibility. The orchestrator, usually Kubernetes, adds its own controls and its own attack surface. This chapter covers the delivery side of container security: minimal and hardened images, scanning and rebuild cadence, workload security settings, cluster and namespace guardrails, and the hand-off to runtime detection. It builds on the configuration and safe change practices in [Section 15.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_2), treats manifests as code in the spirit of [Section 22.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch22-architecture-as-code.md#sec-docs-close-to-code), and leaves cluster platform architecture to the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-container-kubernetes) and runtime detection to the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch07-endpoint-workload-detection.md#sec-linux-container-runtime).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams build images from many different base images, some unmaintained or unknown.
> - Scanners report thousands of image vulnerabilities and nobody knows which matter.
> - A widely publicized base image flaw takes weeks to fix across all services.
> - Workloads run as root, with writable file systems or with broad service account rights.
> - Clusters are shared by many teams without clear namespace boundaries or policies.

> [!TIP]
>
> ### Key Takeaway
>
> Build every image from a small set of minimal, hardened and frequently rebuilt base images; rebuild and redeploy automatically when a base changes; make the secure workload settings the default in templates and enforce them at admission; give each team a namespace with guardrails; and hand runtime sensors a clear description of what normal looks like for each workload.

<a id="sec-minimal-images"></a>

## 18.1 Minimal and Hardened Images

The image is the unit of delivery. Its contents decide how many vulnerabilities a workload carries, what tools an attacker finds after a compromise and how quickly a fix can be shipped. This section describes how to build images that contain only what the workload needs. <a href="#fig-18-1">Figure 18.1</a> shows a multi-stage build onto an approved minimal base.



<a id="fig-18-1"></a>

![A multi-stage build onto an approved minimal base](../../assets/diagrams/rendered/ch18-multistage.png)

*Figure 18.1: A multi-stage build onto an approved minimal base*



<a id="sec_18_1_1"></a>

### 18.1.1 What an Image Contains

**Definition.** A container image is a layered file system plus metadata, including the entry point, user, environment variables and labels, from which the container runtime starts a workload.

**Purpose.** Knowing the layers shows where risk enters: the base image, language runtime, application dependencies, application code and configuration.

**What it includes.** A base layer with operating system libraries; optional package manager and shell; a language runtime; dependencies fetched at build time; the application artefact; and metadata that sets the user, ports and health checks.

**Why it is needed.** Most image vulnerabilities come from layers the team did not write and often did not choose consciously, such as a general-purpose base image pulled from a public registry years ago.

Each layer has a different owner in practice. The platform team usually owns the base and runtime layers, the product team owns dependencies and code, and configuration is shared. Making that ownership explicit in the image build, for example by having product images start only from platform-published bases, is what allows each owner to patch its layers without waiting for the other.

<a id="sec_18_1_2"></a>

### 18.1.2 Minimal Base Images

**Definition.** A minimal base image contains only the libraries needed to run a workload, without a package manager, shell or general-purpose utilities; images built this way are often called distroless.

**Purpose.** Minimal images reduce the number of components that can be vulnerable and remove the tools that an attacker would use after gaining code execution.

**What it includes.** Small operating system layers with essential libraries and certificates; language-specific variants for the JVM, Node.js or static binaries; and debug variants used only outside production.

**Why it is needed.** A general-purpose base image can contain hundreds of packages, most unused by the workload, each one a source of scanner findings and patch work.

Minimal images do change how teams debug. Without a shell, engineers cannot open a session inside a running container to inspect it. Ephemeral debug containers, which attach a separate image with tools to a running pod for a limited time and with audit, replace that habit. Teams should practise the new approach before an incident, not during one.

<a id="sec_18_1_3"></a>

### 18.1.3 Multi-Stage Builds

**Definition.** A multi-stage build uses one or more build stages with compilers and tools, then copies only the resulting artefacts into a final, minimal stage.

**Purpose.** Multi-stage builds keep build tools, source code and caches out of the production image.

**What it includes.** A build stage based on a build image with compilers and package managers; tests run in the build stage; and a final stage that copies the application and its runtime dependencies onto the minimal base.

**Why it is needed.** Single-stage images often ship compilers, package caches, test fixtures and sometimes credentials used during the build, each of which increases risk.

Multi-stage builds also fit the build integrity model of [Chapter 13](ch13-build-integrity-and-provenance.qmd). The build stage runs on an ephemeral runner with dependencies fetched from the internal registry in the fetch phase, and the final stage is assembled without network access. The provenance attestation then records both the build image and the base image by digest, so that a later rebuild can be traced to the same inputs.

<a id="sec_18_1_4"></a>

### 18.1.4 Hardening the Image

**Definition.** Image hardening is the set of build-time settings that reduce what a container can do even if the application is compromised.

**Purpose.** Hardening ensures that the image itself does not depend on privileges or writable locations that the workload settings in <a href="#sec-workload-settings">Section 18.3</a> will remove.

**What it includes.** A non-root user with a fixed numeric identifier; no setuid binaries; application files owned by root and read-only to the runtime user; no secrets in layers or environment variables; explicit labels for source, version and owner; and a health check.

**Why it is needed.** An image that only works as root, or that writes to its own file system, forces teams to weaken workload settings or request exceptions.

Secrets in images deserve special attention. Layers are cached, copied between registries and kept for years; a credential written into an early layer and deleted in a later one remains readable in the image history. Build secrets should be mounted for a single build step and never written to a layer, and secret scanning should run on images as well as on source repositories, as discussed in [Chapter 7](ch07-static-and-composition-analysis.qmd).

<a id="sec_18_1_5"></a>

### 18.1.5 Base Image Governance

**Definition.** Base image governance is the process that decides which base images may be used, who maintains them and how they are published.

**Purpose.** Governance keeps the number of base images small, so that patching one base fixes many workloads.

**What it includes.** A short list of approved bases per runtime; a platform team that builds them from trusted sources with provenance; publication to the internal registry with signatures and SBOMs; deprecation dates for old versions; and an admission policy that allows only approved bases in production.

**Why it is needed.** Without governance, base image choice spreads with copy-paste; a single estate can end up with dozens of bases, each needing its own patching.

The approved list should be short enough to fit on one page and reviewed at least twice a year. Each entry names the runtime, the upstream source, the rebuild cadence and the support end date. When a team needs something the list does not cover, the platform team either extends an existing base or adds a new entry with the same guarantees, rather than allowing an exception that becomes permanent.

**Example.** The reference retailer’s supply chain map in [Chapter 11](ch11-software-supply-chain-threats.qmd) found 9 base images in use across checkout, including two general-purpose distributions last updated more than a year earlier. The platform team replaced them with four approved bases: a minimal JVM runtime, a minimal Node.js runtime, a static base for compiled tools, and a build image used only in build stages. All four were built on the trusted reusable template at <span data-source="slsa-spec">SLSA</span> Build Level 3, signed and published with SBOMs. The median number of operating system packages in a checkout production image fell from 212 to 31, and scanner findings per image fell by about 85 percent.

> [!WARNING]
>
> ### Common Pitfall
>
> Minimal in production, everything in debugging. Teams switch to minimal images but keep a “debug” tag with a shell and tools, and use it in production whenever an incident is hard. The debug image becomes the real production image. Provide ephemeral debug containers with audit instead, and block debug variants at production admission.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a base image strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public general-purpose bases | Small estate; early adoption | Familiar; many packages and findings; no control of cadence |
> | Public minimal bases, pinned | Moderate estate; limited platform capacity | Fewer findings; dependent on upstream cadence |
> | Internally built minimal bases | Many services; platform team in place | Fewest findings and full control; build and maintenance effort |

<a id="sec-image-scanning"></a>

## 18.2 Image Scanning and Rebuild Cadence

An image is secure only on the day it is built. New vulnerabilities are published every day against the components it contains. This section covers scanning images, deciding which findings matter and rebuilding often enough that the answer to most findings is “already fixed in the next build”. <a href="#fig-18-2">Figure 18.2</a> shows how a base image change triggers rebuild, test and redeploy of dependent images.



<a id="fig-18-2"></a>

![Base image change triggers rebuild, test and redeploy of dependent images](../../assets/diagrams/rendered/ch18-rebuild-chain.png)

*Figure 18.2: Base image change triggers rebuild, test and redeploy of dependent images*



<a id="sec_18_2_1"></a>

### 18.2.1 Where to Scan

**Definition.** Image scanning compares the components in an image, identified from its SBOM or by inspecting its layers, with vulnerability databases and advisories.

**Purpose.** Scanning at several points catches vulnerabilities before release and those published after release.

**What it includes.** Scanning in the build pipeline before promotion; continuous scanning of images in the registry; scanning of images running in clusters; and matching against VEX statements to suppress findings shown not to affect the image.

Each scanning point finds a different kind of problem, as the table summarizes.

<a id="tbl-18-1"></a>



Table 18.1: Container scanning points and what each finds

| Point | Finds | Action |
|:---|:---|:---|
| Build pipeline | Known vulnerabilities before promotion | Block or warn by policy |
| Registry, continuously | New vulnerabilities in images already built | Rebuild and redeploy |
| Running clusters | Images that run but are no longer rebuilt | Find owners and replace |
| VEX matching | Findings shown not to affect the image | Suppress with the VEX statement as evidence |



**Why it is needed.** A scan only at build time misses the vulnerabilities disclosed during the weeks or months an image runs in production.

Continuous scanning is cheapest when it works from SBOMs rather than re-reading every image. The SBOM produced at build time, as described in [Chapter 14](ch14-sbom-vex-and-transparency.qmd), lists the components once; a daily job matches all SBOMs of running images against new advisories. This turns a question such as “which running workloads contain this library?” into a query that takes minutes.

<a id="sec_18_2_2"></a>

### 18.2.2 Prioritizing Image Findings

**Definition.** Prioritization ranks image vulnerabilities by their likely impact on the workload, not only by their published severity score.

**Purpose.** Prioritization focuses effort on findings that are exploitable in context and leaves the rest to the regular rebuild cycle.

**What it includes.** Exploitation evidence such as the Known Exploited Vulnerabilities catalogue and exploit prediction scores; whether the vulnerable component is loaded at run time; whether the workload is exposed to the internet; VEX statements; and the service tier.

**Why it is needed.** Unfiltered image scans produce so many findings that teams stop reading them, including the few that matter.

The most effective prioritization is to remove the need for it. With minimal images and a short rebuild cycle, most findings disappear within days without anyone triaging them. Triage effort is then reserved for findings that are exploited in the wild, affect tier 1 services or cannot wait for the next scheduled rebuild. <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a> describes the wider vulnerability management process that these image findings feed.

<a id="sec_18_2_3"></a>

### 18.2.3 Rebuild Cadence

**Definition.** Rebuild cadence is how often images are rebuilt from their sources, picking up the latest base image and dependency patches even when the application code has not changed.

**Purpose.** A regular cadence ensures that every running image is recent, so that fixes reach production without a dedicated project.

**What it includes.** Scheduled rebuilds of base images, for example weekly; automatic rebuilds of dependent images when a base changes; automated tests and promotion; and a maximum image age enforced at admission.

**Why it is needed.** Images of services that rarely change can run for many months, accumulating vulnerabilities that were fixed upstream long ago.

A maximum image age is a simple and effective policy. If admission rejects images older than, say, 30 days, every service must have a working pipeline that can rebuild and redeploy it without manual effort. Services that cannot do so are found by the policy in warn mode long before an urgent patch is needed, which is exactly when the organization should find out.

<a id="sec_18_2_4"></a>

### 18.2.4 Automated Rebuild Chains

**Definition.** An automated rebuild chain is the pipeline logic that detects a new base image version and rebuilds, tests and redeploys every image that depends on it.

**Purpose.** Rebuild chains turn a base image patch into a fleet-wide fix without manual coordination.

**What it includes.** A dependency graph from base images to service images, derived from provenance or build metadata; dependency update tools that open pull requests or trigger builds; test suites that run without human action; progressive deployment; and dashboards of rollout status.

**Why it is needed.** Manual rebuilds across dozens of services take weeks, during which the fleet runs with a known vulnerability.

Rebuild chains depend on trust in automated tests. If a service’s tests are weak, teams will not accept automatic redeployment after a base change, and the chain stops at a pull request waiting for review. Investing in tests for low-change services is therefore part of image security, not only of quality. The worked example in <a href="#sec-container-worked-example">Section 18.6</a> shows how the reference retailer measured this.

<a id="sec_18_2_5"></a>

### 18.2.5 Registry Hygiene

**Definition.** Registry hygiene is the management of images in container registries: what is kept, who can push, how images are referenced and when they are removed.

**Purpose.** Hygiene keeps the registry a trustworthy source and prevents old, vulnerable images from being deployed.

**What it includes.** Separate repositories for build, staging and production promotion; push rights only for trusted pipelines; immutable tags or references by digest; retention policies that remove unreferenced old images; and replication of approved public images through the internal registry.

**Why it is needed.** Registries with mutable tags and broad push rights allow an attacker or a mistake to replace an image that is already approved.

References by digest are the strongest guarantee that what was tested is what runs. Tags are convenient for humans, but a tag can be moved. Deployment manifests should reference images by digest, with the tag kept as an annotation for readability, and the signature verification at admission described in <a href="#sec-cluster-guardrails">Section 18.4</a> should check the digest that will actually run.

**Example.** The reference retailer rebuilt its four base images weekly and on every critical upstream fix. Dependency update tooling opened rebuild pull requests for every service image within an hour of a new base, and services in tiers 2 and 3 with passing tests were merged and deployed automatically. An admission policy warned on production images older than 30 days for three months, then enforced. At the switch, 11 services could not rebuild without manual steps; all were fixed before enforcement.

> [!WARNING]
>
> ### Common Pitfall
>
> Scanning without rebuilding. Teams scan every image and file every finding as a ticket, but rebuild only when application code changes. The backlog grows faster than it can be triaged, and old images of rarely changed services carry most of the risk. Rebuild on a schedule and when bases change; triage only what cannot wait.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a rebuild policy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rebuild on code change only | Few services, all changing often | Simple; low-change services age |
> | Scheduled rebuilds with review | Weak tests; cautious teams | Fresh images; review load on teams |
> | Automatic rebuild and deploy with age limit | Good tests; progressive delivery | Freshest fleet; requires trusted tests and rollback |

<a id="sec-workload-settings"></a>

## 18.3 Workload Security Settings

The manifest decides what a container may do on its node and in the cluster. Secure settings limit the damage of a compromised application; permissive settings can turn a bug in one service into control of a node or a cluster. This section describes the settings that matter most and how to make them the default. <a href="#fig-18-3">Figure 18.3</a> shows workload settings that limit a compromised container.



<a id="fig-18-3"></a>

![Workload settings that limit a compromised container](../../assets/diagrams/rendered/ch18-workload-settings.png)

*Figure 18.3: Workload settings that limit a compromised container*



<a id="sec_18_3_1"></a>

### 18.3.1 Security Context

**Definition.** The security context is the set of pod and container settings that control the user, privileges, Linux capabilities, file system and kernel features available to a container.

**Purpose.** A restrictive security context limits what an attacker can do after compromising the application.

**What it includes.** Running as a non-root user; disallowing privilege escalation; dropping all Linux capabilities and adding back only those required; a read-only root file system; a default seccomp profile; and no host namespaces, host paths or privileged mode.

Each security context setting removes one capability an attacker could use after compromising a container, as the table shows.

<a id="tbl-18-2"></a>



Table 18.2: Security context settings and the attacker capability each removes

| Setting | Value | Attacker capability removed |
|:---|:---|:---|
| User | Non-root | Root rights inside the container |
| Privilege escalation | Disallowed | Gaining more privileges through setuid binaries |
| Linux capabilities | Drop all, add back only those required | Privileged kernel operations |
| Root file system | Read-only | Writing tools or changing the application |
| Seccomp profile | Runtime default | Unusual system calls |
| Host namespaces, host paths, privileged mode | Not allowed | Escape to the node |



**Why it is needed.** Privileged or root containers with host access make container escape and node compromise far easier, and many public incidents have followed that path.

The Kubernetes <span data-source="kubernetes-pod-security-standards">Pod Security Standards</span> group these settings into three levels: privileged, baseline and restricted. The restricted level is achievable for almost all application workloads built from minimal, hardened images. The workloads that genuinely need more, such as node agents and storage drivers, are usually owned by the platform team and can run in separate namespaces with documented exceptions.

<a id="sec_18_3_2"></a>

### 18.3.2 Resources and Isolation

**Definition.** Resource and isolation settings limit the processor, memory and storage a workload may use and decide where it runs.

**Purpose.** These settings protect availability and separate workloads with different sensitivity.

**What it includes.** Resource requests and limits; ephemeral storage limits; node pools or taints for sensitive or untrusted workloads; sandboxed runtimes for code that needs stronger isolation; and topology settings that spread replicas across zones.

**Why it is needed.** A workload without limits can starve its neighbours, whether through a bug or through abuse, and sensitive workloads sharing nodes with untrusted ones raise the impact of a container escape.

Sandboxed runtimes, which add a lightweight virtual machine or a user-space kernel between the container and the host, are worth considering for workloads that run untrusted code, such as build jobs or document conversion. For most application services, a restricted security context on dedicated node pools for each tier gives adequate isolation at lower cost.

<a id="sec_18_3_3"></a>

### 18.3.3 Service Accounts and Workload Identity

**Definition.** A Kubernetes service account is the identity a pod uses to call the Kubernetes API; workload identity federation maps that identity to a cloud identity for calling cloud services.

**Purpose.** Narrow, per-workload identities limit what a compromised pod can do in the cluster and in the cloud.

**What it includes.** One service account per workload; no automatic mounting of API tokens unless needed; short-lived, audience-bound tokens; role bindings scoped to a namespace; and federation to cloud roles with least privilege, replacing static cloud keys in secrets.

**Why it is needed.** Default service accounts with broad roles, or static cloud keys mounted into pods, give an attacker who reaches one pod access far beyond it.

The same federation principle that removed long-lived credentials from pipelines in [Chapter 15](ch15-securing-the-ci-cd-system.qmd) applies to workloads. A pod that needs to read a storage bucket receives a short-lived token for one role, scoped to that bucket, issued because of its service account in its namespace. No key is stored, and a stolen token expires within the hour.

<a id="sec_18_3_4"></a>

### 18.3.4 Network Policy

**Definition.** A network policy declares which pods may connect to which other pods, namespaces and external addresses.

**Purpose.** Network policies limit lateral movement and data exfiltration from a compromised pod.

**What it includes.** A default deny for ingress and egress per namespace; explicit allow rules for required service-to-service calls; egress through controlled gateways for external services; and protection of the cloud metadata endpoint.

**Why it is needed.** Without network policies, every pod in a cluster can reach every other pod and often the internet, so one compromise can spread or leak data freely.

Network policies are easiest to introduce for new services, where the allowed connections are known from the design. For existing services, observed traffic from a service mesh or flow logs can propose initial rules, which teams then review. The threat model from [Chapter 4](ch04-threat-modelling-in-delivery-teams.qmd) is a useful check: a connection that appears in traffic but not in the model deserves a question.

<a id="sec_18_3_5"></a>

### 18.3.5 Secure Defaults in Templates

**Definition.** Secure defaults are workload settings that are already present in the templates, charts or generators teams use to create manifests, so that teams must act to weaken them rather than to apply them.

**Purpose.** Defaults reduce the number of policy violations and exceptions, and make the secure path the fast path.

**What it includes.** A platform-maintained chart or generator with restricted security context, resource limits, per-workload service account, default deny network policy and digest references; tests for the template; and versioned releases consumed by services.

**Why it is needed.** Enforcement without defaults produces a flood of denials and resentment; defaults without enforcement drift as teams edit manifests.

Defaults and enforcement work together. The template makes the secure settings the starting point; admission policies, as described in [Chapter 17](ch17-policy-as-code-and-guardrails.qmd), stop any change that weakens them. Teams that deviate must do so in a visible, reviewed exception, which tells the platform team where the template does not yet fit real needs.

**Example.** The reference retailer’s admission audit in [Chapter 13](ch13-build-integrity-and-provenance.qmd) found 41 non-compliant workloads in checkout. A closer review showed 17 running as root, 26 without resource limits, 9 with writable root file systems and 6 with static cloud keys mounted as secrets. The platform team published a workload chart with restricted defaults and moved all checkout services onto it over two quarters. Static cloud keys were replaced by workload identity federation. Pod Security Admission at the restricted level was enforced in every checkout application namespace; three platform namespaces kept the baseline level with documented exceptions.

> [!WARNING]
>
> ### Common Pitfall
>
> Exceptions by namespace. To unblock a single workload that needs a capability, a team relaxes Pod Security Admission for its whole namespace. Every later workload in that namespace inherits the weaker level silently. Grant exceptions to the specific workload and setting, with an owner and expiry, and keep the namespace at the restricted level.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how workload settings are applied.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Guidance only | Few teams; high trust | Low friction; settings drift |
> | Template defaults | Common chart or generator in use | Most workloads secure; edits can weaken them |
> | Template defaults plus admission enforcement | Shared clusters; regulated workloads | Consistent settings; exception process needed |

<a id="sec-cluster-guardrails"></a>

## 18.4 Cluster and Namespace Guardrails

A cluster shared by several teams needs boundaries: who may deploy where, what may run and how the cluster itself is changed. This section covers the guardrails that the delivery system depends on, leaving the design of the cluster platform to the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-container-kubernetes). <a href="#fig-18-4">Figure 18.4</a> shows guardrails between a team’s deployment and the shared cluster.



<a id="fig-18-4"></a>

![Guardrails between a team’s deployment and the shared cluster](../../assets/diagrams/rendered/ch18-namespace-guardrails.png)

*Figure 18.4: Guardrails between a team’s deployment and the shared cluster*



<a id="sec_18_4_1"></a>

### 18.4.1 Namespaces as Team Boundaries

**Definition.** A namespace is a scope within a Kubernetes cluster for names, access rules, quotas and policies; used as a team boundary, it holds the workloads of one team or service group.

**Purpose.** Namespaces give each team a space where it can deploy freely, with limits that protect other teams.

**What it includes.** One or more namespaces per team, created by infrastructure code; role bindings that give the team’s deploy pipeline rights only in its namespaces; resource quotas; default network policies; labels for tier and owner; and pod security levels.

**Why it is needed.** Without namespace boundaries, any team’s pipeline can change any team’s workloads, and a mistake or compromise in one team affects all.

Namespaces are a soft boundary. They separate access rights and policies, but workloads in different namespaces still share nodes, the control plane and sometimes networks. For workloads with very different sensitivity, such as payment processing and experimental services, separate node pools or separate clusters may be justified, and that decision belongs to the platform architecture.

<a id="sec_18_4_2"></a>

### 18.4.2 Deploy Access and GitOps

**Definition.** GitOps is a deployment model in which the desired state of the cluster is kept in a version-controlled repository, and an agent inside the cluster applies changes from that repository.

**Purpose.** GitOps removes direct human and pipeline access to the cluster API and makes every change reviewed and recorded.

**What it includes.** Environment repositories with manifests referencing images by digest; protected branches and reviews; an in-cluster agent with rights limited to its namespaces; drift detection and correction; and emergency access through audited break-glass roles.

**Why it is needed.** Pipelines and engineers with direct cluster administrator rights are a large attack surface; a stolen credential gives immediate control of production.

GitOps moves the trust question rather than removing it. The environment repository now decides what runs in production, so its protection matters as much as the cluster’s. The branch rulesets, reviews and workflow controls of [Chapter 15](ch15-securing-the-ci-cd-system.qmd) apply to environment repositories, and the in-cluster agent’s own permissions should be split by team or namespace so that one repository cannot change another team’s workloads.

<a id="sec_18_4_3"></a>

### 18.4.3 Admission and Signature Verification

**Definition.** Signature verification at admission checks that each image to be run is signed by a trusted build identity and carries the required attestations, before the workload is created.

**Purpose.** Verification ensures that only images built by trusted pipelines from trusted sources run in production.

**What it includes.** Verification of signatures by digest; policy on the signer identity, source repository and branch; checks on provenance level and SBOM presence; image age; approved base images; and failure behaviour per tier.

**Why it is needed.** Without verification, an attacker who can push to a registry or edit a manifest can run any image, bypassing all the build controls of Part III.

The verification policy is where the work of Chapters <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> and <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> pays off in production. A policy that requires a signature from the trusted reusable build template, for the repository and protected branch that the service belongs to, with <span data-source="slsa-spec">SLSA</span> Build Level 3 provenance for tier 1 services, closes the gap between “built securely” and “running”. <a href="ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a> described how such policies are written, tested and rolled out.

<a id="sec_18_4_4"></a>

### 18.4.4 Cluster Configuration as Code

**Definition.** Cluster configuration as code means that cluster settings, add-ons, admission policies and platform components are defined in version-controlled code and applied through pipelines.

**Purpose.** Configuration as code makes cluster changes reviewable and repeatable and allows comparison with benchmarks.

**What it includes.** Cluster definitions in infrastructure code; managed add-ons and versions pinned; admission policies and webhooks deployed from the policy repository; benchmark checks such as the CIS Kubernetes Benchmark in the pipeline; and drift detection.

**Why it is needed.** Clusters configured by hand drift apart, and a weakened setting in one cluster may go unnoticed until it is exploited.

Managed Kubernetes services take over much of the control plane hardening, but not all. Settings such as API endpoint exposure, audit logging, node image versions, workload identity and add-on versions remain the customer’s responsibility. The infrastructure modules described in [Chapter 16](ch16-infrastructure-as-code-security.qmd) should encode these settings, so that every new cluster starts compliant.

<a id="sec_18_4_5"></a>

### 18.4.5 Cluster Upgrades and Platform Supply Chain

**Definition.** The platform supply chain is the set of components that the cluster itself runs: node images, control plane versions, add-ons, operators, controllers and their charts.

**Purpose.** Managing this supply chain keeps the platform patched and prevents a compromised add-on from undermining every workload.

**What it includes.** An inventory of add-ons and operators with versions and sources; the same signature and provenance checks as for application images; a regular upgrade cadence for the cluster and nodes; and testing of upgrades in non-production clusters.

**Why it is needed.** Operators and controllers often hold cluster-wide privileges; an unvetted chart from a public repository can give its author control of the cluster.

Platform components are easy to overlook because they are installed once and rarely revisited. Treating them as products with owners, versions and rebuild cadence, exactly like application services, closes this gap. The retailer’s supply chain map counted cluster add-ons alongside pipeline actions and base images for this reason.

**Example.** The reference retailer ran checkout on three managed Kubernetes clusters per environment, separated by tier. Each team had namespaces created by infrastructure code, with a GitOps agent per team namespace and no direct pipeline access to the cluster API. Admission verified signatures from the trusted build template by digest, with a signature webhook that failed closed for tier 1 namespaces and failed open with alerting elsewhere. An inventory found 23 cluster add-ons; 4 came from unmaintained public charts and were replaced, and all add-on images were mirrored through the internal registry and verified like application images.

> [!WARNING]
>
> ### Common Pitfall
>
> The cluster-admin pipeline. GitOps is introduced, but the old deployment pipeline keeps its cluster administrator credential “for emergencies” and is still used for routine changes. Attackers target the old path. Remove direct pipeline access once GitOps works, and keep emergency access as audited, time-limited break-glass.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose cluster tenancy for delivery teams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared cluster, namespace per team | Similar sensitivity; strong guardrails | Efficient; soft isolation |
> | Clusters per tier or sensitivity | Regulated or tier 1 workloads | Stronger isolation; more clusters to operate |
> | Cluster per team | Very different needs; large teams | Strong isolation; high cost and drift risk |

<a id="sec-runtime-handoff"></a>

## 18.5 Hand-off to Runtime Detection

Prevention in the delivery system reduces risk but never removes it. Some attacks exploit vulnerabilities that are not yet known; some abuse legitimate functions. Runtime detection watches workloads in production for signs of compromise. This section describes what the delivery system should hand over so that detection works well; the detection practices themselves are covered in the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch07-endpoint-workload-detection.md#sec-linux-container-runtime). <a href="#fig-18-5">Figure 18.5</a> shows runtime detection handing off through the delivery system.



<a id="fig-18-5"></a>

![Runtime detection handing off through the delivery system](../../assets/diagrams/rendered/ch18-runtime-handoff.png)

*Figure 18.5: Runtime detection handing off through the delivery system*



<a id="sec_18_5_1"></a>

### 18.5.1 Runtime Sensors and What They See

**Definition.** A runtime sensor observes container behaviour on the node, such as processes started, files opened, network connections and system calls, and reports events that match rules or deviate from expectations.

**Purpose.** Sensors detect attacks that pass through every delivery control, such as exploitation of an unknown vulnerability.

**What it includes.** Node agents or kernel-level instrumentation; rules for known attack behaviour such as shells in containers or writes to binaries; behaviour baselines per workload; and integration with the security operations platform.

**Why it is needed.** Without runtime visibility, a compromised container may run for months, especially in clusters with many workloads.

Minimal, hardened images make detection easier. In an image with no shell, a shell process is always suspicious. In a read-only file system, any write attempt outside mounted volumes is a strong signal. The delivery choices in sections <a href="#sec-minimal-images">18.1</a> and <a href="#sec-workload-settings">18.3</a> therefore reduce false positives and make runtime rules simpler.

<a id="sec_18_5_2"></a>

### 18.5.2 Describing Expected Behaviour

**Definition.** An expected behaviour profile describes what a workload normally does at run time: its processes, outbound connections, files written and API calls.

**Purpose.** Profiles let runtime sensors distinguish normal from suspicious behaviour per workload.

**What it includes.** Allowed processes and their parents; outbound destinations; writable paths; Kubernetes API calls; and the source of the profile, whether declared by the team, learned from observation or both.

**Why it is needed.** Generic rules miss workload-specific abuse and raise false alarms for workloads with unusual but legitimate behaviour.

The delivery system knows much of the profile already. The manifest declares the entry point, writable volumes and network policy; the threat model names expected connections; the SBOM lists the components. Generating a draft profile from these sources at build time, and letting the team adjust it, gives the detection team a better starting point than learning from traffic alone.

<a id="sec_18_5_3"></a>

### 18.5.3 Deployment Context for Responders

**Definition.** Deployment context is the information a responder needs about a workload: what it is, who owns it, what version is running and how it was built.

**Purpose.** Rich context shortens investigation and lets responders act quickly and correctly.

**What it includes.** Labels for owner, service, tier and data classification; image digest with links to provenance and SBOM; the commit and pull request; the GitOps change that deployed it; and the on-call contact.

**Why it is needed.** Responders who must search for the owner and the version of a suspicious workload lose the first, most valuable hour of an incident.

Labels are only useful if they are complete and correct. Admission policies that require owner, service and tier labels on every workload, as described in [Chapter 17](ch17-policy-as-code-and-guardrails.qmd), keep them so. The image digest then links the running workload to the full evidence chain of the build.

<a id="sec_18_5_4"></a>

### 18.5.4 Response Actions Through the Delivery System

**Definition.** Response actions through the delivery system are containment and recovery steps taken using the same pipelines and repositories as normal changes.

**Purpose.** Using the delivery system for response keeps actions controlled and recorded and avoids risky manual changes under pressure.

**What it includes.** Isolating a workload by applying a deny-all network policy from the environment repository; scaling down or replacing pods; rolling back to a known good image digest; rebuilding from trusted sources; and pre-approved emergency changes for these actions.

**Why it is needed.** Manual containment directly in the cluster is error-prone, may destroy evidence and leaves no reviewable record.

Responders also need to preserve evidence. Before replacing a compromised pod, a snapshot of its file system, memory where possible, and its logs should be taken. Runbooks should say which actions the delivery system performs and which require the security operations team, so that a well-meant rollback does not erase the traces needed to understand the attack.

<a id="sec_18_5_5"></a>

### 18.5.5 Closing the Loop

**Definition.** Closing the loop means feeding what runtime detection and incidents reveal back into the delivery controls.

**Purpose.** Feedback turns each detection into a stronger build, template or policy.

**What it includes.** Reviews of runtime alerts for delivery causes; new admission policies or template defaults; new tests or abuse cases; updated threat models; and metrics on how often runtime findings point to missing delivery controls.

**Why it is needed.** Without feedback, the same weakness causes repeated alerts and incidents, and delivery controls lag behind real attacks.

<a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> develops runtime feedback further as part of secure release and deployment. For containers, the most common feedback is a setting that should have been a default: a workload that wrote to its file system because it was not read-only, or reached the internet because egress was not restricted. Each such case is a candidate for the template and an admission policy.

**Example.** The reference retailer deployed a runtime sensor on all checkout nodes, with rules for shells, package managers and writes to binaries in containers. Because all production images were minimal, these rules produced fewer than five alerts a month, each investigated. Draft behaviour profiles were generated from manifests, network policies and threat models, and reviewed by teams. In one case, an alert for an unexpected outbound connection from a recommendation service revealed a third-party library that sent telemetry to its vendor; egress was blocked and the library configuration changed.

> [!WARNING]
>
> ### Common Pitfall
>
> Sensors without owners. Runtime sensors are deployed but alerts go to a shared mailbox, without context or owners, and are ignored. Route runtime alerts with deployment context to the owning team and the security operations team, and review alert quality regularly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how expected behaviour is defined.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Generic rules only | Early stage; few workloads | Simple; misses workload-specific abuse |
> | Learned profiles | Stable workloads; good observation period | Specific; may learn malicious behaviour as normal |
> | Declared profiles from delivery data, refined by learning | Mature delivery system | Precise and reviewable; requires tooling and team effort |

<a id="sec-container-worked-example"></a>

## 18.6 Worked Example — Rebuilding Every Image Within 48 Hours

**Context and constraints.** At the start of the programme, a critical vulnerability in a widely used system library was published with public exploit code. The reference retailer’s checkout ran about 70 production images. Finding the affected images took a day, and rebuilding them took 19 days: each team rebuilt manually, several images used general-purpose bases that needed other changes, and some low-change services had no working pipeline. The CISO set a target: any critical base image vulnerability fixed in every checkout production image within 48 hours of an upstream patch, without weekend heroics.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-18-3"></a>



Table 18.3: Options considered for rebuilding every image within 48 hours

| Option | Approach | Main drawback |
|:---|:---|:---|
| Emergency procedure | Document a war-room process for critical base flaws | Still manual; depends on people available |
| Hot patching running containers | Patch libraries in running containers | Breaks immutability and provenance; drift |
| Automated rebuild chain | Few approved bases, automatic rebuild, test and progressive deploy, image age limit | Requires base consolidation and reliable tests for every service |



**Outcome.** The platform team chose the automated rebuild chain. It consolidated base images to the four approved bases described in <a href="#sec-minimal-images">Section 18.1</a>, moved every service onto the trusted build template and the workload chart, and built a dependency graph from provenance records linking each service image to its base. Dependency update tooling triggered rebuilds when a base changed. Tier 2 and 3 services with passing tests deployed automatically through progressive delivery; tier 1 services opened pull requests that the owning team approved. An admission policy on image age, 30 days, ensured that every service kept a working pipeline. <a href="#fig-18-6">Figure 18.6</a> shows the path from upstream patch to redeployed fleet in under 48 hours.



<a id="fig-18-6"></a>

![Upstream patch to redeployed fleet in under 48 hours](../../assets/diagrams/rendered/ch18-48h-rebuild.png)

*Figure 18.6: Upstream patch to redeployed fleet in under 48 hours*



**Costs and measures.** The programme took about 55 person-days of platform time and about three days per product team over two quarters, much of it spent improving tests for low-change services. Six months later, a critical library flaw was patched upstream on a Tuesday afternoon. New base images were published within four hours; 68 of 70 production images were rebuilt, tested and deployed within 31 hours, and the remaining two within 44 hours after fixing flaky tests. Median production image age fell from 96 days to 9 days.

**Failure scenario.** During that event, the dashboard showed every image rebuilt, yet the runtime inventory still listed one workload with the vulnerable library. A loyalty batch job, built from a separate repository imported from an acquired team, copied the library into its image from a vendored directory rather than from the base. Its SBOM showed the library, but the rebuild chain only followed base image relationships. The job was patched by hand the next morning. The team added a check that matched SBOM contents, not only base lineage, against the advisory, and moved the vendored library to the internal registry.

> [!NOTE]
>
> ### Review Checklist — Container and Kubernetes Delivery Security
>
> - □ Production images start only from a short list of approved, minimal, signed base images.
> - □ Images are built in multiple stages, run as non-root and contain no secrets.
> - □ Images are scanned at build, in the registry and in clusters, using SBOMs and VEX.
> - □ Base images are rebuilt on a schedule, and dependent images are rebuilt and redeployed automatically.
> - □ Production images are referenced by digest and have a maximum age enforced at admission.
> - □ Workloads use restricted security contexts, resource limits, per-workload identities and default deny network policies from templates.
> - □ Namespaces are created by code, with team-scoped deploy access through GitOps.
> - □ Admission verifies signatures, provenance and approved bases, with failure modes decided per tier.
> - □ Cluster configuration and add-ons are managed as code and treated as a supply chain.
> - □ Runtime sensors receive expected behaviour and deployment context, and findings feed back into templates and policies.

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- The image is the unit of delivery, and its contents decide how many vulnerabilities a workload carries and what an attacker finds after a compromise.
- An image is secure only on the day it is built, so scanning and a rebuild cadence keep it current.
- Workload settings in the manifest limit what a compromised container can do on its node and in the cluster.
- Clusters shared by several teams need boundaries on who deploys where, what may run and how the cluster changes.
- Prevention never removes all risk, so the delivery system hands expected behaviour to runtime detection.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  What are the trade-offs of public general-purpose bases, pinned public minimal bases and internally built minimal bases (<a href="#sec-minimal-images">Section 18.1</a>)?
2.  What rebuild policy keeps images current without surprising teams (<a href="#sec-image-scanning">Section 18.2</a>)?
3.  How should workload security settings be applied (<a href="#sec-workload-settings">Section 18.3</a>)?
4.  How should cluster tenancy be chosen for delivery teams (<a href="#sec-cluster-guardrails">Section 18.4</a>)?
5.  In rebuilding every image within 48 hours, why did one batch job keep the vulnerable library, and which check was added (<a href="#sec-container-worked-example">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- NIST SP 800-190. *Application Container Security Guide*. National Institute of Standards and Technology, 2017.
- Center for Internet Security. *CIS Benchmarks*. Consulted December 2026. CIS Kubernetes Benchmark.
- Kubernetes project. *Pod Security Standards* and *Pod Security Admission*. Current versions.
- Rice, L. *Container Security: Fundamental Technology Concepts That Protect Cloud Native Applications*. 2nd edition, O’Reilly, 2025.
- National Security Agency and Cybersecurity and Infrastructure Security Agency. *Kubernetes Hardening Guide*, version 1.2. 2022.

<!-- /library -->

---

← [17. Policy as Code and Guardrails](ch17-policy-as-code-and-guardrails.md) · [Contents](../../README.md) · [19. Secure Release, Deployment and Runtime Feedback](ch19-secure-release-deployment-and-runtime-feedback.md) →
