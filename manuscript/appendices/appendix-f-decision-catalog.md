← [Appendix E — Vulnerability and Test Catalog](appendix-e-vulnerability-and-test-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring secure delivery decisions from the Decision & Trade-off callouts of each chapter, with the options the chapter compares. It is meant as a starting point for a decision record: find the decision, read the options and the conditions in the section listed, and record the choice with its context, consequences and review date. The section each entry points to gives the conditions for choosing each option and its consequences.

**Using the catalogue.** Most secure delivery decisions recur: where a slow check runs, how review effort is allocated, how dependencies are admitted, how pipelines obtain credentials, how policies are rolled out, who may accept vulnerability risk. Treating them as recurring decisions with known options shortens debates and makes the choice explicit. Where the organization has already decided, record the decision once, with its scope and review date, in the repository where it applies, and cite it instead of reopening it. The worked example of each chapter (<a href="appendix-a-worked-cases.md#tbl-a-1">Table A.1</a>) shows one of these decisions taken for the reference retailer, with the alternatives considered and what went wrong. Enterprise-level decisions are catalogued in the *Enterprise Architecture Handbook*’s <a href="#sec_app_f">Appendix F</a>, solution-level decisions in the *Solutions Architecture Handbook*’s Appendix J, and security architecture decisions in the *Security Architecture Handbook*’s <a href="#sec_app_f">Appendix F</a>.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Secure Software Delivery Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the backbone of the secure delivery approach. | Phase-based SDL with gates; Continuous checks with risk-based review; Outcome framework (<span data-source="nist-2022-secure-software-development">SSDF</span>) with team-chosen practices | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-sdlc-to-delivery">1.1</a> |
| Choose how to manage the delivery system’s security. | Each team secures its own pipeline; Shared delivery platform with built-in controls; Production-grade governance of delivery tools | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-delivery-attack-surface">1.2</a> |
| Choose where a slow or noisy security check runs. | On every pull request, blocking; On merge or nightly, reported; In test or production, monitored | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-shift-left-right">1.3</a> |
| Choose how to address a recurring vulnerability class. | Detect and fix instances; Secure framework or template default; Language or platform change | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-by-design-default">1.4</a> |
| Choose where delivery security controls are implemented. | In each product team; In the platform, offered as defaults; By the security team, centrally operated | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-shared-responsibilities">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Secure Development Programmes and Maturity

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the depth of an <span data-source="nist-2022-secure-software-development">SSDF</span> assessment. | Practice-level self-assessment; Task-level assessment with evidence; Continuous evidence from pipelines | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-ssdf">2.1</a> |
| Choose the scope of a <span data-source="owasp-samm-2">SAMM</span> assessment. | Whole organization; Per business unit or product line; Per critical product | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-owasp-samm">2.2</a> |
| Choose how to compare the programme with peers. | No comparison; Self-assessment against <span data-source="bsimm16">BSIMM</span> activities; Formal external assessment | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-bsimm">2.3</a> |
| Choose how to fund the programme. | Central security budget; Engineering and platform budgets; Mixed: central for tools and specialists, teams for their time | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-programme-roadmap">2.4</a> |
| Choose how much time champions receive. | Best effort, no protected time; 10% to 20% protected time; Dedicated embedded security engineer | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-champions-enablement">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Security Requirements and Abuse Cases

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to manage generic security requirements. | Teams select from the full standard; Central per-tier subsets; Requirements catalogue as data with generated sets | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirement-sources">3.1</a> |
| Choose how a security requirement enters delivery. | Security story; Definition-of-done item; Acceptance criterion of a feature | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirements-backlog">3.2</a> |
| Choose when abuse cases are written. | For every feature in refinement; Only for features flagged by tier or data; In periodic workshops per product | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-abuse-misuse-cases">3.3</a> |
| Choose how a security acceptance criterion is verified. | Automated test in the pipeline; Review checklist item; Periodic expert test | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-acceptance-criteria">3.4</a> |
| Choose how to organize CRA conformity work. | Separate compliance project per product; Essential requirements in the shared catalogue; Rely on a harmonized standard when available | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-cra-essential-requirements">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Threat Modelling in Delivery Teams

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the unit of threat modelling. | System, periodically; Change, triggered; Both: living system model plus change models | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a> |
| Choose the depth of threat analysis for a change. | Checklist conversation (15 minutes); Team session with one or two techniques (1 hour); Facilitated workshop with specialists (half day or more) | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-techniques">4.2</a> |
| Choose how threat models are stored and maintained. | Documents or diagrams in a shared tool; Model as code in the repository; Generated skeleton plus human threats | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-as-code">4.3</a> |
| Choose what an event carries. | Full data (fat events); Identifiers only (thin events); Mixed: non-sensitive fields plus identifiers | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-modelling-apis-events-ai">4.4</a> |
| Choose who facilitates threat models. | Product security specialists; Trained champions in each team; Teams themselves with templates | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-scaling-threat-modelling">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Secure Coding Practices

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to respond to a recurring vulnerability class. | Fix instances as found; Detect with a custom rule; Remove structurally (safe API, language, framework) | <a href="../chapters/ch05-secure-coding-practices.md#sec-vulnerability-classes">5.1</a> |
| Choose how to handle a memory-unsafe component. | Harden and fuzz; Rewrite exposed parts; Rewrite whole component | <a href="../chapters/ch05-secure-coding-practices.md#sec-memory-safety">5.2</a> |
| Choose where security settings live. | Each service configures its own; Service template sets defaults; Shared library plus template plus checks | <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-framework-defaults">5.3</a> |
| Choose how a security control behaves when its dependency fails. | Fail closed; Fail closed with local cache; Fail open with limits and alerts | <a href="../chapters/ch05-secure-coding-practices.md#sec-error-handling">5.4</a> |
| Choose the form of the secure coding standard. | Adopt a public standard as is; Short internal standard referencing public guidance; Rules only as tool configuration | <a href="../chapters/ch05-secure-coding-practices.md#sec-coding-standards">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Secure Code Review

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how security questions reach reviewers. | Rely on reviewer experience; One generic checklist; Questions per change type, answered by authors | <a href="../chapters/ch06-secure-code-review.md#sec-review-goals-checklists">6.1</a> |
| Choose who approves high-risk changes. | Any team member; Trained champion via ownership rules; Central product security | <a href="../chapters/ch06-secure-code-review.md#sec-risk-based-review">6.2</a> |
| Choose how generated changes are reviewed. | Same as human changes; Labelled, same review level, extra checks; Higher review level for sensitive paths | <a href="../chapters/ch06-secure-code-review.md#sec-reviewing-generated-code">6.3</a> |
| Choose how automated dependency updates merge. | Always human review; Auto-merge patch updates with passing tests; Auto-merge after a waiting period | <a href="../chapters/ch06-secure-code-review.md#sec-review-automation">6.4</a> |
| Choose how to judge review effectiveness. | Activity measures only; Escape reviews for serious findings; Escape reviews plus quality sampling | <a href="../chapters/ch06-secure-code-review.md#sec-measuring-review">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Static and Composition Analysis

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the static analysis approach. | Pattern-based tool with custom rules; Whole-program taint engine; Both, in different places | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-engines">7.1</a> |
| Choose how to prioritize dependency findings. | Severity score only; Severity plus exploitation and exposure; Reachability, exploitation and exposure | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-composition-analysis">7.2</a> |
| Choose where to stop secrets. | Scan after commit; Push protection plus continuous scanning; Remove long-lived secrets with federation | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-secrets-detection">7.3</a> |
| Choose who triages findings. | Central security team; Owning team with criteria; Owning team, central for cross-team | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-triage-baselines">7.4</a> |
| Choose how strict a new gate is at launch. | Report only; Staged: report, warn, block by date; Block immediately | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-gates-delivery">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Dynamic, Interactive and API Testing

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where active dynamic scans run. | Pre-release only; Nightly against main in ephemeral environment; Targeted on pull requests plus nightly full | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dast-pipelines">8.1</a> |
| Choose whether to add interactive testing. | Static and dynamic only; IAST for well-tested tier 1 services; IAST everywhere | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-iast-rasp">8.2</a> |
| Choose the source of truth for API testing. | Hand-written API tests; Specification-driven generation; Inventory from specs, gateway and traffic | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-api-security-testing">8.3</a> |
| Choose how to fuzz a component. | API fuzzing from outside; In-process coverage-guided fuzzing; Both | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-fuzzing">8.4</a> |
| Choose how to test authorization. | Hand-written tests per feature; Replay traffic with other users’ sessions; Authorization model with generated tests and gate | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-testing-authn-authz">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Penetration Testing, Bug Bounty and Disclosure Programmes

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how penetration tests are scoped. | Fixed annual scope; Change-driven scope only; Fixed core plus variable part | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-scope-rules-engagement">9.1</a> |
| Choose the kind of test for a question. | Grey or white box application test; Black box external test; Red or purple team exercise | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-testing-methodologies">9.2</a> |
| Choose how to receive outside reports. | Disclosure policy only; Private bounty; Public bounty | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a> |
| Choose who rates the severity of human findings. | Tester’s rating as delivered; Owning team rates; Tester, team and product security agree | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-findings-to-fixes">9.4</a> |
| Choose how human testing is spread over the year. | One annual test; Annual test plus change-driven tests; Continuous programme with bounty and internal testing | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-retesting-evidence">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Securing AI-Assisted Development

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the organization’s stance on AI coding tools. | Ban; Approve assistants, restrict agents; Approve assistants and sandboxed agents | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-assistant-risks">10.1</a> |
| Choose where coding agents run. | Developer machine, confirmation per command; Local container sandbox; Managed sandbox per task | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-guardrails">10.2</a> |
| Choose how much context assistants receive. | Open files only; Repository with central exclusions; Repository plus connected tools | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-context-hygiene">10.3</a> |
| Choose how to record provenance of generated code. | No recording; Trailers and labels for agent changes; Full session logs linked to every change | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-provenance">10.4</a> |
| Choose where models come from. | Direct from public hubs; Internal registry with safe formats; Vendor-hosted models only | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-model-dataset-supply-chain">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Software Supply Chain Threats

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the scope of supply chain security. | Dependencies only; Dependencies, build and delivery system; Whole chain including suppliers and distribution | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-taxonomy">11.1</a> |
| Choose how to use public incidents. | Respond to each incident as it happens; Tabletop exercises per incident class; Exercises plus red team on delivery system | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-incidents">11.2</a> |
| Choose the primary supply chain framework. | <span data-source="slsa-spec">SLSA</span> as main reference; <span data-source="openssf-s2c2f">S2C2F</span> as main reference; Own control set mapped to several | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-frameworks">11.3</a> |
| Choose how to handle a high-reach third-party component with weak health signals. | Pin and review updates; Fork or vendor internally; Replace | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-assessing-supply-chain-risk">11.4</a> |
| Choose what to require from critical software suppliers. | Certifications and questionnaire; Attestation plus SBOM and notification terms; Attestation, artefacts, provenance and audit rights | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supplier-requirements">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Dependency Management

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how new dependencies are approved. | Developer judgement with checklist; Approved list with light exception path; Strict allow-list for all packages | <a href="../chapters/ch12-dependency-management.md#sec-selecting-open-source">12.1</a> |
| Choose the source of dependencies for builds and developers. | Public registries directly; Internal proxy registry; Vendored dependencies | <a href="../chapters/ch12-dependency-management.md#sec-pinning-registries">12.2</a> |
| Choose how dependency updates are merged. | Manual review of every update; Auto-merge patches with tests and delay; Auto-merge all with canary deployment | <a href="../chapters/ch12-dependency-management.md#sec-updating-at-speed">12.3</a> |
| Choose how to handle install scripts. | Allow all scripts; Disable by default with allow-list; Run installation only in isolated sandboxes | <a href="../chapters/ch12-dependency-management.md#sec-dependency-confusion">12.4</a> |
| Choose where open source governance sits. | Platform team with legal and security support; Dedicated open source programme office; Legal department | <a href="../chapters/ch12-dependency-management.md#sec-open-source-policy">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Build Integrity and Provenance

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how far to take build determinism. | Ephemeral builds with locked inputs; Hermetic builds without network; Reproducible builds with independent rebuild | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-hermetic-reproducible">13.1</a> |
| Choose the <span data-source="slsa-spec">SLSA</span> build level for a class of artefacts. | Level 1; Level 2; Level 3 | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-slsa-build-levels">13.2</a> |
| Choose which attestations to require for production artefacts. | Provenance only; Provenance and SBOM; Provenance, SBOM, scan and test attestations | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-provenance-attestations">13.3</a> |
| Choose how artefacts are signed. | Long-lived key in a key service; Keyless with public infrastructure; Keyless with private infrastructure | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a> |
| Choose how admission control behaves when the policy engine is unavailable. | Fail open with alerts; Fail closed with break-glass; Fail closed with cached decisions | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-verification-admission">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: SBOM, VEX and Transparency

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose which SBOM formats to produce. | <span data-source="spdx-2024-spdx-specification-3">SPDX</span> only; <span data-source="ecma-424">CycloneDX</span> only; One internal, export the other on request | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-formats">14.1</a> |
| Choose when SBOMs are generated. | From source manifests; At build time per artefact; Build time plus runtime observation | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms">14.2</a> |
| Choose how VEX statements are published. | Internal use only; With products on request; Published with every release in a standard format | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-vex-advisories">14.3</a> |
| Choose what to require from suppliers who resist sharing full SBOMs. | Full SBOM under NDA; VEX and advisories only; Analyse delivered artefacts ourselves | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-consuming-supplier-sboms">14.4</a> |
| Choose the depth of SBOMs for products under regulation. | Top-level dependencies only; Full transitive depth for applications; Full depth including firmware, OS and hardware components | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-regulatory-sbom">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Securing the CI/CD System

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose who owns the delivery platform’s security. | Each team for its own pipelines; Platform team with security standards; Platform team as tier 0 operator with security monitoring | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-threat-model">15.1</a> |
| Choose the runner model. | Hosted runners only; Ephemeral self-hosted runners; Hosted for builds, self-hosted for deployment | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-runner-isolation">15.2</a> |
| Choose how deployment to production is authorized. | Manual approval for every deployment; Automated checks with federated deploy role; Automated for routine, manual for high-risk | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-identity">15.3</a> |
| Choose where branch protection is configured. | Per repository by its administrators; Organization rulesets with exceptions; Organization rulesets plus policy checks | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| Choose where pipeline secrets live. | CI/CD platform secret store; External secrets manager via federation; No stored secrets: federation only | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-secrets-in-pipelines">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Infrastructure as Code Security

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how apply pipelines are scoped. | One pipeline, broad rights; Per environment; Per layer and environment | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-threats">16.1</a> |
| Choose where IaC policy is evaluated. | Static scan of source only; Source scan plus plan checks; Source, plan and runtime compliance | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-scanning-iac">16.2</a> |
| Choose how drift is handled. | Periodic detection and manual fix; Continuous detection with alerts; Automatic reconciliation | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-drift-immutable">16.3</a> |
| Choose how strongly modules are required. | Modules recommended; Modules default, custom code checked equally; Modules mandatory for regulated resources | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-secure-modules">16.4</a> |
| Choose how secrets for IaC-managed resources are handled. | Generated by IaC, stored in protected state; Generated by secrets manager, referenced; Managed identities, no secrets | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-state-secrets">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Policy as Code and Guardrails

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the policy engine strategy. | Built-in mechanisms of each platform; One general-purpose engine everywhere; General engine plus built-in admission | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-engines">17.1</a> |
| Choose where a production-critical rule is enforced. | Pull request only; Pull request and admission; Pull request, admission and run time | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-guardrails-stages">17.2</a> |
| Choose how Kubernetes admission rules are implemented. | Built-in validating policies and Pod Security Admission; External engine via webhook; Built-in for simple rules, webhook for signatures | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-admission-control">17.3</a> |
| Choose who approves policy exceptions. | Central security for all; Tiered by risk: champion, product security, risk owner; Policy owner per domain | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-exceptions-as-code">17.4</a> |
| Choose how new policies are introduced. | Enforce immediately; Audit, warn, enforce on published dates; Warn only, indefinitely | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-testing-releasing-policies">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Container and Kubernetes Delivery Security

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose a base image strategy. | Public general-purpose bases; Public minimal bases, pinned; Internally built minimal bases | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> |
| Choose a rebuild policy. | Rebuild on code change only; Scheduled rebuilds with review; Automatic rebuild and deploy with age limit | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-image-scanning">18.2</a> |
| Choose how workload settings are applied. | Guidance only; Template defaults; Template defaults plus admission enforcement | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-workload-settings">18.3</a> |
| Choose cluster tenancy for delivery teams. | Shared cluster, namespace per team; Clusters per tier or sensitivity; Cluster per team | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-cluster-guardrails">18.4</a> |
| Choose how expected behaviour is defined. | Generic rules only; Learned profiles; Declared profiles from delivery data, refined by learning | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-runtime-handoff">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Secure Release, Deployment and Runtime Feedback

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose a release approval model. | Change board for all changes; Peer review only; Risk-based classes with evidence gates | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">19.1</a> |
| Choose a progressive delivery technique for tier 1 services. | Blue-green; Canary with automated analysis; Feature flags per user group | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-progressive-delivery">19.2</a> |
| Choose where runtime rules are managed. | Security team console; Rules as code in a central repository; Rules as code in service repositories | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-runtime-protection">19.3</a> |
| Choose where security experiments run. | Test environments only; Production, announced; Production, partly unannounced | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-security-chaos">19.4</a> |
| Choose a test data approach. | Production copies; Masked production data; Synthetic data | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-config-environments">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Vulnerability Management for Software

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where findings are managed. | In each tool; Central store, synchronized to team trackers; Central store only | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-intake">20.1</a> |
| Choose a prioritization model. | <span data-source="cvss-4-0">CVSS</span> base score thresholds; Score plus exploitation and tier; Decision tree such as <span data-source="cisa-ssvc">SSVC</span> | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-prioritization">20.2</a> |
| Choose who may accept vulnerability risk. | Security team only; Service owner only; Tiered by decision class | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a> |
| Choose how transitive vulnerabilities are fixed. | Wait for intermediate libraries; Per-service overrides; Central platform overrides | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale">20.4</a> |
| Choose the headline vulnerability metric. | Open findings count; Time to remediate by class; Target adherence with coverage | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-metrics">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Product Security Incident Response and Disclosure

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to staff the PSIRT. | Dedicated PSIRT team; Virtual team with a small core; Outsourced intake with internal handling | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services">21.1</a> |
| Choose a default disclosure deadline. | No fixed deadline; 90 days default with extensions; Shorter deadline, such as 45 days | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure">21.2</a> |
| Choose how to obtain CVE identifiers. | Request from another CNA; Become a CNA for own products; No CVE identifiers | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| Choose who decides on CRA reporting. | Legal function; PSIRT lead with legal advice; Committee | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-cra-reporting">21.4</a> |
| Choose how PSIRT and incident response are organized. | Separate teams, escalation criteria; PSIRT inside incident response; Joint team for products and services | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-incident-handoff">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Compliance and Assurance for Delivery

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose a base framework for the common control set. | Organization’s own controls only; NIST <span data-source="nist-2022-secure-software-development">SSDF</span> as backbone; <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A as backbone | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-control-mapping">22.1</a> |
| Choose how CRA technical documentation is produced. | Written manually per product; Generated per release from delivery evidence; Hybrid: generated evidence, written narrative | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-cra-conformity">22.2</a> |
| Choose how auditors access evidence. | Prepared evidence packs; Exports from the evidence store; Read-only query access | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-pipeline-evidence">22.3</a> |
| Choose what to offer customers as assurance. | Practice-level attestation form; Artefact-level attestations; Both, from the same evidence | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-attestations">22.4</a> |
| Choose how segregation of duties is enforced. | Separate release team; Peer review enforced by platform; Peer review plus targeted approvals | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-auditing-cd">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Measuring and Scaling Secure Delivery

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the scope of the secure delivery scorecard. | Security activity metrics; Security outcomes and coverage; Balanced delivery, security and experience | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-metrics-together">23.1</a> |
| Choose how to handle a noisy but important check. | Keep blocking; Warn only while tuning; Move to a later stage with triage | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-developer-experience">23.2</a> |
| Choose how secure practices spread across teams. | Mandates and audits; Paved roads, voluntary; Paved roads plus policy for essentials | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-paved-roads">23.3</a> |
| Choose how to justify security investment. | Compliance requirement; Qualitative risk ratings; Own data plus quantified scenarios | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-security-economics">23.4</a> |
| Choose when to adopt an emerging practice. | Early, broadly; Early, for highest-risk components; When it becomes standard | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-roadmap-emerging">23.5</a> |

---

← [Appendix E — Vulnerability and Test Catalog](appendix-e-vulnerability-and-test-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
