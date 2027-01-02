← [Appendix C — Control Crosswalk](appendix-c-control-crosswalk.md) · [Contents](../../README.md) · [Appendix E — Vulnerability and Test Catalog](appendix-e-vulnerability-and-test-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Secure Delivery Checklists

This appendix turns the review criteria of the book into checklists that a product security engineer, a security champion, a platform engineer or an assessor can apply. D.1 to <a href="#sec_d_5">D.5</a> are cross-cutting checklists for the five objects that recur throughout the book: a repository, a pipeline, an image, a release and a shipped product. D.6 collects the review checklists from the end of each chapter, which assess a practice rather than an object.

**How to use the checklists.** Apply the object checklists when a new repository, pipeline, image type, release path or product is created, and periodically to existing ones; most items can be turned into automated checks or policies, and the ones that can should be (<a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a>). Apply the practice checklists once a year, or when a practice changes, as part of the programme review (<a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-programme-roadmap">Section 2.4</a>). Record each item as met with evidence, not met with a remediation, accepted as an exception with its record (<a href="appendix-b-templates.md#sec_b_5">Appendix B.5</a>), or not applicable with the reason. An item answered “met” without evidence is not met, and evidence that covers only part of the scope is partial: several failure scenarios in this book were scope gaps that a “met” answer had hidden.

<a id="sec_d_1"></a>

## D.1 Repository Checklist

These items check that a repository’s code and history are protected and that changes to it are reviewed and scanned (Chapters <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">6</a>, <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a> and <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a>).

<a id="tbl-d-1"></a>



Table D.1: Repository checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The repository has an owner in the service catalogue and a service tier | Catalogue entry | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-intake">20.1</a> |
| The default and release branches are covered by the organization’s rulesets | Ruleset configuration and match list | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| Changes require review by someone other than the author, at the level set by change type | Ruleset; review records | <a href="../chapters/ch06-secure-code-review.md#sec-risk-based-review">6.2</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-auditing-cd">22.5</a> |
| Pipeline definition files are owned by the platform or a named owner and require their review | Code owners file | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| The shared scanning workflow runs on every pull request: static, composition and secrets | Required checks | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-worked-example">7.6</a> |
| Dependencies are declared with lock files and resolved through the internal registry | Lock files; registry configuration | <a href="../chapters/ch12-dependency-management.md#sec-pinning-registries">12.2</a> |
| Suppressions of findings carry a reason and an expiry | Suppression check results | <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-worked-example">5.6</a>, <a href="../chapters/ch07-static-and-composition-analysis.md#sec-triage-baselines">7.4</a> |
| Signed commits or verified pushes are required where the tier demands it | Ruleset | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| The repository was created from the current template, or brought up to it | Template version | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-worked-example">7.6</a>, <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-paved-roads">23.3</a> |
| Threat models and security requirements for the service live in the repository | Model files | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-as-code">4.3</a> |



<a id="sec_d_2"></a>

## D.2 Pipeline Checklist

These items check that a pipeline cannot be used to inject code, steal credentials or ship unverified artefacts (Chapters <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> and <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a>).

<a id="tbl-d-2"></a>



Table D.2: Pipeline checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The pipeline uses the trusted reusable build template, or a documented equivalent | Workflow reference | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-worked-example">13.6</a> |
| Cloud and registry access uses federated, short-lived credentials scoped per environment | Identity configuration | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-identity">15.3</a> |
| No long-lived secrets are stored in pipeline settings; remaining secrets are in a secrets manager and rotated | Secrets inventory | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-secrets-in-pipelines">15.5</a> |
| Builds run on ephemeral, isolated runners; untrusted pull requests cannot reach privileged runners | Runner configuration | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-runner-isolation">15.2</a> |
| Third-party actions and tools are pinned by digest and mirrored or approved | Workflow lint results | <a href="../chapters/ch12-dependency-management.md#sec-pinning-registries">12.2</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-threat-model">15.1</a> |
| Untrusted input is never interpolated into scripts | Workflow lint results | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| The fetch phase is separated from a build phase without network access, where the tier requires it | Build logs | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-hermetic-reproducible">13.1</a> |
| The build produces signed provenance and an SBOM for every artefact | Attestations in the registry | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-provenance-attestations">13.3</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms">14.2</a> |
| Deployment to production is possible only from protected branches through the pipeline or GitOps | Environment protection | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-cluster-guardrails">18.4</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-auditing-cd">22.5</a> |
| Pipeline logs and evidence are exported to retained, tamper-evident storage | Evidence store records | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-pipeline-evidence">22.3</a> |



<a id="sec_d_3"></a>

## D.3 Image Checklist

These items check that a container image is minimal, current, signed and safe to run (<a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">Chapter 18</a>).

<a id="tbl-d-3"></a>



Table D.3: Image checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The image starts from an approved, minimal base image | Provenance; admission decision | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> |
| The build is multi-stage; build tools and sources are absent from the final image | Image inspection | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> |
| The image runs as a non-root user with a fixed identifier and needs no writable root file system | Image metadata | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> |
| No secrets are present in any layer | Image secret scan | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> |
| The image has an SBOM and is scanned continuously, with VEX applied | SBOM; scan records | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-image-scanning">18.2</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-vex-advisories">14.3</a> |
| The image is younger than the maximum age and is rebuilt when its base changes | Admission decision | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-image-scanning">18.2</a> |
| The image is referenced by digest and signed by the trusted build identity | Manifest; signature verification | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-image-scanning">18.2</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a> |
| The workload uses the platform chart with a restricted security context, limits, own identity and network policy | Admission decisions | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-workload-settings">18.3</a> |
| Owner, service and tier labels are present | Admission decisions | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-runtime-handoff">18.5</a> |



<a id="sec_d_4"></a>

## D.4 Release Checklist

These items check that a release is classified, evidenced, exposed progressively and reversible (<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a>).

<a id="tbl-d-4"></a>



Table D.4: Release checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The release class is computed by the pipeline from what the change touches | Release record | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">19.1</a> |
| Required checks passed on the exact commit; no unresolved Act findings without accepted risk | Release record | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">19.1</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a> |
| Threat model updated for triggered changes; approvals recorded for high-risk changes | Release record | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">19.1</a> |
| Canary analysis includes security and business signals for the service | Rollout configuration | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-progressive-delivery">19.2</a> |
| Rollback to the previous digest is automated and tested | Rollback records | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-progressive-delivery">19.2</a> |
| Feature flags for security- or money-relevant functions are changed through reviewed configuration | Configuration repository history | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-progressive-delivery">19.2</a> |
| Test accounts, data and debug settings are absent from production | Leftover scan results | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-config-environments">19.5</a> |
| Payment page scripts match the inventory, where the release touches them | Monitoring results | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-runtime-protection">19.3</a> |



<a id="sec_d_5"></a>

## D.5 Shipped Product Checklist

These items check that a product shipped to customers — an app, firmware or SDK — can be supported, updated and disclosed responsibly (Chapters <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> and <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a>).

<a id="tbl-d-5"></a>



Table D.5: Shipped product checklist

| Item | Evidence | Section |
|:---|:---|:---|
| The product’s CRA classification and support period are recorded | Classification record | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-cra-conformity">22.2</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-cra-reporting">21.4</a> |
| Each release has an SBOM, provenance and signed update packages | Release artefacts | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms">14.2</a> |
| The signing key is held in a hardware security module, with rehearsed revocation | Key ceremony and drill records | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-incident-handoff">21.5</a> |
| The product is in PSIRT scope with named product contacts | PSIRT scope list | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services">21.1</a> |
| A disclosure policy covers the product, and partners have verified security contacts | Policy; contact verification | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure">21.2</a> |
| Advisories are published with CVE identifiers and <span data-source="csaf-2-0">CSAF</span> documents | Advisory page; provider metadata | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Installed versions are measured and users can be notified or required to update | Telemetry; minimum version mechanism | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| CRA reporting roles, templates and access are in place and rehearsed | Exercise records | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-cra-reporting">21.4</a> |
| Technical documentation is generated per release | Documentation build | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-cra-conformity">22.2</a> |



<a id="sec_d_6"></a>

## D.6 Practice Checklists by Chapter

The following checklists repeat the review checklist at the end of each chapter, for use in programme reviews.

<a id="sec_d_6_1"></a>

### D.6.1 Chapter 1: Secure Software Delivery Foundations

- □ Every path from a change to production is mapped, including manual and emergency paths.
- □ The four assurances (what we wrote, what we used, how we built it, what we shipped) are assessed for each product.
- □ Pipeline identities are inventoried and use short-lived federated credentials.
- □ Changes to pipeline definitions require the same review as production code.
- □ Each security check is placed by speed, precision and actionability, within a time budget.
- □ Secure defaults are shipped in templates and products, with visible, logged deviations.
- □ Every delivery control has one accountable team and a link to its evidence.

<a id="sec_d_6_2"></a>

### D.6.2 Chapter 2: Secure Development Programmes and Maturity

- □ The programme uses the <span data-source="nist-2022-secure-software-development">SSDF</span> for required outcomes and keeps evidence for attestation.
- □ A <span data-source="owasp-samm-2">SAMM</span> (or equivalent) assessment exists, with scores per stream and a date.
- □ Target maturity is set per stream from risks and obligations, not uniformly.
- □ Gaps are grouped into a small number of funded initiatives with owners and outcomes.
- □ Programme governance reuses existing forums and reports measures at least quarterly.
- □ Every team has a volunteer champion with protected time and manager agreement.
- □ Risk acceptances need approval and expire, and are reported separately from fixes.

<a id="sec_d_6_3"></a>

### D.6.3 Chapter 3: Security Requirements and Abuse Cases

- □ Each product has one consolidated, versioned set of security requirements with sources.
- □ Generic requirements come from a per-tier subset of a standard such as OWASP <span data-source="owasp-2025-application-security-verification">ASVS</span>.
- □ Security capabilities are stories; baseline requirements are in a short definition of done.
- □ Abuse cases are written for tier 1 and fraud-prone features with realistic attacker personas.
- □ Every security-relevant story has testable criteria, including negative ones.
- □ Each requirement has a verification method, automated where possible.
- □ Products with digital elements have Annex I requirements mapped, a support period and evidence.

<a id="sec_d_6_4"></a>

### D.6.4 Chapter 4: Threat Modelling in Delivery Teams

- □ Each tier 1 and 2 service has a living threat model stored with its code.
- □ Triggers and thresholds decide when a change needs a model and how deep it goes.
- □ The technique matches the change type, and business features include abuse cases.
- □ APIs, events, AI features and third-party boundaries are modelled with specific prompts.
- □ Every accepted mitigation links to a backlog item and a test.
- □ Security rules are enforced in services, not only in clients.
- □ Coverage and outcome measures are reported together.

<a id="sec_d_6_5"></a>

### D.6.5 Chapter 5: Secure Coding Practices

- □ Findings from all sources are classified by CWE and by root cause.
- □ The classes that recur have a funded structural fix, not only instance fixes.
- □ New code uses approved memory-safe languages unless a recorded decision says otherwise.
- □ Memory-unsafe code that parses external input is hardened and continuously fuzzed.
- □ Framework security settings live in templates and shared libraries and are tested in responses.
- □ Unsafe functions are restricted by tool rules, and suppressions carry a reason, expiry and approver.
- □ Security controls fail closed, and every fail-open decision is recorded, limited and tested.
- □ Each language family has a short standard with owners, and most rules have automated checks.

<a id="sec_d_6_6"></a>

### D.6.6 Chapter 6: Secure Code Review

- □ The purpose of security review is published, and routine checks are left to tools.
- □ Change types have short review questions, and authors answer them in the pull request.
- □ Changes are classified by risk, and ownership rules enforce the required review level.
- □ Large high-risk changes are split, and high-risk designs are reviewed before coding.
- □ Generated code is labelled where it dominates a change and reviewed at least as critically.
- □ Security agents run isolated under agreed data terms, feed the shared backlog, and skill packs are reviewed and pinned before use.
- □ Automated findings appear only on changed lines, with a short, published list of blocking checks.
- □ Merge policies require independent approval and cannot be bypassed without an audit trail.
- □ Escape reviews feed checklists, rules and training, and review quality is sampled.

<a id="sec_d_6_7"></a>

### D.6.7 Chapter 7: Static and Composition Analysis

- □ Static rule sets are curated to the organization’s vulnerability classes and include custom rules.
- □ Analysers are benchmarked against real past vulnerabilities, and dismissal rates are tracked per rule.
- □ Dependency findings are prioritized by reachability, exploitation and exposure, not severity alone.
- □ Push protection blocks secrets, and every leaked secret is rotated and its use checked.
- □ Long-lived secrets are inventoried and replaced by federated identity where possible.
- □ Baselines separate existing findings, and the baseline has a target and a trend.
- □ Findings are routed to owners through the service catalogue and stored in one place.
- □ Gates block only on a short, published list of high-confidence conditions, with exceptions that expire.
- □ Every repository runs the shared baseline workflow, and repositories without it are reported.

<a id="sec_d_6_8"></a>

### D.6.8 Chapter 8: Dynamic, Interactive and API Testing

- □ Passive scans run on every merge, and authenticated active scans run at least nightly in ephemeral environments.
- □ Scanners are fed API specifications and functional test traffic, and their reach is measured.
- □ Interactive testing is used only where the stack is supported and test coverage is high.
- □ The API inventory combines specifications, gateway configuration and observed traffic.
- □ Responses are checked against schemas for undeclared fields.
- □ Parsers and input handlers of untrusted data are fuzzed continuously with saved corpora.
- □ An authorization model drives tests for forbidden combinations of role, operation and ownership.
- □ Every service runs the shared token validation suite.
- □ The pipeline fails when a new operation has no authorization entry.

<a id="sec_d_6_9"></a>

### D.6.9 Chapter 9: Penetration Testing, Bug Bounty and Disclosure Programmes

- □ Each test has a fixed core and a variable part chosen from recent changes and threat models.
- □ Testers receive specifications, test accounts, threat models and the questions to answer.
- □ Rules of engagement are written, authorized and cover third parties and emergency contacts.
- □ Testers report against a methodology and state which test cases were not performed.
- □ A vulnerability disclosure policy with safe harbour and <span data-source="rfc-9116">security.txt</span> exists before any bounty.
- □ External reports are acknowledged and triaged within published times.
- □ Human findings are imported as data into the findings store and owning teams’ backlogs.
- □ Every fix has a regression test, and high and critical findings are retested.
- □ Significant changes, including new payment methods, are tested before release.
- □ Mobile apps are also tested with a changed client, and no secret shared by all copies is in the app.

<a id="sec_d_6_10"></a>

### D.6.10 Chapter 10: Securing AI-Assisted Development

- □ Each AI tool is placed on the autonomy spectrum, and controls match its capabilities.
- □ Approved tools have contracts covering retention, training and data location, and central configuration.
- □ Agents run in sandboxes with limited egress and their own short-lived, narrowly scoped identities.
- □ Agents cannot approve, merge, read pipeline secrets or change workflow, ownership or instructions files.
- □ No agent combines untrusted input, sensitive data and external communication.
- □ Secrets and sensitive data are excluded from assistant context.
- □ Instructions files are owned, reviewed and checked for hidden characters.
- □ Provenance of agent-produced changes is recorded automatically, with a human author and a different approver.
- □ Models come from an internal registry in safe formats, with checksums in a machine learning bill of materials.
- □ Agent designs are reviewed against the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span>, including memory and context poisoning.
- □ AI features have abuse cases, output handling rules and an evaluation suite that gates changes to models, prompts, sources and tools.
- □ Local agents have central settings, named folders and no way to switch off all confirmations outside a sandbox.
- □ Skills, plug-ins and hooks are reviewed, fixed in version and listed in a catalogue.

<a id="sec_d_6_11"></a>

### D.6.11 Chapter 11: Software Supply Chain Threats

- □ The supply chain is mapped from source to running service, including pipelines, runners and tools.
- □ Risks are recorded for every class: sources, dependencies, build, distribution and delivery system.
- □ Components are ranked by reach and privilege, and high-reach components have specific controls.
- □ Health signals are reviewed for high-reach third-party components.
- □ Tabletop exercises have tested the organization’s response to each class of public incident.
- □ Targets are set against <span data-source="slsa-spec">SLSA</span> build levels and <span data-source="openssf-s2c2f">S2C2F</span>, mapped to the organization’s control set.
- □ Developer workstations are treated as a link in the supply chain.
- □ Critical software suppliers are identified, including delivery tool suppliers.
- □ Contracts with critical suppliers require attestations, transparency artefacts and notification times.

<a id="sec_d_6_12"></a>

### D.6.12 Chapter 12: Dependency Management

- □ New dependencies are evaluated proportionately, with preferred packages for common functions.
- □ The tree size added by each direct dependency is known, and unused dependencies are removed.
- □ Applications commit lock files and install strictly from them; pipeline actions are pinned to commits.
- □ Pipelines and developer machines install only through an internal registry.
- □ Updates are automated, small and frequent, with a short release delay and a documented fast path.
- □ Dependency lag and end-of-life versions are tracked per service.
- □ Internal packages use reserved namespaces resolved from one source only.
- □ Install scripts are disabled by default, with an allow-list.
- □ The organization’s own packages are published from CI with federated credentials and provenance.
- □ A short open source policy maps each rule to a tool, has owners and reports adherence.
- □ The response to a self-spreading package is rehearsed: disconnect, preserve, revoke from a clean machine, compare published versions, rebuild.

<a id="sec_d_6_13"></a>

### D.6.13 Chapter 13: Build Integrity and Provenance

- □ Builds run in ephemeral, isolated environments, with no writable state shared with untrusted builds.
- □ Inputs are declared and pinned, and critical builds run without network access during compilation.
- □ Critical artefacts and distributed products are reproducible or on a path toward it.
- □ <span data-source="slsa-spec">SLSA</span> build level targets are set per artefact class, including base images and products.
- □ Provenance is generated and signed by a component that build steps cannot modify.
- □ Attestations are stored with artefacts and kept for the required retention period.
- □ Signing uses short-lived workload identities, or keys held in hardware and used only by trusted jobs.
- □ Every signing identity and key has an owner, and revocation is rehearsed.
- □ Admission control verifies signer identity, repository and branch, and is tested with non-compliant artefacts.
- □ Devices and customers can verify distributed artefacts.

<a id="sec_d_6_14"></a>

### D.6.14 Chapter 14: SBOM, VEX and Transparency

- □ SBOMs meet minimum elements, including identifiers, hashes and relationships.
- □ A build-time SBOM is generated for every artefact, including base image contents, and attested.
- □ SBOMs are stored with artefacts and in a central inventory linked to running workloads and owners.
- □ “Not affected” VEX statements require evidence and approval and are revisited when products change.
- □ Products publish advisories and VEX in standard formats.
- □ Supplier SBOMs are requested specifically, validated, loaded into the inventory and linked to deployments.
- □ Regulatory SBOM obligations are mapped and met from the same inventory, with retention for support periods.
- □ The “are we affected?” query is rehearsed, and SBOM coverage of production workloads is measured.

<a id="sec_d_6_15"></a>

### D.6.15 Chapter 15: Securing the CI/CD System

- □ The delivery platform is threat modelled against the OWASP CI/CD risks and classified as tier 0.
- □ Trust zones separate untrusted builds, trusted builds, release and deployment.
- □ Runners are ephemeral and isolated, with runner groups per zone and restricted egress.
- □ Pipelines use federated, short-lived credentials with trust policies requiring repository, branch, workflow and environment.
- □ Each job has least privilege, and the default job token is read-only.
- □ Organization rulesets protect default and release branches and target all repositories by default.
- □ Workflow, ownership and instruction files need platform owner approval and are linted for injection and dangerous triggers.
- □ Untrusted pull requests run without secrets or write permissions.
- □ Remaining secrets are inventoried, scoped, owned, rotated and revocable in a rehearsed procedure.
- □ Platform administrators use separate privileged accounts, and audit logs reach security operations.

<a id="sec_d_6_16"></a>

### D.6.16 Chapter 16: Infrastructure as Code Security

- □ Common misconfigurations are known from benchmarks and standards, and scans run on code and plans.
- □ Apply pipelines are split by layer and environment with scoped, federated identities.
- □ Logging, backup and security resources are protected by organization policies that pipelines cannot change.
- □ High-impact misconfigurations block merges, with recorded exceptions.
- □ Modules are tested in sandboxes, including tests that permissions are limited.
- □ Drift is detected continuously, and console changes in production are restricted to break-glass.
- □ Secure modules and golden paths exist for common resources, and adoption is measured.
- □ Module versions are pinned, updated automatically and deprecated when insecure.
- □ State is encrypted, separated by layer and environment, and readable only by apply pipelines.
- □ Secrets are kept out of IaC code and state through secrets managers and managed identities.

<a id="sec_d_6_17"></a>

### D.6.17 Chapter 17: Policy as Code and Guardrails

- □ A small number of policy engines is chosen, each with a clear domain.
- □ Policies live in one repository, mapped to standards, with owners and tests.
- □ External context, such as tiers and account classifications, comes from authoritative sources and is protected.
- □ Each production-critical rule is enforced at admission or run time, not only in pipelines.
- □ Admission scoping labels are managed by infrastructure code and protected.
- □ Admission failure modes are decided per environment, with tested break-glass.
- □ Exceptions are code with narrow scope, owner, approver and expiry, and patterns lead to platform changes.
- □ Policies are tested with unit tests and real inputs from all teams, signed, versioned and rolled out by environment.
- □ New policies move from audit to warn to enforce on published dates.
- □ Coverage of standards by enforced policies, denials and exceptions are measured.

<a id="sec_d_6_18"></a>

### D.6.18 Chapter 18: Container and Kubernetes Delivery Security

- □ Production images start only from a short list of approved, minimal, signed base images.
- □ Images are built in multiple stages, run as non-root and contain no secrets.
- □ Images are scanned at build, in the registry and in clusters, using SBOMs and VEX.
- □ Base images are rebuilt on a schedule, and dependent images are rebuilt and redeployed automatically.
- □ Production images are referenced by digest and have a maximum age enforced at admission.
- □ Workloads use restricted security contexts, resource limits, per-workload identities and default deny network policies from templates.
- □ Namespaces are created by code, with team-scoped deploy access through GitOps.
- □ Admission verifies signatures, provenance and approved bases, with failure modes decided per tier.
- □ Cluster configuration and add-ons are managed as code and treated as a supply chain.
- □ Runtime sensors receive expected behaviour and deployment context, and findings feed back into templates and policies.

<a id="sec_d_6_19"></a>

### D.6.19 Chapter 19: Secure Release, Deployment and Runtime Feedback

- □ Changes are classified by the pipeline from what they touch, tier and change type.
- □ Release gates read evidence from the delivery system and produce a release record.
- □ Human approval is targeted to high-risk changes, with separation of duties enforced by the platform.
- □ Freeze policies allow security fixes on a lighter path.
- □ Canary analysis includes security and business signals chosen from threat models.
- □ Rollback is automated and security staff can request it; flags for sensitive features are changed through review.
- □ Runtime rules are managed as code, and virtual patches are tracked to code fixes.
- □ Payment page scripts are inventoried and monitored for unauthorized changes.
- □ Security chaos experiments test delivery and runtime controls, and critical ones run automatically.
- □ Non-production environments are separated, use synthetic data and are checked for test leftovers in production.

<a id="sec_d_6_20"></a>

### D.6.20 Chapter 20: Vulnerability Management for Software

- □ All sources of findings feed one store with a common schema and history.
- □ Findings are deduplicated and grouped by root cause before reaching teams.
- □ Every finding has an owner from the service catalogue, and unowned components are escalated.
- □ Not-affected decisions are recorded as VEX statements.
- □ Prioritization uses exploitation, exposure and business context, for example through <span data-source="cisa-ssvc">SSVC</span>.
- □ Remediation targets per decision class match what the delivery system can achieve.
- □ Risk acceptances are explicit, approved at the right level and expire.
- □ Most fixes flow through automated updates and rebuilds, ordered by the dependency graph.
- □ Findings close only on evidence from the deployed artefact.
- □ Reports show time to remediate, adherence and coverage, not only counts.
- □ For exposed systems, remediation clocks start when the fix is available, and own fixes stay private until the release and advisory appear.
- □ An emergency update of a runtime or framework is rehearsed yearly and confirmed on the running process, not only in the package list.

<a id="sec_d_6_21"></a>

### D.6.21 Chapter 21: Product Security Incident Response and Disclosure

- □ A PSIRT with a lead, a defined scope and services exists, even as a virtual team.
- □ Intake channels, including support and partner routes, reach the PSIRT with an on-call owner.
- □ A public disclosure policy sets timelines, safe harbour and disclosure expectations.
- □ Embargoed fixes, releases and advisories are coordinated to appear together.
- □ Partners and downstream vendors are identified and have verified security contacts.
- □ Advisories state affected versions, risk and actions, with CVE identifiers and <span data-source="csaf-2-0">CSAF</span> twins.
- □ Users are actively notified through in-app, device and partner channels.
- □ CRA reporting roles, templates, access and criteria for active exploitation are in place and rehearsed.
- □ Escalation criteria and joint handling with incident response are agreed in advance.
- □ Each valid report leads to at least one change in threat models, standards, tests or tools.

<a id="sec_d_6_22"></a>

### D.6.22 Chapter 22: Compliance and Assurance for Delivery

- □ Applicable standards and regulations for delivery are listed with owners.
- □ One common control set maps delivery controls to all applicable requirements, with partial coverage marked.
- □ Gaps and controls without mapped requirements are reviewed and decided.
- □ CRA classification, essential requirements and technical documentation are addressed for each product.
- □ Technical documentation is generated from delivery evidence per release where possible.
- □ Evidence is collected from all delivery systems into tamper-evident storage with sufficient retention.
- □ Continuous control monitoring tests controls over complete populations, with reconciliation against runtime.
- □ Attestations are mapped to evidence, reviewed before signature and declare gaps honestly.
- □ Segregation of duties and emergency changes are enforced and evidenced by the platform.
- □ Auditors are engaged early, with agreed evidence and queries.

<a id="sec_d_6_23"></a>

### D.6.23 Chapter 23: Measuring and Scaling Secure Delivery

- □ Security outcome, coverage, delivery and experience measures are reported together.
- □ Each headline metric has a counter-metric to detect distortion.
- □ Coverage is measured against a reconciled inventory, including acquired systems.
- □ Developer experience with security tools is measured regularly with surveys and system data.
- □ Blocking checks are fast, clear and precise; noisy rules are treated as tooling defects.
- □ Paved roads include security controls by default and are maintained as products.
- □ Only essential controls are mandated through policy; the rest spread through convenience.
- □ Programme costs and benefits are quantified with the organization’s own data.
- □ The roadmap is reviewed yearly against outcomes, threats, regulation and organizational change.
- □ Reviews report failures and gaps as openly as successes.

---

← [Appendix C — Control Crosswalk](appendix-c-control-crosswalk.md) · [Contents](../../README.md) · [Appendix E — Vulnerability and Test Catalog](appendix-e-vulnerability-and-test-catalog.md) →
