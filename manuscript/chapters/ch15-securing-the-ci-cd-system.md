← [14. SBOM, VEX and Transparency](ch14-sbom-vex-and-transparency.md) · [Contents](../../README.md) · [16. Infrastructure as Code Security](ch16-infrastructure-as-code-security.md) →

<a id="sec-securing-cicd"></a>

# 15. Securing the CI/CD System

The CI/CD system is the most privileged software most organizations run. It reads every repository, holds credentials for registries, cloud accounts and production clusters, signs artefacts and deploys them. It executes code from thousands of contributors and dependencies, often automatically, on every change. An attacker who controls it can change any artefact, steal any secret and reach any environment, which is why the incidents described in [Chapter 11](ch11-software-supply-chain-threats.qmd) increasingly target pipelines rather than applications. Yet in many organizations the delivery platform grew organically: runners set up by one team, secrets added by another, workflows editable by anyone with write access. This chapter treats the CI/CD system as production infrastructure of the highest sensitivity. It covers the threat model of a pipeline, runner isolation, pipeline identity and federation, source control protection and secrets in pipelines. It builds on the delivery pipeline and release governance view of [Section 15.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_1) and the continuous delivery practices of [Section 21.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-trunk-based-cd), and its identity design follows the workload identity architecture of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-workload-identity-federation).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Pipelines hold long-lived cloud or registry credentials as secrets.
> - Runners are shared, long-lived and reachable from other networks.
> - Anyone with write access can change workflow files, including those that deploy to production.
> - Pull requests from forks or agents run workflows with access to secrets.
> - Nobody reviews CI/CD audit logs or knows who can change platform settings.

> [!TIP]
>
> ### Key Takeaway
>
> Treat the delivery platform as tier 0 infrastructure: model its threats, run untrusted code only in isolated, ephemeral runners without secrets, replace stored credentials with federated, short-lived identities scoped per job and environment, protect source control settings and workflow files as tightly as production, and log and review everything the platform does.

<a id="sec-pipeline-threat-model"></a>

## 15.1 Threat Model of a Pipeline

Before hardening a pipeline, it helps to know how it can be attacked. A pipeline has entry points, privileges and assets like any system, and a threat model of it reveals risks that are invisible when the pipeline is seen only as plumbing. This section applies the threat modelling of [Chapter 4](ch04-threat-modelling-in-delivery-teams.qmd) to the delivery system. <a href="#fig-15-1">Figure 15.1</a> shows entry points into a pipeline job and what it can reach.



<a id="fig-15-1"></a>

![Entry points into a pipeline job and what it can reach](../../assets/diagrams/rendered/ch15-pipeline-attack-surface.png)

*Figure 15.1: Entry points into a pipeline job and what it can reach*



<a id="sec_15_1_1"></a>

### 15.1.1 Assets and Privileges

**Definition.** The assets of a CI/CD system are the things an attacker would want from it: source code, secrets and credentials, signing identities, artefacts and the ability to deploy; its privileges are the permissions it holds to act on other systems.

**Purpose.** Listing assets and privileges shows what is at stake and where the strongest controls are needed.

**What it includes.** Read and write access to repositories; cloud credentials for build and deployment accounts; registry push rights; signing keys or identities; Kubernetes cluster credentials; access to secrets managers; tokens for package publishing; and network access to internal systems from runners.

**Why it is needed.** Most organizations underestimate the privileges their pipelines hold, because they were added one at a time for convenience.

A useful exercise is to ask, for each pipeline, “what could someone who controls this job do?” The answer often includes deploying to production, reading every secret in the organization, and pushing images that every cluster trusts. The baseline in [Chapter 1](ch01-secure-software-delivery-foundations.qmd) found 14 long-lived cloud credentials in the reference retailer’s checkout pipelines, any of which would have given an attacker direct access to cloud accounts.

<a id="sec_15_1_2"></a>

### 15.1.2 Entry Points

**Definition.** Entry points are the ways in which code or configuration that the organization does not fully trust can influence what a pipeline does.

**Purpose.** Identifying entry points shows where an attacker would start.

**What it includes.** Pull requests, including from forks, external contributors and agents; workflow and build files in repositories; third-party actions, plug-ins and scripts; dependencies executed during builds, including install scripts; triggers from issues, comments and external events; and the platform’s administrative interfaces and integrations.

**Why it is needed.** Pipelines are designed to execute code from changes; each entry point is a way to make them execute an attacker’s code.

The <span data-source="owasp-top-10-ci-cd-2022">OWASP Top 10 CI/CD Security Risks</span> names poisoned pipeline execution as one of the main risks: an attacker who can change a workflow file, a build script or a file the build reads can make the pipeline run their code with its privileges. This can happen directly, by editing a workflow in a branch that triggers it, or indirectly, by modifying a script, a test or a configuration file that the pipeline executes. Every file the pipeline reads is part of the attack surface.

<a id="sec_15_1_3"></a>

### 15.1.3 The OWASP CI/CD Risk List

**Definition.** The <span data-source="owasp-top-10-ci-cd-2022">OWASP Top 10 CI/CD Security Risks</span> is a list of the most significant risks in CI/CD environments, developed from analysis of real attacks.

**Purpose.** The list gives a structured checklist for assessing a delivery platform.

**What it includes.** Insufficient flow control mechanisms, allowing code to reach production without required review; inadequate identity and access management; dependency chain abuse; poisoned pipeline execution; insufficient pipeline-based access controls; insufficient credential hygiene; insecure system configuration; ungoverned use of third-party services; improper artefact integrity validation; and insufficient logging and visibility.

**Why it is needed.** Each risk corresponds to attacks that have happened; a platform assessed against all ten is less likely to have a blind spot.

The list maps closely to the structure of this book. Flow control and source control protection are covered in <a href="#sec-protecting-source-control">Section 15.4</a> and in [Chapter 6](ch06-secure-code-review.qmd); dependency chain abuse in [Chapter 12](ch12-dependency-management.qmd); artefact integrity in [Chapter 13](ch13-build-integrity-and-provenance.qmd); and identity, pipeline-based access, credentials, configuration and logging in this chapter. Government guidance from CISA and the NSA on defending CI/CD environments covers similar ground and is useful for organizations that need to cite public guidance.

<a id="sec_15_1_4"></a>

### 15.1.4 Trust Zones in the Delivery System

**Definition.** Trust zones divide the delivery system into areas with different levels of trust, such as untrusted pull request builds, trusted main branch builds, release and signing, and production deployment.

**Purpose.** Zones let the organization apply the strongest controls where the highest privileges are, and keep untrusted code away from them.

**What it includes.** An untrusted zone for builds of unreviewed changes, with no secrets and no write access; a trusted build zone for reviewed changes on protected branches; a release zone where signing and provenance happen; a deployment zone with credentials for environments; and boundaries enforced by runner groups, identities and network rules.

Each trust zone runs different work with different privileges, as the table summarizes.

<a id="tbl-15-1"></a>



Table 15.1: Trust zones of the delivery system

| Zone | Runs | Privileges |
|:---|:---|:---|
| Untrusted | Builds of unreviewed changes, including from forks and agents | No secrets, no write access |
| Trusted build | Builds of reviewed changes on protected branches | Read access to internal registries, push to build registry |
| Release | Signing and provenance generation | Signing identity |
| Deployment | Rollout to environments | Environment-scoped credentials |



**Why it is needed.** If all jobs run in one zone with the same privileges, the least trusted code has the most access.

Zones make the design visible. A pull request from a fork should never run in the same zone as a production deployment; a test job should not be able to reach signing material. Drawing the zones, with the identities and networks each can reach, is the pipeline equivalent of a data flow diagram with trust boundaries, and it quickly reveals where a job crosses a boundary it should not.

<a id="sec_15_1_5"></a>

### 15.1.5 Delivery Platform as Tier 0

**Definition.** Tier 0 classification places the delivery platform in the highest criticality tier, alongside identity providers and other systems whose compromise would give control of the estate.

**Purpose.** Tier 0 classification ensures the platform receives the strongest controls, monitoring and change management.

**What it includes.** Restricted administrative access with phishing-resistant authentication and privileged access management; change control for platform settings; monitoring by the security operations team; inclusion in incident response planning; and regular review of permissions and integrations.

**Why it is needed.** A platform classified as a developer tool receives developer-tool controls, which do not match its privileges.

The tiering model of the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch06-identity-architecture.md#sec-identity-attack-surface) places identity providers, PKI and secrets management in the most protected tier, because every other service depends on them. The CI/CD platform belongs with them: it holds the keys to deployment and signing for every service. In practice, this means administrators of the source control and CI/CD platform use separate privileged accounts, platform configuration changes are reviewed, and the platform’s audit logs are monitored like those of the identity provider.

**Example.** The reference retailer’s platform team ran a threat modelling session on the checkout delivery system using the OWASP CI/CD risks. It found that pull requests from branches in the same repository ran with access to deployment secrets, that 13 of the 40 repositories had no branch protection on the default branch, that workflow files could be changed by any developer with write access, and that platform administrators used their everyday accounts. The delivery platform was reclassified as tier 0, with the hardening described in the rest of this chapter.

> [!WARNING]
>
> ### Common Pitfall
>
> The pipeline as plumbing. The CI/CD system is treated as a developer convenience, administered by whoever set it up, with secrets added as needed and no monitoring. It quietly accumulates the privileges to change and deploy everything. Threat model the delivery system, classify it as tier 0, and apply controls that match its privileges.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who owns the delivery platform’s security.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each team for its own pipelines | Few teams; little shared infrastructure | Autonomy; inconsistent controls |
> | Platform team with security standards | Shared templates and runners | Consistent; platform team must be staffed |
> | Platform team as tier 0 operator with security monitoring | Large estate; regulated | Strongest; privileged access and change control overhead |

<a id="sec-runner-isolation"></a>

## 15.2 Runner Isolation and Ephemeral Builders

Runners are the machines that execute pipeline jobs. Every job runs code: the organization’s, its dependencies’ and, for pull requests, possibly an attacker’s. How runners are isolated determines whether one job can affect another, steal its secrets or reach systems it should not. This section covers runner design. <a href="#fig-15-2">Figure 15.2</a> shows runner groups as trust zones.



<a id="fig-15-2"></a>

![Runner groups as trust zones](../../assets/diagrams/rendered/ch15-runner-groups.png)

*Figure 15.2: Runner groups as trust zones*



<a id="sec_15_2_1"></a>

### 15.2.1 Hosted and Self-Hosted Runners

**Definition.** Hosted runners are provided and operated by the CI/CD service; self-hosted runners are machines the organization operates and registers with the service.

**Purpose.** The choice determines who is responsible for isolation, patching and network exposure.

**What it includes.** Hosted runners with a fresh virtual machine per job, managed by the provider; self-hosted runners for jobs that need special hardware, network access to internal systems, larger resources or specific compliance; and hybrid models with hosted runners for most jobs and self-hosted for exceptions.

<a id="tbl-15-2"></a>



Table 15.2: Market examples of delivery platforms and their security features (December 2026)

| Platform | Hosted and self-hosted runners | Workload identity federation | Notes |
|:---|:---|:---|:---|
| <span data-product="azure-pipelines">Azure DevOps (Azure Pipelines)</span> | Both | Yes, to Azure and other clouds | Integrated with Azure Boards and Repos |
| <span data-product="github-actions">GitHub Actions</span> | Both | Yes (OIDC) | Marketplace of third-party actions to pin and review |
| <span data-product="gitlab-ci-cd">GitLab CI/CD</span> | Both | Yes (OIDC) | Self-managed edition for full control |
| <span data-product="jenkins">Jenkins</span> | Self-hosted only | Through plug-ins | Largest plug-in ecosystem; plug-ins are a supply chain |
| <span data-product="buildkite">Buildkite</span>, <span data-product="circleci">CircleCI</span> | Both or hosted | Yes (OIDC) | Hosted control plane with own agents |
| <span data-product="argo-cd">Argo CD</span>, <span data-product="flux">Flux</span>, <span data-product="tekton">Tekton</span> | Self-hosted, on Kubernetes | Through Kubernetes identities | Pull-based deployment (GitOps) and pipelines as Kubernetes resources |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Platforms bundled with source hosting, such as GitHub Actions, GitLab CI/CD and Azure DevOps, share identity and permissions with the repositories, which simplifies access control and concentrates risk in one tier 0 system (<a href="#sec_15_1_5">Section 15.1.5</a>). Jenkins gives full control and a large plug-in ecosystem, and each plug-in is code with the platform’s privileges. Hosted services with own agents, such as Buildkite and CircleCI, separate the control plane from the machines that hold secrets. Pull-based deployment tools let the cluster fetch its desired state, so that the pipeline needs no credentials for production. Whatever the platform, the controls of this chapter apply: ephemeral runners, federation instead of stored keys, protected workflow files and least privilege per job.

**Why it is needed.** Self-hosted runners are often set up for convenience and then run untrusted code with access to internal networks, a combination attackers have exploited in public projects.

Hosted runners solve many isolation problems by design, at the cost of less control over the environment and network position. Self-hosted runners are necessary for some jobs, such as building firmware with special toolchains or deploying into private networks, but they bring the organization’s own responsibility for isolation. A good default is hosted runners for builds and tests, with self-hosted runners limited to specific, trusted jobs.

<a id="sec_15_2_2"></a>

### 15.2.2 Ephemeral Runners

**Definition.** An ephemeral runner is created for a single job from a clean image and destroyed when the job finishes.

**Purpose.** Ephemeral runners prevent persistence between jobs, so that a compromised job cannot affect later ones.

**What it includes.** Runner images built and versioned like any artefact; automatic creation per job, for example through autoscaling on a container platform or virtual machine pool; destruction after the job; no reuse of workspaces; and monitoring of runner creation and lifetimes.

**Why it is needed.** On persistent runners, a malicious job can install backdoors, modify tools or read files left by earlier jobs, including credentials.

The three shared, stateful runners found in the reference retailer’s baseline were a classic case: a job from any repository could leave files that the next job, perhaps a production deployment, would use. Moving to ephemeral runners, as described in [Chapter 13](ch13-build-integrity-and-provenance.qmd), removes this class of attack. The cost is longer start times and lost caches, which can be mitigated by pre-built images and integrity-checked caches.

<a id="sec_15_2_3"></a>

### 15.2.3 Runner Groups and Trust Zones

**Definition.** Runner groups assign runners to repositories, workflows or environments, so that jobs of different trust levels run on different machines.

**Purpose.** Runner groups enforce trust zones at the infrastructure level.

**What it includes.** Separate runner groups for untrusted pull request builds, trusted builds, release and deployment; restrictions on which repositories and workflows can use each group; different network access and identities per group; and no self-hosted runners for public repositories or forks.

**Why it is needed.** Without separation, a pull request build can be scheduled on the same runner that deploys to production.

Deployment runners deserve the strictest controls. They hold or can obtain production credentials, so only workflows from protected branches, triggered by approved processes, should run on them. Many CI/CD platforms let administrators restrict runner groups to specific workflows by reference, which allows a rule such as “only the deployment template at this commit may use the production deployment runners”.

<a id="sec_15_2_4"></a>

### 15.2.4 Network Controls for Runners

**Definition.** Runner network controls limit which networks and hosts runners can reach, inbound and outbound.

**Purpose.** Network controls limit what a compromised job can reach and what it can exfiltrate to.

**What it includes.** No inbound access to runners; outbound access limited to source control, internal registries, approved services and, for deployment runners, the target environment; separation from corporate networks and from other runners; and logging of outbound connections.

**Why it is needed.** A runner with unrestricted network access can be used to attack internal systems or to send secrets to an attacker’s server.

Egress restrictions also support the hermetic builds of [Chapter 13](ch13-build-integrity-and-provenance.qmd) and the agent sandboxes of [Chapter 10](ch10-securing-ai-assisted-development.qmd). They catch unexpected behaviour: a build that suddenly tries to reach an unknown host is a strong signal of compromise, as the agent failure scenario in <a href="ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">Chapter 10</a> showed. Logs of blocked connections should reach the security operations team.

<a id="sec_15_2_5"></a>

### 15.2.5 Hardening Runner Images

**Definition.** Runner image hardening reduces the attack surface and increases the trustworthiness of the images from which runners are created.

**Purpose.** Hardened images make runners harder to compromise and their contents known.

**What it includes.** Minimal images with only the tools jobs need; pinned tool versions; regular rebuilds with security updates; SBOMs and provenance for runner images; no credentials baked into images; non-privileged execution where possible; and restrictions on container privileges for container-based runners.

**Why it is needed.** Runner images are a high-reach dependency: every job runs on them, so a vulnerable or tampered image affects every build.

Privileged containers are a particular risk on container-based runners. Builds that need to create container images sometimes run with elevated privileges, which can allow escape to the host and access to other jobs. Rootless image builders and dedicated build services avoid this. Runner images should be built by the trusted template and verified like any other artefact, closing the loop between build integrity and the build platform itself.

**Example.** The reference retailer moved checkout builds and tests to hosted runners and replaced its three shared self-hosted runners with ephemeral runners on a dedicated Kubernetes cluster, created per job from hardened images built by the trusted template. Separate runner groups served pull request builds, trusted builds and deployment, and the deployment group accepted only the deployment template from protected branches. Egress from self-hosted runners was limited to source control, the internal registry and the target environments.

> [!WARNING]
>
> ### Common Pitfall
>
> The self-hosted runner on the corporate network. A self-hosted runner is installed on a spare server inside the corporate network to reach internal systems, and accepts jobs from any repository, including pull requests. A single malicious pull request gains a foothold inside the network. Keep untrusted jobs on isolated, ephemeral runners, and restrict self-hosted runner groups to trusted workflows.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the runner model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hosted runners only | Standard builds; no private network needs | Isolation by provider; less control |
> | Ephemeral self-hosted runners | Special hardware or private network access | Control and isolation; operations effort |
> | Hosted for builds, self-hosted for deployment | Mixed needs; production in private networks | Balanced; two runner estates to manage |

<a id="sec-pipeline-identity"></a>

## 15.3 Pipeline Identity and Federation

Pipelines need to authenticate to cloud providers, registries, clusters and other services. Traditionally they did so with stored secrets: access keys, tokens, passwords. Workload identity federation replaces these with short-lived tokens issued on demand, tied to the specific repository, workflow and environment. This section covers how to design pipeline identity. <a href="#fig-15-3">Figure 15.3</a> shows workload identity federation for a pipeline job.



<a id="fig-15-3"></a>

![Workload identity federation for a pipeline job](../../assets/diagrams/rendered/ch15-federation.png)

*Figure 15.3: Workload identity federation for a pipeline job*



<a id="sec_15_3_1"></a>

### 15.3.1 Workload Identity Federation

**Definition.** Workload identity federation lets a pipeline job obtain short-lived credentials from a cloud provider or service by presenting an identity token issued by the CI/CD platform, without any stored secret.

**Purpose.** Federation removes long-lived credentials from pipelines and ties access to verifiable attributes of the job.

**What it includes.** An identity token issued by the CI/CD platform for each job, typically using OpenID Connect, with claims such as repository, workflow, branch, environment and run identifier; trust policies at the cloud provider or service that accept tokens with specific claims; short-lived credentials returned in exchange; and audit logs on both sides.

**Why it is needed.** Long-lived credentials stored in pipelines can be stolen and used from anywhere for as long as they remain valid; federated credentials expire in minutes and can only be obtained by the expected job.

Federation is now supported by the major cloud providers and CI/CD platforms and by many registries and services. Moving to it is usually the single largest risk reduction available for a delivery platform. The baseline in [Chapter 1](ch01-secure-software-delivery-foundations.qmd) and the plan in [Chapter 11](ch11-software-supply-chain-threats.qmd) made it a priority for the reference retailer, and the failure scenario of <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a> showed why the goal is removing long-lived credentials, not merely relocating them.

<a id="sec_15_3_2"></a>

### 15.3.2 Writing Trust Policies

**Definition.** A trust policy defines which identity tokens a cloud provider or service accepts and which permissions it grants in exchange.

**Purpose.** Precise trust policies ensure that only the intended jobs can obtain each set of permissions.

**What it includes.** Conditions on the issuer, audience, repository, branch or tag, workflow and environment; separate roles for build, publish and deploy; deployment roles restricted to protected branches and approved environments; and tests that attempt to assume roles from unintended contexts.

**Why it is needed.** A trust policy that matches only the organization, or uses broad wildcards, may let any repository, branch or fork obtain production credentials.

Trust policy mistakes are the federation equivalent of the admission policy failure in [Chapter 13](ch13-build-integrity-and-provenance.qmd): a policy that checks too few claims accepts too many jobs. A deployment role should require the specific repository, the protected branch or release tag, the deployment workflow and the environment. Policies should be generated from templates and tested, as for admission policies, because hand-written conditions drift.

<a id="sec_15_3_3"></a>

### 15.3.3 Least Privilege per Job

**Definition.** Pipeline-based access control grants each job only the permissions it needs, rather than giving all jobs in a pipeline the same credentials.

**Purpose.** Per-job privileges limit what a compromised step can do.

**What it includes.** Separate identities or roles for test, build, publish, sign and deploy jobs; minimal default permissions for the CI/CD platform’s own token, with elevation only where needed; environment-scoped credentials; and review of permissions when pipelines change.

Each job gets only the permissions its step needs, as the table illustrates.

<a id="tbl-15-3"></a>



Table 15.3: Permissions each pipeline job needs and must not have

| Job | Needs | Must not have |
|:---|:---|:---|
| Test | Read access to source and internal registries | Any write access or production credentials |
| Build | Read access to inputs, push to the build registry | Signing or deployment rights |
| Publish | Push to the release registry | Deployment credentials |
| Sign | The signing identity | Source write access |
| Deploy | Credentials for one environment | Rights in other environments |



**Why it is needed.** If every job can deploy, a compromised test dependency can deploy; if every job can push to the registry, a compromised linter can replace images.

Most CI/CD platforms issue a token to each job for interacting with the platform itself, such as reading the repository or writing statuses. Its default permissions are often broader than needed. Setting the default to read-only and granting write permissions explicitly per job is a simple, high-value change. Combined with federated roles per job type, it implements the “insufficient pipeline-based access controls” item of the OWASP list.

<a id="sec_15_3_4"></a>

### 15.3.4 Environments and Approvals

**Definition.** Deployment environments are named targets, such as staging and production, with protection rules that control which jobs may deploy to them and under what conditions.

**Purpose.** Environment protections enforce flow control: who and what may deploy, and when.

**What it includes.** Environments with required reviewers or automated checks before deployment; restriction to specific branches or tags; wait timers; environment-scoped secrets and identities; and audit of every deployment.

**Why it is needed.** Without environment protections, any workflow that can run can deploy to production.

Environment protections complement federation. A trust policy that requires the production environment claim means that only jobs that passed the environment’s protection rules can obtain production credentials. Manual approvals are valuable for some changes but should not become a ritual for every deployment; automated checks, such as verified provenance and passing tests, can replace human approval for routine changes, with humans reserved for exceptions, as discussed in <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a>.

<a id="sec_15_3_5"></a>

### 15.3.5 Non-Human Identity Governance

**Definition.** Non-human identity governance manages the lifecycle of identities used by pipelines, bots, agents and integrations.

**Purpose.** Governance keeps non-human identities known, owned, minimal and reviewed.

**What it includes.** An inventory of pipeline roles, bot accounts, agent identities, deploy keys and integration tokens; owners for each; periodic access reviews; removal of unused identities; monitoring of their use; and standards for new identities.

**Why it is needed.** Non-human identities outnumber human ones in most delivery systems and are rarely reviewed; stale tokens and over-privileged bots are common findings in breaches.

Integrations deserve attention: applications installed in the source control platform, such as code quality tools, chat integrations and project management connectors, often hold broad permissions across all repositories. Each is effectively a third-party supplier with access to source code. The supplier classification of [Chapter 11](ch11-software-supply-chain-threats.qmd) and the identity governance of the *Security Architecture Handbook* apply to them.

**Example.** The reference retailer replaced the 14 long-lived cloud credentials in checkout pipelines with federated roles over two quarters, ending with three that remained for a legacy registry, which was retired the following quarter. Trust policies were generated from a template with separate roles for build, publish and deploy; deploy roles required the protected main branch, the deployment template and the production environment. The default job token was set to read-only across all repositories. An inventory found 61 non-human identities in the source control platform, of which 19 were unused and removed.

> [!WARNING]
>
> ### Common Pitfall
>
> The wildcard trust policy. A team enables federation with a trust policy that accepts any token from the organization’s CI/CD tenant. Any repository, branch or fork in the organization can now obtain production credentials. Generate trust policies from templates that require repository, branch, workflow and environment, and test them from unintended contexts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how deployment to production is authorized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual approval for every deployment | Low deployment frequency; regulated changes | Human control; slows delivery |
> | Automated checks with federated deploy role | High frequency; strong tests and provenance | Fast and consistent; relies on checks |
> | Automated for routine, manual for high-risk | Mixed change types | Balanced; needs change classification |

<a id="sec-protecting-source-control"></a>

## 15.4 Protecting Source Control

Source control is where the delivery system begins. Its settings decide who can change code, which changes need review and whether history can be rewritten. An attacker who can change those settings can remove every control downstream. This section covers protecting the source control platform and its repositories. <a href="#fig-15-4">Figure 15.4</a> shows source control protections around the default branch.



<a id="fig-15-4"></a>

![Source control protections around the default branch](../../assets/diagrams/rendered/ch15-source-control.png)

*Figure 15.4: Source control protections around the default branch*



<a id="sec_15_4_1"></a>

### 15.4.1 Branch Protection and Rulesets

**Definition.** Branch protection rules, or rulesets, enforce conditions on changes to important branches and tags, such as required reviews, required status checks and restrictions on force pushes and deletion.

**Purpose.** Protection rules ensure that changes reach important branches only through the defined process.

**What it includes.** Required pull requests for default and release branches; required independent approvals; required status checks; dismissal of approvals on new commits; restrictions on force pushes, deletion and history rewriting; protection of release tags; and rules applied at organization level so that new repositories inherit them.

The same controls carry different names on each hosting platform:

<a id="tbl-15-4"></a>



Table 15.4: Market examples of branch protection by platform (December 2026)

| Platform | Branch protection | Required reviewers | Required checks |
|:---|:---|:---|:---|
| <span data-product="azure-repos">Azure Repos</span> | Branch policies | Required reviewers, automatically included reviewers | Build validation |
| <span data-product="bitbucket">Bitbucket</span> | Branch restrictions | Default reviewers, merge checks | Required builds |
| <span data-product="github">GitHub</span> | Rulesets and branch protection | CODEOWNERS with required review | Required status checks |
| <span data-product="gitlab">GitLab</span> | Protected branches, push rules | CODEOWNERS, approval rules | Pipelines must succeed |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The concepts are the same everywhere: nobody pushes directly to the main branch, owners review changes to their code, and checks must pass before a merge. Differences lie in scope (repository, project or organization), in whether administrators can bypass the rules, and in audit logging. Organization-wide rules, where the platform offers them, prevent each repository from drifting.

**Why it is needed.** Without protection, a developer or a stolen token can push directly to the default branch, bypassing review and checks.

Organization-level rulesets are more reliable than per-repository settings, because they apply to new repositories automatically and cannot be weakened by repository administrators. The baseline in [Chapter 1](ch01-secure-software-delivery-foundations.qmd) found branch protection on only 27 of 40 checkout repositories; organization rulesets close such gaps permanently. The <span data-source="slsa-spec">SLSA</span> source track describes levels of source protection that these rules help meet.

<a id="sec_15_4_2"></a>

### 15.4.2 Protecting Workflow and Ownership Files

**Definition.** Sensitive configuration files in repositories, such as workflow definitions, code ownership files, build scripts and instructions for agents, need stronger protection than ordinary code.

**Purpose.** Protecting these files prevents attackers from changing the controls that check their changes.

**What it includes.** Code ownership rules that require platform or security approval for workflow and ownership files; rulesets that restrict who can modify them; detection of changes in pull requests; and preference for shared, centrally owned workflow templates referenced by commit.

**Why it is needed.** An attacker who can change a workflow can run arbitrary code with the pipeline’s privileges; one who can change ownership rules can remove required reviewers.

The baseline finding that workflow files were editable by all developers is common, because workflows live in the same repository as code. Moving the logic into shared templates, owned by the platform team and referenced by commit, reduces what repository-level workflow files contain to a few parameters. Changes to those files still need owner review, but the impact of a malicious change is much smaller.

<a id="sec_15_4_3"></a>

### 15.4.3 Handling Pull Requests From Untrusted Sources

**Definition.** Untrusted pull requests are changes from forks, external contributors, new members or agents, whose workflows must not run with access to secrets or write permissions.

**Purpose.** Safe handling lets the organization accept contributions without exposing its pipeline privileges.

**What it includes.** Workflows for untrusted pull requests that run without secrets and with read-only tokens; approval by a maintainer before workflows run for first-time contributors; avoidance of triggers that run with the base repository’s privileges on untrusted code; and separate workflows for steps that need privileges after review.

**Why it is needed.** Several high-profile compromises of open source projects used workflows triggered by pull requests that ran untrusted code with access to secrets.

Some CI/CD platforms offer triggers designed to let workflows comment on or label pull requests from forks, which run with the base repository’s privileges. If such a workflow checks out and runs the pull request’s code, it gives that code the privileges. This pattern has caused real compromises and should be banned by policy, with static analysis of workflow files, such as tools that audit workflows for dangerous triggers and injection, enforcing the ban.

<a id="sec_15_4_4"></a>

### 15.4.4 Workflow Injection

**Definition.** Workflow injection occurs when untrusted data, such as a pull request title, branch name or issue body, is inserted into a script that a workflow executes, allowing an attacker to run commands.

**Purpose.** Recognizing injection in workflows applies a familiar vulnerability class to pipeline code.

**What it includes.** Expressions that interpolate event data directly into shell commands; scripts that use untrusted input without quoting; mitigations such as passing data through environment variables and quoting; and static analysis rules for workflow files.

**Why it is needed.** Workflow files are code, and they have the same injection weaknesses as application code, but are rarely reviewed or scanned with that in mind.

This is the injection class of [Chapter 5](ch05-secure-coding-practices.qmd) appearing in a new place: data controlled by an attacker, such as a branch name containing shell commands, is joined into a command string. The remedy is the same: never build commands from untrusted strings, and use the platform’s mechanisms to pass data as variables. Linters for workflow files catch most cases and should run as a blocking check, as part of the baseline workflow of [Chapter 7](ch07-static-and-composition-analysis.qmd).

<a id="sec_15_4_5"></a>

### 15.4.5 Platform Administration and Audit

**Definition.** Platform administration covers the accounts, settings and integrations of the source control and CI/CD platform itself.

**Purpose.** Protecting administration prevents attackers from changing organization-wide settings that disable controls.

**What it includes.** A small number of administrators with separate privileged accounts and phishing-resistant authentication; single sign-on with enforced multi-factor authentication for all members; review of installed integrations and their permissions; organization-level policies for repository creation, visibility and forking; audit log streaming to the security operations team; and alerts on changes to rulesets, administrators and integrations.

**Why it is needed.** An attacker with administrator access can disable branch protection, add integrations or expose private repositories in minutes.

Audit logs from the source control and CI/CD platform are among the most valuable and least used security logs in many organizations. Changes to rulesets, new administrators, new integrations with broad permissions, repository visibility changes and mass cloning are all signals that the detection team should see. <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> and the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch09-cloud-saas-detection.md#sec-saas-detection) cover how these signals feed detection.

**Example.** The reference retailer applied organization-level rulesets to all checkout repositories, requiring pull requests, one independent approval, the baseline workflow checks and no force pushes on default and release branches. Workflow, ownership and agent instruction files required platform team approval. A workflow linter ran as a blocking check and found 17 instances of untrusted data interpolated into shell commands, all fixed. Administrators moved to separate privileged accounts with hardware keys, and audit logs streamed to the security operations platform with alerts on ruleset and administrator changes.

> [!WARNING]
>
> ### Common Pitfall
>
> The privileged pull request trigger. A workflow designed to label pull requests runs with the base repository’s secrets and checks out the pull request’s code to read a file. An attacker opens a pull request that changes that file into a script. Never run untrusted code in privileged workflows; lint workflow files for dangerous triggers and injection.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where branch protection is configured.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Per repository by its administrators | Few repositories; trusted teams | Flexible; gaps and drift |
> | Organization rulesets with exceptions | Many repositories | Consistent and inherited; exceptions to manage |
> | Organization rulesets plus policy checks | Regulated; tier 0 platform | Enforced and verified; platform effort |

<a id="sec-secrets-in-pipelines"></a>

## 15.5 Secrets in Pipelines

Even with federation, pipelines still need some secrets: tokens for services that do not support federation, credentials for test environments, API keys for third parties. How these are stored, scoped, exposed and rotated determines how much damage a compromised job can do. This section covers secrets management in pipelines. <a href="#fig-15-5">Figure 15.5</a> illustrates remaining pipeline secrets, retrieved at run time and rotated.



<a id="fig-15-5"></a>

![Remaining pipeline secrets, retrieved at run time and rotated](../../assets/diagrams/rendered/ch15-pipeline-secrets.png)

*Figure 15.5: Remaining pipeline secrets, retrieved at run time and rotated*



<a id="sec_15_5_1"></a>

### 15.5.1 Reducing Secrets First

**Definition.** Secret reduction replaces stored pipeline secrets with federated identities, short-lived tokens or removal of the need altogether.

**Purpose.** Each secret removed is one less to protect, rotate and potentially leak.

**What it includes.** Federation for cloud providers, registries and services that support it; short-lived tokens issued by a secrets manager on demand; elimination of secrets used only for convenience; and an inventory of remaining secrets with a plan for each.

**Why it is needed.** The safest secret is one that does not exist; the OWASP list’s “insufficient credential hygiene” is mostly about secrets that should not have been stored.

The inventory of remaining secrets is a key measure, as noted in [Chapter 7](ch07-static-and-composition-analysis.qmd). For each remaining secret, the record should say why federation is not possible, who owns it, what it can access and when it is rotated. Many secrets turn out to be unnecessary once examined: tokens for services no longer used, duplicate credentials, test keys with production rights.

<a id="sec_15_5_2"></a>

### 15.5.2 Storing and Scoping Secrets

**Definition.** Secret storage and scoping determine where pipeline secrets are kept and which jobs can access them.

**Purpose.** Narrow scoping limits which jobs, and therefore which code, can read each secret.

**What it includes.** Secrets in the CI/CD platform’s encrypted store or retrieved from an external secrets manager at run time; scoping by environment, so that production secrets are available only to jobs in the protected production environment; scoping by repository rather than organization; and no secrets for workflows triggered by untrusted pull requests.

**Why it is needed.** An organization-wide secret available to every workflow can be read by any compromised job in any repository.

Retrieving secrets from an external secrets manager using the job’s federated identity combines the two approaches: the pipeline stores no secret, but obtains one at run time based on its verified identity, and the secrets manager logs every access. This is the pattern the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-eliminating-secrets) recommends for workloads in general, and it applies to pipelines as workloads.

<a id="sec_15_5_3"></a>

### 15.5.3 Preventing Exposure in Logs and Artefacts

**Definition.** Exposure prevention keeps secrets out of build logs, caches, artefacts and error messages.

**Purpose.** Secrets that appear in logs or artefacts can be read by anyone with access to those, often a much wider group than those with access to the secret store.

**What it includes.** Masking of known secrets in logs by the platform; avoidance of commands that print environment variables or debug output with secrets; scanning of logs and artefacts for secrets, as described in [Chapter 7](ch07-static-and-composition-analysis.qmd); short log retention for sensitive pipelines; and restricted access to logs of deployment jobs.

**Why it is needed.** The tj-actions incident described in [Chapter 11](ch11-software-supply-chain-threats.qmd) exposed secrets by printing them into build logs, which were public for open source projects.

Masking helps but is not complete: transformed secrets, such as base64-encoded values or parts of a secret, may not be recognized. Scanning logs and artefacts as a second line catches some of these. The strongest defence remains short-lived credentials: a federated token exposed in a log is useless minutes later, while a long-lived key exposed in a log may be used for months.

<a id="sec_15_5_4"></a>

### 15.5.4 Rotation and Revocation

**Definition.** Rotation replaces secrets on a schedule; revocation invalidates them immediately when compromise is suspected.

**Purpose.** Rotation limits the value of a stolen secret; revocation stops its use.

**What it includes.** Automated rotation for secrets that support it; rotation schedules by sensitivity; revocation procedures with known steps and owners; tests of revocation; and records of rotation and revocation in the secrets inventory.

**Why it is needed.** Secrets that are never rotated remain valid long after people who knew them have left, and revocation that has never been tested fails when it is needed.

Revocation should be practised. During an incident like the pipeline component compromises of [Chapter 11](ch11-software-supply-chain-threats.qmd), the organization may need to rotate every secret available to affected pipelines within hours. Knowing in advance which secrets each pipeline can access, who owns them and how to rotate them, ideally by automation, turns this from a crisis into a procedure.

<a id="sec_15_5_5"></a>

### 15.5.5 Secrets for Tests and Non-Production

**Definition.** Non-production secrets are credentials used by tests and non-production environments, such as test accounts for third-party services, sandbox API keys and test database passwords.

**Purpose.** Managing non-production secrets carefully prevents them from becoming a route to production or to sensitive data.

**What it includes.** Separate credentials for each environment; sandbox accounts with third parties that cannot affect production; no production data in test environments; scoping and rotation as for production secrets, with lighter schedules; and checks that test secrets do not have production rights.

**Why it is needed.** Test credentials are often treated casually, yet several real incidents involved test keys with production rights or test environments with copies of production data.

The reference retailer’s first secrets scan, in [Chapter 7](ch07-static-and-composition-analysis.qmd), found a payment provider test key with production rights. Such misconfigurations are found by checking what each credential can actually do, not what its name says. Synthetic test data, discussed in <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>, reduces the value of test environments to attackers.

**Example.** After federation, 22 secrets remained in checkout pipelines, mostly API tokens for third-party services without federation support. Each was moved to the external secrets manager, retrieved at run time through the job’s federated identity, scoped to the environment that needed it and given an owner and rotation schedule; 15 were rotated automatically. Workflows for untrusted pull requests received no secrets. A revocation drill rotated all secrets for the order service’s pipelines in 50 minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> The organization-wide secret. A token for the container registry is stored once at organization level and made available to all repositories for convenience. A compromised dependency in any repository’s test job can read it and push images. Scope secrets to the repository and environment that need them, deny secrets to untrusted builds, and prefer federated identities.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where pipeline secrets live.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | CI/CD platform secret store | Few secrets; simple setup | Easy; limited audit and rotation |
> | External secrets manager via federation | Many secrets; audit and rotation needed | Central control and logging; integration effort |
> | No stored secrets: federation only | All services support federation | Lowest risk; not yet possible everywhere |

<a id="sec-cicd-worked-example"></a>

## 15.6 Worked Example — Hardening the Shared Build Platform

**Context and constraints.** The reference retailer’s checkout delivery platform at the start of the programme had the weaknesses found in the baseline of [Chapter 1](ch01-secure-software-delivery-foundations.qmd) and the threat model of <a href="#sec-pipeline-threat-model">Section 15.1</a>: long-lived cloud credentials in pipelines, shared stateful runners, workflow files editable by all, branch protection on 27 of 40 repositories, pull request builds with access to deployment secrets and platform administrators on everyday accounts. Around 120 production deployments a week had to continue, including through the sale season, and the platform team of eight had other commitments.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-15-5"></a>



Table 15.5: Options considered for hardening the shared build platform

| Option | Approach | Main drawback |
|:---|:---|:---|
| Fix findings repository by repository | Each team hardens its own pipelines with guidance | Slow and inconsistent; shared runners and platform settings not addressed |
| Migrate to a new CI/CD platform | Start fresh with a hardened platform | Large migration; disrupts delivery for months |
| Harden the existing platform as tier 0 | Organization rulesets, ephemeral runners, federation, shared templates, secrets manager, audit | Coordination across teams; staged over two quarters |



**Outcome.** The platform team chose to harden the existing platform in stages, ordered by risk. First, administrators moved to privileged accounts with hardware keys, audit logs streamed to security operations, and the default job token became read-only. Second, organization rulesets protected default and release branches and workflow files in all 40 repositories. Third, pull request builds were moved to an untrusted runner group without secrets, and shared runners were replaced by ephemeral ones. Fourth, the 14 long-lived cloud credentials were replaced by federated roles generated from templates, except three for a legacy registry. Fifth, remaining secrets moved to the external secrets manager. Throughout, repositories adopted the shared build and deployment templates, which carried most of the new controls. <a href="#fig-15-6">Figure 15.6</a> shows trust zones of the hardened checkout delivery platform.



<a id="fig-15-6"></a>

![Trust zones of the hardened checkout delivery platform](../../assets/diagrams/rendered/ch15-hardened-platform.png)

*Figure 15.6: Trust zones of the hardened checkout delivery platform*



**Costs and measures.** The work took about 110 person-days of platform team time over two quarters and about two days per product team. Deployments continued at about 120 a week with no outage caused by the changes. At the end, all 40 repositories had organization rulesets, only the three credentials of the legacy registry remained until it was retired in the following quarter (<a href="#sec-pipeline-identity">Section 15.3</a>), pull request builds had no secrets, all runners were ephemeral, and the security operations team received platform audit logs. A purple team exercise that started from a compromised developer laptop, the year after, could not reach production through the pipeline; it was stopped at the deployment trust policy.

**Failure scenario.** Three months after completion, a team created a new repository for a gift card service by importing an older repository from an acquired company’s source control instance. The import created the repository outside the organization’s naming pattern that the ruleset targeted, so no branch protection applied, and its workflow used a long-lived token copied from the old platform. A weekly policy check that compared all repositories against the ruleset baseline found it four days later. The platform team changed the ruleset to target all repositories by default with explicit exclusions, revoked the token, and added repository imports to the platform change process.

> [!NOTE]
>
> ### Review Checklist — Securing the CI/CD System
>
> - □ The delivery platform is threat modelled against the OWASP CI/CD risks and classified as tier 0.
> - □ Trust zones separate untrusted builds, trusted builds, release and deployment.
> - □ Runners are ephemeral and isolated, with runner groups per zone and restricted egress.
> - □ Pipelines use federated, short-lived credentials with trust policies requiring repository, branch, workflow and environment.
> - □ Each job has least privilege, and the default job token is read-only.
> - □ Organization rulesets protect default and release branches and target all repositories by default.
> - □ Workflow, ownership and instruction files need platform owner approval and are linted for injection and dangerous triggers.
> - □ Untrusted pull requests run without secrets or write permissions.
> - □ Remaining secrets are inventoried, scoped, owned, rotated and revocable in a rehearsed procedure.
> - □ Platform administrators use separate privileged accounts, and audit logs reach security operations.

*Developed as a case:* [The delivery platform as tier 0](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/platform-tier-zero/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- A pipeline has entry points, privileges and assets like any system, and a threat model reveals risks invisible from inside one repository.
- Every pipeline job runs code, sometimes an attacker’s, so runner isolation and ephemeral builders limit what a job can reach.
- Pipelines should authenticate through federation rather than stored secrets.
- Source control settings decide who can change code, which changes need review and whether history can be rewritten.
- The secrets that remain in pipelines need a controlled store, scope and rotation.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  Who should own the delivery platform’s security, and why might it be treated as tier 0 (<a href="#sec-pipeline-threat-model">Section 15.1</a>)?
2.  What are the trade-offs of hosted runners, ephemeral self-hosted runners and a mix (<a href="#sec-runner-isolation">Section 15.2</a>)?
3.  How should deployment to production be authorized (<a href="#sec-pipeline-identity">Section 15.3</a>)?
4.  Where should branch protection be configured so that no repository escapes it (<a href="#sec-protecting-source-control">Section 15.4</a>)?
5.  In hardening the shared build platform, how did an imported repository escape branch protection, and how was it found (<a href="#sec-cicd-worked-example">Section 15.6</a>)?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- OWASP Foundation. *OWASP Top 10 CI/CD Security Risks*. OWASP, 2022.
- NSA and CISA. *Defending Continuous Integration/Continuous Delivery (CI/CD) Environments*. 2023.
- Chandramouli, R. and others. *Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*. NIST SP 800-204D, 2024.
- OpenSSF. *Supply-chain Levels for Software Artifacts (SLSA) Specification*, version 1.2. 2025. Source track.
- Open Source Security Foundation. *OpenSSF Scorecard*. OpenSSF, current version. Checks for dangerous workflows and token permissions.

<!-- /library -->

---

← [14. SBOM, VEX and Transparency](ch14-sbom-vex-and-transparency.md) · [Contents](../../README.md) · [16. Infrastructure as Code Security](ch16-infrastructure-as-code-security.md) →
