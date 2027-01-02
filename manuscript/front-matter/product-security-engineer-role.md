← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Secure Software Delivery Foundations](../chapters/ch01-secure-software-delivery-foundations.md) →

<a id="sec_the_product_security_engineer_role"></a>

# The Product Security Engineer Role

The product security engineer is accountable for making secure delivery work in practice: that delivery teams know the security requirements of what they build, that threats are considered where changes warrant it, that code, dependencies and builds are checked by controls engineers trust, that the pipelines themselves cannot be turned against the organization, and that vulnerabilities in what has shipped are found, fixed and disclosed. The role goes by many names — application security engineer, product security engineer, DevSecOps engineer, security engineer in a platform team — and by any name it works between two communities. Security specialists know vulnerabilities, attacks and standards but often see delivery as a stream of findings to be filed. Engineers know their code and pipelines but often see security as a gate that slows them down. The product security engineer speaks to both, and turns security knowledge into defaults, tests and policies that delivery teams use without thinking about them. The rest of this handbook describes the knowledge the role applies; this section describes how the role works.

<a id="B_sec_responsibilities_and_ac_9e0d836a78"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Programme.** Shape the secure delivery programme: its practices, maturity targets, champions network and roadmap, in a form that fits continuous delivery (Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a> and <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a>).
2.  **Requirements and threat models.** Provide requirement baselines and abuse cases, and coach teams to threat model the changes that need it (Chapters <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a> and <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a>).
3.  **Secure code and verification.** Maintain secure coding standards, review guidance and the static, composition, dynamic and API testing that verifies code, including code produced with AI assistance; commission penetration tests and run disclosure programmes (Chapters <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>–<a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a>).
4.  **Supply chain.** Define how dependencies are admitted and updated, how builds produce provenance and SBOMs, and how pipelines, runners and pipeline identities are protected (Chapters <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>–<a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a>).
5.  **Infrastructure and release.** Define the policies that guard infrastructure, containers and releases, and the feedback loops from production into delivery (Chapters <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a>–<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a>).
6.  **Vulnerabilities and disclosure.** Run vulnerability management for software, and the product security incident response and disclosure for shipped products (Chapters <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> and <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a>).
7.  **Evidence and measurement.** Keep delivery controls mapped to obligations, produce evidence from pipelines, and measure the programme with security, delivery and experience measures together (Chapters <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> and <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a>).

</div>

The product security engineer is accountable for the effectiveness of delivery security controls, not for the security of every line of code. Delivery teams own their code, their findings and their fixes; platform teams own the pipelines and paved roads; service owners accept residual risk. The product security engineer’s job is to make the secure way the easy way, to make risk visible, and to make sure that those who own it decide knowingly.

<a id="B_sec_working_with_delivery_p_fbed5f8a6d"></a>

## Working With Delivery, Platform and Security Architecture Teams

Most of the product security engineer’s impact comes through other teams. Delivery teams write and ship the code; platform teams build the paved roads; security architects design the controls the delivery system must implement; security operations detect what slips through. The following allocation is consistent with the security architect role in the *Security Architecture Handbook* and the governance chapters of the architecture trilogy (R responsible, A accountable, C consulted, I informed).

<a id="tbl-0-7"></a>



Table 0.7: Allocation of secure delivery activities

| Activity | Product security engineer | Security champion | Delivery team | Platform team | Security architect |
|:---|:---|:---|:---|:---|:---|
| Security requirement baseline | A, R | C | I | C | C |
| Threat model for a triggered change | C | R | A | I | C |
| Secure coding standard and rules | A, R | C | C | C | I |
| Fixing findings in a service | C | R | A | I | I |
| Pipeline, runner and build template security | C | I | I | A, R | C |
| Admission and policy-as-code rules | R | I | C | A | C |
| Vulnerability prioritization and targets | A, R | C | C | C | I |
| Product advisory and CVE record | A, R | I | C | I | I |



Two boundaries cause the most confusion. With the platform team, the product security engineer defines the requirement, usually as a policy with tests, and the platform team implements it in the paved road; neither should build the other’s part. With the security architect, the architect decides which controls a design needs and where they sit, and the product security engineer makes the delivery system implement and evidence them. When the two disagree about whether a control is feasible in delivery, the disagreement is resolved in the design, not in a late exception.

<a id="B_sec_working_with_security_c_6ff57a2973"></a>

## Working With Security Champions

Security champions are engineers in delivery teams who spend part of their time on security, typically around a tenth. They are the product security engineer’s most important partners. Champions know their code, their team’s habits and their backlog; the product security engineer brings depth, patterns and a view across teams. A healthy network meets regularly, shares findings and patterns, and has a clear route for escalation. The product security engineer supports champions with training, office hours and time in design discussions, and makes their work visible to their managers, because champion time competes with feature work and is easily lost.

Champions are not a replacement for product security specialists, nor a way to push security work onto teams without support. A champion asked to triage every scanner finding for a team, with no tooling and no time, will burn out within a year. The product security engineer’s job is to make the champion role rewarding: tooling that saves time, decisions that stick, and recognition in performance reviews.

<a id="B_sec_security_in_the_deliver_0a5ba4d7fd"></a>

## Security in the Delivery Cycle

The product security engineer works at several rhythms at once. At the speed of a pull request, the work is mostly indirect: the checks, rules and templates that the engineer has tuned do their job without human involvement. At the speed of an iteration, the engineer joins threat modelling for triggered changes, reviews high-risk designs and helps champions with difficult findings. At the speed of a quarter, the engineer reviews metrics, runs security chaos experiments, adjusts policies from warn to enforce and updates the roadmap. At the speed of an incident, the engineer joins the response to a critical vulnerability or a product security report, with hours rather than weeks to act.

Balancing these rhythms is the hardest part of the role. A product security engineer who spends every day on individual findings has no time to remove the classes that produce them. A good rule of thumb is that most of the engineer’s time should go to work that scales — rules, templates, policies, paved roads and coaching — and the remainder to individual cases that teach something new.

<a id="B_sec_competencies_and_career_2d0638c593"></a>

## Competencies and Career Paths

The role combines software engineering with security. Product security engineers should be able to read and write code in the organization’s main languages, understand build systems, pipelines and cloud platforms, and reason about vulnerabilities from the code up. They need security depth in common vulnerability classes, secure design, supply chain threats and the main standards and regulations. And they need the skills that make others act: explaining risk without jargon, writing guidance engineers will read, negotiating priorities and running a programme.

<a id="tbl-0-8"></a>



Table 0.8: Product security career levels

| Level | Typical scope | Distinguishing competencies |
|:---|:---|:---|
| Product security engineer | One or two product areas | Secure code review, threat modelling, scanner tuning, triage |
| Senior product security engineer | A product line or the platform | Designing rules, policies and paved roads; leading incident response for products |
| Staff or principal product security engineer | The delivery system as a whole | Programme strategy, supply chain and build integrity, regulatory readiness |
| Head of product security | Product security function | Organization, budget, metrics, executive reporting, PSIRT leadership |



People reach the role from two directions. Software engineers who have become security champions bring delivery credibility and need security depth; security specialists from testing or operations bring security depth and need delivery experience. Both paths work. Rotations between product security, platform engineering and delivery teams build the combination faster than training alone.

<a id="B_sec_anti_patterns_manuscrip_34f665b475"></a>

## Anti-Patterns

- **The finding forwarder.** The product security engineer runs scanners and forwards their output to teams without triage, deduplication or context. Teams learn to ignore security tickets. Own the signal quality of every check you introduce (Chapters <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a> and <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>).
- **The gatekeeper.** Every release waits for the product security engineer’s approval. The engineer becomes a bottleneck and approves without looking. Replace personal approval with risk-based classes and evidence gates (<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a>).
- **The tool collector.** A new tool is bought for every new concern, each with its own portal and backlog. Engineers face a dozen dashboards. Prefer fewer tools integrated into the engineers’ workflow (Chapters <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a> and <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a>).
- **The champion dumper.** Security work is delegated to champions without time, tooling or support. Champions leave and the network collapses. Protect champion time and give champions tools that save effort (<a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">Chapter 2</a>).
- **The pipeline blind spot.** Application code is scrutinized while pipelines, runners and their credentials are ignored. Attackers target the delivery system itself. Treat the delivery system as production (Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a> and <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a>).
- **The audit sprint.** Evidence is gathered in a rush before each audit with screenshots and narratives. Engineers dread audits and controls drift between them. Generate evidence continuously from the delivery system (<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>).

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Secure Software Delivery Foundations](../chapters/ch01-secure-software-delivery-foundations.md) →
