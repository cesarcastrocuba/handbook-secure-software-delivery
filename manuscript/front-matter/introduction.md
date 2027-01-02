← [Document Control](document-control.md) · [Contents](../../README.md) · [The Product Security Engineer Role](product-security-engineer-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for delivering software securely: from the requirements and threat models that shape a change, through the code, reviews and tests that verify it, the supply chain and pipelines that build it, and the infrastructure and release practices that put it into production, to the vulnerability management, disclosure and assurance that keep it secure afterwards. It explains what each practice means, why it matters, which options and trade-offs exist, and how to recognize whether it works. It is written to be consulted while setting up an application security programme, hardening a pipeline, choosing a scanner, answering an auditor or responding to a critical vulnerability, rather than read once from cover to cover.

Most delivery organizations do not lack security tools. They lack a delivery system in which those tools fit: checks that run fast enough to be used, findings that reach the people who can fix them, pipelines that cannot be turned into an attacker’s distribution channel, and evidence that shows, for every change, what was checked and by whom. Without that system, security grows one scanner, one audit finding and one incident at a time, and simple questions go unanswered: which running services contain a vulnerable library, who could push a change to production without review, or how long it would take to rebuild every image after a base image flaw. This handbook gives delivery and security teams the practices to answer those questions and to change the answers when they are wrong.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help a product security engineer, application security lead, platform engineer or engineering leader responsible for the security of software delivery:

<div class="rc2-list-group">

1.  Set up and run a secure delivery programme that fits continuous delivery, with clear ownership, champions and measurable outcomes.
2.  Turn risks into security requirements, abuse cases and threat models that delivery teams use on every relevant change.
3.  Write, review and test code securely, with static, composition, dynamic and API testing, penetration testing and bug bounty programmes, including code produced with AI assistance.
4.  Secure the software supply chain: dependencies, builds, provenance, SBOMs, VEX and the CI/CD system itself.
5.  Secure infrastructure as code, policies, containers and releases, and feed runtime experience back into delivery.
6.  Manage vulnerabilities, disclose them responsibly, meet regulatory obligations with evidence from pipelines, and measure and scale the programme.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Secure development programmes and maturity models, including NIST <span data-source="nist-2022-secure-software-development">SSDF</span>, <span data-source="owasp-samm-2">OWASP SAMM</span> and <span data-source="bsimm16">BSIMM</span>; the product security engineer role and security champions. Security requirements, abuse cases and verification standards such as OWASP <span data-source="owasp-2025-application-security-verification">ASVS</span> and <span data-source="owasp-masvs">MASVS</span>. Threat modelling in delivery teams. Secure coding practices and standards, memory safety and secure code review. Static analysis, software composition analysis, secrets scanning, dynamic, interactive and API testing, fuzzing, penetration testing, bug bounty and vulnerability disclosure programmes. Securing AI-assisted development. Software supply chain threats, dependency management, build integrity, provenance and signing, <span data-source="slsa-spec">SLSA</span>, SBOMs, VEX and advisories. Security of source control, CI/CD pipelines, runners and pipeline identities. Infrastructure as code security, policy as code, container and Kubernetes delivery security. Secure release, progressive delivery, runtime feedback, security chaos engineering, secure configuration and test data. Vulnerability management, product security incident response, coordinated disclosure, CVE and <span data-source="csaf-2-0">CSAF</span>, reporting under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, compliance evidence and attestations, metrics, developer experience and paved roads.

**Out of scope.** The design of the organization’s security architecture — identity, network, cloud, data, cryptography and resilience controls — which the *Security Architecture Handbook* covers. Security operations, detection engineering, threat hunting, incident response, forensics and crisis management, which the *Detection and Incident Response Handbook* covers. Enterprise portfolio management, the design documents of one solution and the internal structure of one system, which the architecture trilogy covers. Product-specific configuration, certification syllabi, and legal or audit advice: regulations are described so that delivery teams can recognize their consequences, not interpret them.

<a id="B_sec_secure_delivery_and_the_2a7d7bb77a"></a>

## Secure Delivery and the Two Trilogies

This handbook is the second book of a security trilogy that follows an architecture trilogy. The *Enterprise Architecture Handbook* decides which capabilities and technologies the organization needs. The *Solutions Architecture Handbook* designs one solution across several systems. The *Software Architecture Handbook* gives one system its internal structure. Each touches secure delivery — [Section 13.5 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5), [Section 18.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec-threat-modeling) and the guardrails and paved roads of [Section 6.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads) — enough to place it in the architecture but not to practise it. This handbook practises it.

The two sibling security books frame this one. The *Security Architecture Handbook* designs the controls: which identities, boundaries, keys and policies the organization needs and why. This book builds and ships software that implements those controls, and secures the delivery system that does the building and shipping. The *Detection and Incident Response Handbook* operates the result under attack: it detects what the controls did not prevent and responds when they fail. This book defines the interfaces with both — the requirements a design sets for delivery, the telemetry and context a delivery system hands to detection, the product incidents that become operational incidents — and links to them rather than repeating them.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the security trilogy

|  | Security architecture | Secure software delivery (this book) | Detection and incident response |
|:---|:---|:---|:---|
| Question | Which controls are needed, where do they sit and why? | How is software built and shipped so that it implements them? | How is an attack detected, contained and recovered from? |
| Time horizon | Months to years | Commits, releases and iterations | Minutes to weeks |
| Typical artefacts | Trust boundary models, control mappings, exceptions, roadmaps | Threat models per change, pipeline policies, test results, SBOMs, provenance, advisories | Detection rules, playbooks, incident records, post-incident reviews |
| Primary readers | Security, enterprise and solutions architects | Engineers, product security and platform teams | Security operations and incident responders |



The security trilogy is ordered by stage, not by level. The architecture and AI trilogies descend from the enterprise to the code, one level per book; the security books follow the life of a control instead: it is designed, then built and delivered, then operated while it is detected against and responded to. This book covers the second stage, from the first line of code to the release in production; the *Security Architecture Handbook* spans all three levels of architecture.

Where a topic appears in the architecture trilogy, this handbook treats it in more depth, from the delivery perspective first, and then points to the section of the companion book that covers it at enterprise, solution or system level. Where a topic belongs to a sibling security book, this handbook describes what delivery must provide and names the sibling book that continues. A cross-reference never stands in for an explanation.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are product security engineers, application security leads and the security champions in delivery teams. Software engineers and technical leads use the handbook to make their own changes secure; platform and DevOps engineers to secure pipelines, infrastructure and clusters; engineering managers and heads of engineering to sponsor and measure the programme; and risk, compliance and audit professionals to assess it.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Product security engineer or AppSec lead | Programme, requirements, testing and vulnerability management | The Product Security Engineer Role; Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>, <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> and <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> |
| Security champion | Threat models, secure coding and review in a team | Chapters <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>–<a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">6</a> |
| Software engineer or tech lead | Secure code, tests and dependencies for one service | Chapters <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>–<a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a> and <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">12</a> |
| Platform or DevOps engineer | Pipelines, builds, IaC, policies and clusters | Part III and Part IV |
| Mobile, firmware or SDK team | Products shipped to customers and their disclosure | Chapters <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> and <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |
| Engineering manager or head of engineering | Programme, metrics, developer experience and paved roads | Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>, <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a> and <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> |
| Security architect | Delivery controls the architecture relies on | Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>, <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> and <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">17</a> |
| Risk, compliance or audit professional | Evidence, attestations and regulation | Chapters <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>–<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a>; Appendices <a href="../appendices/appendix-c-control-crosswalk.md#sec_app_c">C</a> and <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">G</a> |



Readers are assumed to know the basics of software development, version control, cloud and containers, and to be able to consult the security chapters of the architecture trilogy. No specific vendor, cloud provider, language or industry is assumed; where a framework or product is named, it is a labelled example. Specialized concepts are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations and programme | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>–<a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a> | What is secure delivery, how is a programme run, and how do risks become requirements and threat models? |
| II — Writing and verifying secure code | <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>–<a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a> | How is code written, reviewed and tested securely, including with AI assistance? |
| III — The software supply chain | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>–<a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> | How are dependencies, builds, artefacts and pipelines protected? |
| IV — Secure infrastructure and release | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a>–<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a> | How are infrastructure, policies, containers and releases secured? |
| V — Vulnerabilities, compliance and performance | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>–<a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> | How are vulnerabilities handled and disclosed, compliance shown, and the programme measured and scaled? |



- **The Product Security Engineer Role** describes how the role works and how it relates to delivery, platform and security architecture teams.
- **Part I (Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>–<a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a>)** covers secure software delivery foundations, secure development programmes and maturity, security requirements and abuse cases, and threat modelling in delivery teams.
- **Part II (Chapters <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>–<a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a>)** covers secure coding practices, secure code review, static and composition analysis, dynamic, interactive and API testing, penetration testing, bug bounty and disclosure programmes, and securing AI-assisted development.
- **Part III (Chapters <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>–<a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a>)** covers software supply chain threats, dependency management, build integrity and provenance, SBOM, VEX and transparency, and securing the CI/CD system.
- **Part IV (Chapters <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a>–<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a>)** covers infrastructure as code security, policy as code and guardrails, container and Kubernetes delivery security, and secure release, deployment and runtime feedback.
- **Part V (Chapters <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>–<a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a>)** covers vulnerability management for software, product security incident response and disclosure, compliance and assurance for delivery, and measuring and scaling secure delivery.
- **Conclusions** draw the cross-cutting principles together. **Appendices** provide the worked cases and the canonical facts of the reference scenario, templates, a control crosswalk, secure delivery checklists, a vulnerability and test catalog, a decision catalog, the standards, frameworks and regulations cited, the glossary, and the answers to the review questions. **References** list the sources cited and recommended for further reading.

Every chapter follows the same anatomy: when to use it, a key takeaway, sections made of units that answer what a practice is, what it is for, what it includes and why it is needed, an example from the reference scenario for each section, a common pitfall, a decision and trade-off table, a worked example with its alternatives, costs and a failure scenario, a review checklist, a chapter review and further reading. The chapter review lists the key takeaways and asks five review questions; each question names the section that answers it. Each concept is explained in one primary location and referenced elsewhere.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows are ordered by the handbook’s reading sequence.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain what secure delivery is and assess where you stand | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a> |
| Set up or reshape an application security programme | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">Chapter 2</a> |
| Write security requirements and abuse cases for a feature | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">Chapter 3</a> |
| Run threat modelling inside delivery teams | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">Chapter 4</a> |
| Write a secure coding standard or remove a vulnerability class | <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">Chapter 5</a> |
| Make code review catch security defects | <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">Chapter 6</a> |
| Choose and tune static, composition and secrets scanning | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">Chapter 7</a> |
| Test running applications and APIs | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">Chapter 8</a> |
| Commission a penetration test or run a bug bounty | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">Chapter 9</a> |
| Govern AI assistants and coding agents | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">Chapter 10</a> |
| Map and prioritize supply chain risks | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">Chapter 11</a> |
| Control which dependencies enter and how they are updated | <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">Chapter 12</a> |
| Make builds trustworthy and sign artefacts | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a> |
| Produce and use SBOMs, VEX and advisories | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a> |
| Harden source control, pipelines and runners | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> |
| Scan and govern infrastructure as code | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">Chapter 16</a> |
| Enforce standards as policy code | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a> |
| Secure images, workloads and clusters | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">Chapter 18</a> |
| Release safely and learn from production | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> |
| Prioritize and fix vulnerabilities at scale | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a> |
| Handle reports about shipped products and report under the CRA | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">Chapter 21</a> |
| Produce audit evidence and attestations from pipelines | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> |
| Measure the programme and scale it through paved roads | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">Chapter 23</a> |
| Check a repository, pipeline, image, release or product | <a href="../appendices/appendix-d-secure-delivery-checklists.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Numbers, frameworks and products.** All numeric targets are illustrative and must be calibrated to each organization’s size, sector, threats and constraints. Frameworks, standards, tools and products are named as labelled examples; the handbook does not endorse any vendor.

**Standards and regulation.** Standards are cited with the edition checked when the text was written. Regulations are cited to show their consequences for delivery, with the version in force at that time. Readers should confirm current requirements with their legal and compliance functions.

**Attack techniques.** Attacks are described at the level needed to build and test against them: the weakness, how an attacker reaches it, the control that prevents it and the test that shows the control holds. The handbook contains no exploit instructions.

**Cross-references.** References such as “<a href="../chapters/ch06-secure-code-review.md#sec-risk-based-review">Section 6.2</a>” or “<a href="../chapters/ch06-secure-code-review.md#tbl-6-1">Table 6.1</a>” point within this handbook and, in the digital editions, are links to that place. References to the architecture trilogy name the companion book and link to the exact section in its published edition. References to the sibling security books name the book and the topic it continues.

**Sources.** Each chapter’s further reading lists the sources it draws on, including public standards, frameworks and specifications from bodies such as NIST, OWASP, OpenSSF, FIRST, OASIS, CISA and ENISA.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All the handbooks of both trilogies use the same organization, so that examples describe it at different levels and from different perspectives. This handbook uses the fictitious, mid-size omnichannel retailer of the architecture trilogy and focuses on its online checkout and the platform that delivers it. Its assumptions are fixed:

- The retailer sells through about 180 own stores, a web shop and a mobile app. Card data is tokenized at the payment provider. During the period the book describes, it acquires a regional competitor with 40 stores.
- The checkout is built and run by five stream-aligned teams — storefront, checkout, order, payments and customer accounts — and a platform team of eight engineers. They own about 40 repositories and some 60 deployable services and libraries, with a JVM language back end and a TypeScript storefront and back end for front end.
- Code is hosted on a cloud source control platform; pipelines run on hosted runners and self-hosted runners in the primary cloud; services run on managed Kubernetes. The teams make about 120 production deployments a week, and the checkout takes up to 1,500 orders per second in the annual sale.
- The retailer also makes products with digital elements under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>: own-brand smart kitchen scales with firmware and a companion app, and a loyalty mobile app whose SDK is embedded by partners.
- Product security sits in a small team of product security specialists working with a network of security champions, alongside a security architecture practice and a security operations centre described in the sibling books.

The facts published by the *Enterprise Architecture Handbook* and the *Security Architecture Handbook* are inherited: the tokenized payment scope, the important business services and the shared security services. Each chapter of this book adds facts of its own, such as the baseline of long-lived pipeline credentials, the number of base images or the time taken to fix a critical library flaw. Numbers in examples illustrate the reasoning and are not benchmarks. Appendix A assembles the worked examples into one consistent case and lists the canonical facts of the scenario.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Product Security Engineer Role](product-security-engineer-role.md) →
