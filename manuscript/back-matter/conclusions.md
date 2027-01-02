← [23. Measuring and Scaling Secure Delivery](../chapters/ch23-measuring-and-scaling-secure-delivery.md) · [Contents](../../README.md) · [Appendix A — Worked Cases on the Reference Scenario](../appendices/appendix-a-worked-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

Secure software delivery is the discipline of making security a property of the way software is built and shipped, rather than a stage it passes through: deciding what each change must protect, verifying the code and its components with checks engineers trust, building artefacts that can prove where they came from, protecting the pipelines that build and deploy them, releasing in ways that limit harm, and handling the vulnerabilities that will still be found. The chapters of this handbook cover that discipline from the programme that runs it to the measures that show whether it works. This closing section draws together the principles that recur across them, shows how the chapters fit together, retells the reference scenario as one story and suggests how to put the handbook to work.

<a id="B_sec_cross_cutting_principle_5e3e8f9b1a"></a>

## Cross-Cutting Principles

<div class="rc2-list-group">

1.  **Secure the delivery system as production.** Source control, pipelines, runners, registries and their identities decide what reaches customers; they deserve the same protection, monitoring and change control as the services they deliver (Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> and <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a>).
2.  **Make the secure way the easy way.** Templates, paved roads, secure frameworks and preferred packages give most teams most of their security by default, and turn whole classes of defect into things that cannot happen (Chapters <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>, <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a> and 23).
3.  **Spend human attention where it matters.** Risk-based triggers for threat models, review levels by change type and risk classes for releases focus people on the few changes that need judgment and let the rest flow (Chapters <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a>, <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">6</a> and 19).
4.  **Trust signals, not volume.** A scanner that engineers ignore is worse than none; tune rules for precision, deduplicate findings, prioritize by exploitation and exposure, and measure false positives as defects of the security tooling (Chapters <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> and <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a>).
5.  **Know what you ship.** Inventories of dependencies, SBOMs per artefact, VEX statements and provenance turn questions such as “where is this library?” from weeks of searching into minutes of querying (Chapters <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>, <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">12</a> and <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a>).
6.  **Prove where artefacts come from.** Ephemeral, isolated builds on trusted templates, signed provenance and verification at admission close the gap between “built securely” and “running in production” (Chapters <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a>, <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">17</a> and <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a>).
7.  **Replace long-lived secrets with short-lived identities.** Federation for pipelines and workloads, scoped roles and rehearsed revocation remove the credentials attackers most like to steal (Chapters <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> and <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a>).
8.  **Encode standards as tested policy.** Policies with tests, rolled out from audit to warn to enforce, with exceptions as code that expire, make standards real at every stage of delivery (Chapters <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a> and <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">17</a>).
9.  **Rebuild instead of patching in place.** Small, frequently rebuilt images and automated update chains make most vulnerability fixes a by-product of routine delivery rather than a project (Chapters <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">12</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a> and <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>).
10. **Release progressively and watch security signals.** Canaries with security and business signals, fast rollback and flags treated as code catch harmful changes while they affect few users (Chapter 19).
11. **Close on evidence from what runs.** Findings close when the deployed artefact shows the fix, coverage is measured against reconciled inventories, and controls are tested over complete populations (Chapters 20 and 22).
12. **Be a trustworthy vendor.** A PSIRT, a disclosure policy, clear advisories with CVE identifiers and <span data-source="csaf-2-0">CSAF</span>, and rehearsed regulatory reporting serve customers, partners and researchers who depend on shipped products (Chapters 9, 14 and 21).
13. **Let evidence be a by-product.** Release records, decision logs and attestations generated by the delivery system make audits and conformity assessments cheaper and more convincing than screenshots (Chapter 22).
14. **Measure security and delivery together.** Outcome, coverage, delivery and experience measures, each with a counter-metric, keep the programme honest and stop security from being improved at the expense of delivery, or the other way round (Chapters 2 and 23).
15. **Learn from every failure.** Each incident, escape and near miss should change at least one control in the delivery system, not only the behaviour of the people involved (all chapters).

</div>

<a id="B_sec_how_the_chapters_fit_to_27460e5fd1"></a>

## How the Chapters Fit Together

The chapters are ordered so that each one relies mainly on those before it.

- **Foundations and programme (Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>–<a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a>).** The foundations chapter defines secure delivery, frames the delivery system as an attack surface and sets out the baseline assessment that the rest of the book improves. The programme chapter chooses the frameworks, roles, champions and maturity targets through which the work is organized. Security requirements and abuse cases say what each feature must protect, and threat modelling in delivery teams finds what the requirements missed, at the scale of a change.
- **Writing and verifying secure code (Chapters <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>–<a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a>).** Secure coding practices remove vulnerability classes by design; secure code review catches what remains in changes; static and composition analysis automate what machines can find in code and dependencies; dynamic, interactive and API testing check the running application; penetration testing, bug bounty and disclosure programmes bring in external eyes. Securing AI-assisted development applies all of these to code produced with assistants and agents.
- **The software supply chain (Chapters <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>–<a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a>).** Supply chain threats map what the organization depends on and how each dependency could be attacked. Dependency management controls what enters; build integrity and provenance make the build trustworthy and provable; SBOM, VEX and transparency describe what was built and whether it is affected by a vulnerability; securing the CI/CD system protects the machinery that ties them together.
- **Secure infrastructure and release (Chapters <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a>–<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a>).** Infrastructure as code security brings infrastructure into the delivery system; policy as code enforces standards at every stage; container and Kubernetes delivery security hardens what runs; secure release, deployment and runtime feedback limits harm at release and turns production experience into better controls.
- **Vulnerabilities, compliance and performance (Chapters <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>–<a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a>).** Vulnerability management turns findings into decisions and fixes; product security incident response and disclosure handles vulnerabilities in shipped products and meets the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s reporting obligations; compliance and assurance turn delivery evidence into audit and conformity evidence; measuring and scaling shows whether the programme works and spreads it through paved roads.

<a id="B_sec_the_reference_scenario__079e969d32"></a>

## The Reference Scenario as One Story

Read in sequence, the worked examples tell the story of two years in the life of the retailer’s checkout delivery system. It begins with a baseline that many organizations will recognize: 14 long-lived cloud credentials in pipelines, three shared stateful runners, workflow files editable by everyone, branch protection on 27 of 40 repositories, no SBOMs or provenance and a median of 31 days to fix critical dependency vulnerabilities. The programme chapter organizes the response, with champions in every team and a maturity target. Requirements, threat models, coding standards and reviews reduce the defects that reach production; testing, bounty and penetration testing find more of what remains, faster.

The supply chain part replaces the riskiest dependencies on mutable actions and unvetted packages with an internal registry, a minimum release age and a trusted build template that produces signed provenance at <span data-source="slsa-spec">SLSA</span> Build Level 3 for the order, payments and checkout services. SBOMs and VEX let the retailer answer, in 40 minutes, which images contain a vulnerable XML library. The CI/CD system loses its long-lived credentials to federation and its shared runners to ephemeral ones. Infrastructure, policies and containers follow: misconfigurations fall, 34 policies move from audit to enforcement, four approved base images replace nine, and a critical base image flaw is fixed across the fleet in 31 hours. Releases move from a weekly change board to risk-based classes with evidence, and a payment change reaches customers in five weeks instead of three months.

The last part shows the system under pressure. A critical JSON library flaw is fixed across 60 components in six days with a fifth of the effort of the Log4Shell response. A deep link flaw in the loyalty app is disclosed with partners and a CVE. A <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment uses release records instead of screenshots. And each worked example also contains a failure — a copied policy that matched the wrong repositories, a vendored library that escaped the rebuild chain, a partner contact who had left, an evidence export that was never enabled, a set of acquired repositories that never entered the scorecard. The failures are as instructive as the successes: most of them are gaps in scope, which is why reconciling inventories with what actually runs recurs throughout the book.

<a id="B_sec_putting_the_handbook_to_13525ed02b"></a>

## Putting the Handbook to Work

Few organizations can adopt everything at once, and none should try. A practical sequence follows the baseline in <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a>:

<div class="rc2-list-group">

1.  **Assess the delivery system as an attack surface.** List pipeline credentials, runner types, who can change workflows and protected branches, and whether artefacts are signed. This takes weeks, not months, and usually reveals the most urgent work.
2.  **Remove the largest delivery system risks first.** Federate pipeline identities, protect branches and workflow files, isolate runners. These changes protect everything else.
3.  **Fix signal quality before adding tools.** Tune the scanners you have, make checks fast and route findings to owners before buying more.
4.  **Build the paved road.** A trusted build template, a workload chart and infrastructure modules carry most controls to most teams with little effort per team.
5.  **Make vulnerability management a flow.** Inventories, SBOMs, prioritization by exploitation and automated updates turn the backlog into a stream.
6.  **Generate evidence and measure outcomes.** Release records, decision logs and a balanced scorecard show what works and make audits a by-product.

</div>

The review checklists at the end of each chapter, collected and extended in <a href="../appendices/appendix-d-secure-delivery-checklists.md#sec_app_d">Appendix D</a>, are a starting point for an assessment. The decision catalog in <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> lists the recurring choices with their options, and <a href="../appendices/appendix-c-control-crosswalk.md#sec_app_c">Appendix C</a> maps the practices of this book to <span data-source="nist-2022-secure-software-development">SSDF</span>, <span data-source="owasp-samm-2">SAMM</span>, <span data-source="slsa-spec">SLSA</span>, <span data-source="owasp-2025-application-security-verification">ASVS</span> and the CRA.

<a id="B_sec_looking_ahead_manuscrip_1c4bf209ac"></a>

## Looking Ahead

Several developments will shape secure delivery over the next years. AI assistants and agents are already producing a growing share of changes; they increase the volume that reviews, tests and policies must handle, and they can also accelerate remediation, provided they work with their own identities, in sandboxes and under the same controls as human engineers. Regulation is turning good practice into obligation: the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>‘s main requirements apply from December 2027, and procurement attestations and sector rules continue to spread. Supply chain verification is moving from producers to consumers, as buyers apply their own policies to suppliers’ provenance and SBOMs. Memory-safe languages, reproducible builds and transparency logs are becoming expected for the most critical components. None of these changes the principles above; all of them raise the value of a delivery system that produces trustworthy evidence by default.

<a id="B_sec_a_closing_note_on_the_t_9f2e857ceb"></a>

## A Closing Note on the Trilogies

This handbook is the middle book of the security trilogy and the bridge between design and operation. The *Security Architecture Handbook* decides which controls the organization needs; this book builds and ships software that implements them, through a delivery system that is itself protected; the *Detection and Incident Response Handbook* watches over what runs and responds when prevention fails. The architecture trilogy provides the enterprise, solution and system context in which all three operate. Together the six books describe one organization from different perspectives, with the same facts and the same reference scenario, so that a reader can move between strategy, design, delivery and operations without changing worlds. Secure delivery is where much of that design becomes real: every principle in the sibling books eventually depends on a change being written, reviewed, built, verified and released well.

---

← [23. Measuring and Scaling Secure Delivery](../chapters/ch23-measuring-and-scaling-secure-delivery.md) · [Contents](../../README.md) · [Appendix A — Worked Cases on the Reference Scenario](../appendices/appendix-a-worked-cases.md) →
