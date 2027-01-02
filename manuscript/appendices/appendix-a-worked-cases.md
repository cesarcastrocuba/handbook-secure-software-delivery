← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Templates](appendix-b-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Cases on the Reference Scenario

The chapters develop the reference retailer’s secure delivery one practice at a time, in the examples of each section and the worked example at the end of each chapter. This appendix assembles those steps into cases that cross chapters. A.1 describes the reference organization and its delivery system. A.2 summarizes the 23 worked examples. A.3 to <a href="#sec_a_8">A.8</a> follow six cases through several chapters: the checkout’s delivery system from baseline to target, one change from requirement to release, one vulnerability from advisory to verified fix, one image from base to runtime, one shipped product from report to advisory, and one audit from evidence to assessment. <a href="#sec_a_9">A.9</a> lists the canonical facts of the scenario, which every chapter keeps consistent.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the architecture trilogy. It sells through about 180 own stores, 40 more after the acquisition of a regional competitor, a web shop and a mobile app. Card data is tokenized at the payment provider. This book focuses on its online checkout and the platform that delivers it.

**Teams and systems.** Five stream-aligned teams — storefront, checkout, order, payments and customer accounts — and a platform team of eight engineers own about 40 repositories and some 60 deployable services and libraries. The back end uses a JVM language; the storefront and its back end for front end use TypeScript. Code is hosted on a cloud source control platform, pipelines run on hosted and self-hosted runners in the primary cloud, and services run on managed Kubernetes. The teams make about 120 production deployments a week; the checkout takes up to 1,500 orders per second in the annual sale.

**Products.** The retailer manufactures two products with digital elements under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>: own-brand smart kitchen scales, with about 180,000 lines of C firmware and a companion app, supported for six years; and a loyalty mobile app with about 1.8 million active installations, whose SDK is embedded by six partner apps.

**Security organization.** In the commerce product line of 140 engineers in 16 teams, four product security specialists, later five, work with 11 security champions who spend 10 percent of their time on security (<a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-programmes-worked-example">Section 2.6</a>). A virtual PSIRT handles product vulnerabilities (<a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services">Section 21.1</a>). A security architecture practice and a security operations centre, described in the sibling books, design the controls and detect attacks.

<a id="sec_a_2"></a>

## A.2 The Worked Examples at a Glance

<a id="tbl-a-1"></a>



Table A.1: The worked examples and their failure scenarios

| Chapter | Worked example | Decision taken | What went wrong |
|:---|:---|:---|:---|
| <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a> | Baseline of the checkout delivery system | Attack surface map with targeted checks; about 60 person-days | Credentials moved to a secrets manager but still long-lived |
| <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a> | From <span data-source="owasp-samm-2">SAMM</span> assessment to an 18-month plan | Risk-based targets for nine streams; SAMM 1.1 to <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec_1_8">1.8</a> | Accepted findings rose from 6 to 31 percent |
| <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a> | Security requirements for saved carts | Catalogue baseline plus abuse case session; 18 requirements, 11 abuse cases | Share token leaked through a marketing email tool |
| <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a> | Threat modelling a change, not a system | Change model on the living system model for SMS code sign-in | A rule enforced in an old client library was bypassed |
| <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a> | Removing a class of injection bugs | Typed query builder; 37 string-built SQL call sites to none | Suppression without expiry in a shared library |
| <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">6</a> | Reviewing the refund flow | Split change, staged review, four refund rules | “Buy three pay two” offer allowed about 300 euros over-refund |
| <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a> | Bringing 40 repositories under one baseline | One reusable scanning workflow; critical fixes 31 to 9 days | New repository created from an old template |
| <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a> | Testing the order API for broken object-level authorization | Authorization model with about 1,100 generated tests | Click-and-collect lookup ignored store scope |
| <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">9</a> | The annual pentest before the sale season | Core test in April plus change-driven tests and bounty | Untested buy-now-pay-later callback replay, 11 fraudulent orders |
| <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a> | Letting a coding agent open pull requests safely | Managed sandbox with its own identity and egress limits | Hidden changelog instruction, blocked by egress |
| <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a> | Mapping the checkout’s supply chain | Full map, risk-ranked; plan of about 0.8 million euros | Malicious test-reporting package on 12 laptops |
| <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">12</a> | A curated registry for the storefront | Internal registry, preferred packages, 3-day minimum age | Critical fix held 26 hours by the delay |
| <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> | Reaching <span data-source="slsa-spec">SLSA</span> Build Level 3 for the order service | Trusted reusable build template; L3 in four months | Copied verification policy matched the wrong repositories |
| <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> | Answering “are we affected?” in one hour | SBOMs and VEX; 23 images and 2 products found in 40 minutes | Reporting tool on VMs without SBOMs |
| <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> | Hardening the shared build platform | Federation, ephemeral runners, rulesets; about 110 person-days | Imported gift card repository outside the ruleset pattern |
| <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a> | Secure modules for the landing zone | Modules and plan checks; high findings 31 to 3 | Wildcard replication role in the storage module |
| <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">17</a> | From warn to enforce for 18 standards | 34 policies in four waves; all enforced by month ten | Encryption policy blocked a data team’s analytics service |
| <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a> | Rebuilding every image within 48 hours | Four approved bases and automated rebuild chain; 68 of 70 in 31 hours | Vendored library in a loyalty batch job escaped the chain |
| <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a> | Releasing a payment change under <span data-source="pci-dss-4-0-1">PCI DSS</span> | Risk-based release with evidence and staged flag | Staff test accounts left in production |
| <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> | A critical library flaw across 60 services | Graph-driven update with interim gateway rule; all fixed in six days | Internal library override kept seven services vulnerable |
| <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> | Disclosing a flaw in the retailer’s mobile app | Coordinated disclosure with partners, CVE and <span data-source="csaf-2-0">CSAF</span> | A partner’s security contact had left |
| <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> | PCI DSS requirement 6 evidence without manual screenshots | Evidence store and population queries; preparation 30 to 8 person-days | Default 90-day retention lost three months of scan logs |
| <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> | Two years of the programme in numbers | Scorecard with stories; about 1.4 million euros over two years | Acquired repositories never entered the scorecard |



<a id="sec_a_3"></a>

## A.3 The Delivery System From Baseline to Target

**Baseline.** The assessment of <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-foundations-worked-example">Section 1.6</a>, which took five weeks and about 60 person-days, found 14 long-lived cloud credentials in pipelines, three shared stateful self-hosted runners, workflow files editable by all engineers, branch protection on 27 of 40 repositories, no SBOMs or provenance, a dependency policy only on a wiki and a median of 31 days to fix critical dependency vulnerabilities. The plan for the first year cost about 0.6 million euros.

**Steps.**

<a id="tbl-a-2"></a>



Table A.2: Steps from baseline to target for the delivery system

| Step | Control | Chapter |
|:---|:---|:---|
| Protect source | Rulesets on all 40 repositories; workflow files owned by the platform team; 17 workflow injections fixed | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-threat-model">15.1</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| Remove long-lived secrets | Federation for pipelines; 14 credentials to none over two years; revocation drill in 50 minutes | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-identity">15.3</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-secrets-in-pipelines">15.5</a> |
| Isolate builds | Ephemeral and hosted runners replace shared ones; fetch and build phases separated | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-slsa-build-levels">13.2</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-runner-isolation">15.2</a> |
| Prove provenance | Trusted reusable build template; <span data-source="slsa-spec">SLSA</span> Build Level 3 for order, payments and checkout | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-provenance-attestations">13.3</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-worked-example">13.6</a> |
| Control dependencies | Internal registry, 3-day minimum release age, install scripts off by default | <a href="../chapters/ch12-dependency-management.md#sec-pinning-registries">12.2</a>, <a href="../chapters/ch12-dependency-management.md#sec-updating-at-speed">12.3</a> |
| Enforce at admission | Signature verification fails closed for tier 1; 34 policies enforced | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-admission-control">17.3</a>, <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-worked-example">17.6</a> |



**Result.** Two years later, deployment frequency held at about 120 a week while lead time from merge to production fell from three days to under four hours, and the median time to fix critical dependency vulnerabilities fell to 9 days (<a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-programme-worked-example">Section 23.6</a>).

<a id="sec_a_4"></a>

## A.4 One Change From Requirement to Release

**The change.** The payments team let returning customers pay with a stored card token, with step-up authentication for higher amounts (<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-worked-example">Section 19.6</a>).

**Steps.** The requirement catalogue generated the baseline requirements, as for saved carts in <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirements-worked-example">Section 3.6</a>; the threat model trigger questions of <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">Section 4.1</a> classified the change as triggered, and the model added abuse cases for token replay and step-up bypass with negative tests. The change was reviewed at the high-risk level of <a href="../chapters/ch06-secure-code-review.md#sec-risk-based-review">Section 6.2</a> by a reviewer with payments knowledge. Static and composition analysis ran in the reusable workflow of <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-worked-example">Section 7.6</a>, and the order API authorization tests of <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-testing-worked-example">Section 8.6</a> were extended to the new operations. The build produced signed provenance and an SBOM. The pipeline classified the release as high risk; the release record gathered the evidence and approvals; 11 dark deployments preceded a flag rollout to staff, 1, 10 and 100 percent, with canary analysis on authorization failures, challenge rates and declines.

**Result.** The feature reached all eligible customers in five weeks; the qualified security assessor later found no change management findings for checkout (Sections <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-worked-example">19.6</a> and <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-worked-example">22.6</a>).

<a id="sec_a_5"></a>

## A.5 One Vulnerability From Advisory to Verified Fix

**The vulnerability.** A critical remote code execution flaw in a JSON processing library for the JVM, with exploitation reported within hours and added to the KEV catalogue the next day (<a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-worked-example">Section 20.6</a>).

**Steps.** The SBOMs of <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms">Section 14.2</a> located the library in 60 components within 20 minutes. The <span data-source="cisa-ssvc">SSVC</span> tree of Section 20.2 classified 14 internet-facing services as Act. A gateway rule mitigated the known payload within three hours. The platform team updated the central platform file and released four internal libraries first, following the dependency graph of <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale">Section 20.4</a>; update tooling opened pull requests on all dependants, and tier 2 and 3 services deployed automatically through the progressive delivery of <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-progressive-delivery">Section 19.2</a>. Supplier advisories and VEX were collected from the 14 critical delivery suppliers of <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supplier-requirements">Section 11.5</a>.

**Result.** All internet-facing services were fixed within 30 hours and all 60 components within six days, with about 12 person-days of effort compared with an estimated 60 for the Log4Shell response in December 2021. Findings closed only on the SBOM of the deployed image, after an internal library override was found to have kept seven services vulnerable.

<a id="sec_a_6"></a>

## A.6 One Image From Base to Runtime

**The image.** A checkout service image built on the minimal JVM base (<a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">Section 18.1</a>).

**Steps.** The base is one of four approved images built on the trusted template at <span data-source="slsa-spec">SLSA</span> Build Level 3, rebuilt weekly and on critical upstream fixes. The service image is built in multiple stages on an ephemeral runner, signed, and published with an SBOM to the internal registry. Its manifest comes from the workload chart, with a restricted security context, resource limits, its own federated identity and a default deny network policy (<a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-workload-settings">Section 18.3</a>). Admission verifies the signature, provenance, approved base and an image age of at most 30 days (Sections <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-admission-control">17.3</a> and <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-cluster-guardrails">18.4</a>). At run time, a sensor watches for shells and writes to binaries, with an expected behaviour profile generated from the manifest and the threat model (<a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-runtime-handoff">Section 18.5</a>).

**Result.** Median production image age fell from 96 to 9 days, and the median number of operating system packages per image from 212 to 31 (Sections <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> and <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-worked-example">18.6</a>).

<a id="sec_a_7"></a>

## A.7 One Shipped Product From Report to Advisory

**The report.** A researcher reported through the bug bounty that the loyalty app accepted a deep link that could send the session token to an attacker, a flaw in the SDK used by six partner apps (<a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-worked-example">Section 21.6</a>).

**Steps.** The PSIRT acknowledged the report within its published two working days and triaged it within one; no exploitation was found, so CRA reporting was not triggered and the decision was recorded (<a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-cra-reporting">Section 21.4</a>). The fix validated deep link targets and bound tokens to the app instance; app and SDK were released on day 9. Partners were notified under embargo; the advisory, CVE record and <span data-source="csaf-2-0">CSAF</span> document were published on day 30, and the minimum supported app version was raised (<a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">Section 21.3</a>). A deep link abuse case and a static analysis rule followed (<a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-incident-handoff">Section 21.5</a>).

**Result.** 93 percent of active installations were on the fixed version within 30 days. One partner was reached only through its account manager, which led to annual verification of partner security contacts.

<a id="sec_a_8"></a>

## A.8 One Audit From Evidence to Assessment

**The audit.** The <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment of requirement 6 for checkout, covering a year of continuous delivery (<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-worked-example">Section 22.6</a>).

**Steps.** The 42 controls of the common control set were mapped to the sub-requirements in scope (<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-control-mapping">Section 22.1</a>). Release records linked each deployment to its reviews, scans, signatures and test leftover checks (<a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">Section 19.1</a>). The evidence store held records in write-once storage for 13 months, and 18 daily control queries tested the controls over complete populations (<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-pipeline-evidence">Section 22.3</a>). Internal audit agreed the queries before the assessment period, and a reconciliation found 12 deployments from a batch scheduler outside the GitOps path (<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-auditing-cd">Section 22.5</a>).

**Result.** Preparation took about 8 person-days instead of 30; the assessor sampled 25 changes from the release records and raised no findings on requirement 6.

<a id="sec_a_9"></a>

## A.9 Canonical Facts of the Scenario

<a id="tbl-a-3"></a>



Table A.3: Canonical facts of the reference scenario

| Fact | Value | Section |
|:---|:---|:---|
| Checkout teams | Five stream-aligned teams and a platform team of eight | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-sdlc-to-delivery">1.1</a> |
| Repositories and deployables | About 40 repositories; some 60 services and libraries | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-sdlc-to-delivery">1.1</a> |
| Production deployments | About 120 a week | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-sdlc-to-delivery">1.1</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">19.1</a> |
| Peak load | 1,500 orders per second in the annual sale | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-sdlc-to-delivery">1.1</a> |
| Engineers with write access | 46 | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-delivery-attack-surface">1.2</a> |
| Commerce product line | 140 engineers in 16 teams; 4 then 5 product security specialists; 11 champions | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-programmes-worked-example">2.6</a> |
| <span data-source="nist-2022-secure-software-development">SSDF</span> coverage at start | 14 of 19 practices | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-ssdf">2.1</a> |
| Requirement catalogue | 64 requirements, 41 met by the platform | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirement-sources">3.1</a> |
| Threat model triggers | Five trigger questions; 87 percent of triggered changes with a model | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a>, <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-scaling-threat-modelling">4.5</a> |
| Firmware | About 180,000 lines of C; Rust for new components; six-year support period | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirements-worked-example">3.6</a>, <a href="../chapters/ch05-secure-coding-practices.md#sec-memory-safety">5.2</a> |
| Static analysis | 24 custom rules; about 2,300 dependency alerts to 96 reachable or known exploited | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-engines">7.1</a>, <a href="../chapters/ch07-static-and-composition-analysis.md#sec-composition-analysis">7.2</a> |
| API inventory | 412 operations, 37 found only in traffic | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-api-security-testing">8.3</a> |
| Bug bounty | 1,140 reports, 92 valid, about 85,000 euros a year | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a> |
| External testing | About 210,000 euros a year | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-worked-example">9.6</a> |
| AI-labelled changes | About 18 percent of merged changes | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-provenance">10.4</a> |
| Supply chain map | 2,860 packages, 64 pipeline actions, 9 base images, 23 runner tools | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-assessing-supply-chain-risk">11.4</a> |
| Critical delivery suppliers | 14, with SSDF attestation, SBOMs and 5-day critical notice | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supplier-requirements">11.5</a> |
| Storefront dependencies | 187 direct; tree about 1,640 to 1,190 packages | <a href="../chapters/ch12-dependency-management.md#sec-selecting-open-source">12.1</a>, <a href="../chapters/ch12-dependency-management.md#sec-dependency-worked-example">12.6</a> |
| Malicious versions blocked | 37 in the first year of the internal registry | <a href="../chapters/ch12-dependency-management.md#sec-dependency-worked-example">12.6</a> |
| Provenance | <span data-source="slsa-spec">SLSA</span> Build Level 3 for order, payments, checkout, base images and firmware | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-worked-example">13.6</a> |
| SBOM coverage | All checkout production images; 91 percent of all production | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms">14.2</a> |
| Non-human identities | 61, of which 19 removed | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-identity">15.3</a> |
| IaC findings | 212 misconfigurations, 31 high, reduced to 3 high | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-threats">16.1</a>, <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-worked-example">16.6</a> |
| Policies | 34 policies from 18 of 31 standards; 23 active exceptions | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-worked-example">17.6</a> |
| Base images | 9 to 4 approved bases | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> |
| Release classes | 82 percent standard, 15 percent normal, 3 percent high risk | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">19.1</a> |
| Remediation targets | Act: 48 hours to mitigate, 7 days to fix; Attend: 30 days | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a> |
| Product reports | 37 in the first PSIRT year, 9 valid, 3 advisories | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services">21.1</a> |
| Common control set | 42 delivery controls | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-control-mapping">22.1</a> |
| Programme cost | About 0.6 and 0.8 million euros in successive years; about 1.4 million over two years | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-foundations-worked-example">1.6</a>, <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-worked-example">11.6</a>, <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-programme-worked-example">23.6</a> |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Templates](appendix-b-templates.md) →
