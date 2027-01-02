← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

The glossary is **<a href="#tbl-h-1">Table H.1</a>**. Terms are listed alphabetically; the last column points to the section that defines or discusses each term. Terms that belong to the enterprise, solution or system level are defined in the glossaries of the *Enterprise Architecture Handbook* (<a href="#sec_app_h">Appendix H</a>), the *Solutions Architecture Handbook* (Appendix K) and the *Software Architecture Handbook*. Terms of security architecture and security operations are defined in the sibling security books.

Where a framework, standard or specification is named, the definition gives its role in this book, not a full summary; the edition used is listed in <a href="appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> and the References.

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Glossary of terms and acronyms

| Term | Meaning | Defined in |
|:---|:---|:---|
| Abuse case | A description of how a feature can be misused for gain or harm, used to derive limits, controls and negative tests. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_3_1">3.3.1</a> |
| Acceptance criterion (security) | A testable condition in the Definition of Done that shows a security requirement is met. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_4_1">3.4.1</a> |
| Admission control | Policy evaluated when a workload is created in a cluster, rejecting images or settings that break the standard. | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec_17_3_1">17.3.1</a> |
| Advisory (security) | A public notice describing a vulnerability, affected and fixed versions, impact and actions for users. | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_3_1">21.3.1</a> |
| Coding agent | An AI system that plans and makes changes to code with some autonomy, such as opening pull requests. | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_1_1">10.1.1</a> |
| API inventory | The list of all API operations a service exposes, compared with specifications and observed traffic. | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec_8_3_1">8.3.1</a> |
| ASVS | OWASP Application Security Verification Standard: verification requirements for web applications and APIs. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_1_4">3.1.4</a> |
| Attack tree | A model that decomposes an attacker’s goal into alternative and combined steps. | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec_4_2_2">4.2.2</a> |
| Attestation (artefact) | A signed statement about a software artefact, such as its provenance, SBOM or test results. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_3_1">13.3.1</a> |
| Attestation (practice) | A formal statement by a producer that its development practices meet defined requirements. | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_4_1">22.4.1</a> |
| Authorization test model | A model of roles, operations and ownership from which tests call each operation as each role. | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec_8_5_1">8.5.1</a> |
| Base image | The image from which application images are built, providing operating system libraries and runtimes. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_1_5">18.1.5</a> |
| Baseline (findings) | The set of existing findings recorded when a check is introduced, so that only new findings block changes. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_4_2">7.4.2</a> |
| BOLA | Broken object-level authorization: an API returns or changes objects the caller does not own. | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec_8_5_2">8.5.2</a> |
| Branch protection | Rules on a source control branch, such as required reviews and checks, that prevent unreviewed changes. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_4_1">15.4.1</a> |
| Break-glass | An audited emergency path that bypasses a normal control for a limited time. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_5_3">7.5.3</a> |
| BSIMM | Building Security In Maturity Model: a descriptive model of software security activities observed across organizations. | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec_2_3_1">2.3.1</a> |
| Bug bounty | A programme that rewards external researchers for reporting valid vulnerabilities within a defined scope. | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec_9_3_2">9.3.2</a> |
| Build cache | Stored intermediate results reused between builds; a target for poisoning if shared across trust zones. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_1_4">13.1.4</a> |
| Canary release | A release that exposes a new version to a small share of traffic first, with automated analysis before widening. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_2_1">19.2.1</a> |
| Change advisory board (CAB) | A group that reviews and approves planned production changes, usually in a regular meeting. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_1_1">19.1.1</a> |
| Change type | A category of change, such as authentication or payments, that determines review questions and depth. | <a href="../chapters/ch06-secure-code-review.md#sec_6_1_2">6.1.2</a> |
| CNA | CVE numbering authority: an organization authorized to assign CVE identifiers within its scope. | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_3_2">21.3.2</a> |
| Code owners | A file that names the people or teams whose review is required for changes to given paths. | <a href="../chapters/ch06-secure-code-review.md#sec_6_2_2">6.2.2</a> |
| Common control set | One list of the organization’s delivery controls, each mapped to all external requirements it satisfies. | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_1_2">22.1.2</a> |
| Composition analysis | Software composition analysis (SCA): identifying components in software and matching them with vulnerabilities and licences. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_2_1">7.2.1</a> |
| Continuous control monitoring | Automated testing of controls over complete populations on an ongoing basis. | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_3_4">22.3.4</a> |
| Coordinated vulnerability disclosure (CVD) | A process in which reporter and vendor agree that details are published once a fix is available. | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_2_1">21.2.1</a> |
| CRA | Cyber Resilience Act: the EU regulation setting cybersecurity requirements for products with digital elements. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_5_1">3.5.1</a> |
| CSAF | Common Security Advisory Framework: an OASIS standard for machine-readable advisories and VEX. | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_3_3">21.3.3</a> |
| CVE | Common Vulnerabilities and Exposures: the list of identifiers for publicly disclosed vulnerabilities. | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_3_2">21.3.2</a> |
| CVSS | Common Vulnerability Scoring System: the FIRST standard for rating the technical severity of vulnerabilities. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_2_1">20.2.1</a> |
| CWE | Common Weakness Enumeration: the MITRE taxonomy of software and hardware weakness types. | <a href="../chapters/ch05-secure-coding-practices.md#sec_5_1_1">5.1.1</a> |
| CycloneDX | An SBOM and transparency specification, standardized as ECMA-424, also covering VEX and ML-BOM. | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec_14_1_3">14.1.3</a> |
| Decision record | A short document recording a decision, its context, the options considered and its consequences. | <a href="appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> |
| Definition of done | The shared criteria a backlog item must meet before it counts as complete, including security criteria. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_2_2">3.2.2</a> |
| Dependency confusion | An attack in which a public package with an internal package’s name is installed instead of the internal one. | <a href="../chapters/ch12-dependency-management.md#sec_12_4_1">12.4.1</a> |
| Deployment context | Information about a running workload — owner, version, provenance, change — that responders need. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_5_3">18.5.3</a> |
| Developer experience | How engineers perceive and are affected by their tools and processes, including security controls. | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec_23_2_2">23.2.2</a> |
| Distroless image | A minimal image without package manager, shell or general-purpose utilities. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_1_2">18.1.2</a> |
| Drift | A difference between infrastructure as defined in code and as it actually exists. | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec_16_3_1">16.3.1</a> |
| Dynamic testing (DAST) | Testing a running application from outside by sending requests and analysing responses. | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec_8_1_1">8.1.1</a> |
| Embargo | The agreed period during which vulnerability details are kept confidential until disclosure. | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_2_5">21.2.5</a> |
| Ephemeral environment | A short-lived, automated environment created for a change or test run and destroyed afterwards. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_5_5">19.5.5</a> |
| Ephemeral runner | A build runner created for a single job and destroyed afterwards, so no state survives between jobs. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_2_2">15.2.2</a> |
| EPSS | Exploit Prediction Scoring System: FIRST’s estimate of the probability that a vulnerability will be exploited. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_2_2">20.2.2</a> |
| Escape | A vulnerability found late, in production or by external parties, that an earlier control should have caught. | <a href="../chapters/ch06-secure-code-review.md#sec_6_5_2">6.5.2</a> |
| EUVD | European Vulnerability Database: ENISA’s database of vulnerabilities, set up under NIS2. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_2_2">7.2.2</a> |
| Evidence store | The system that collects delivery records into tamper-evident, retained, queryable storage for assurance. | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_3_2">22.3.2</a> |
| Exception as code | A policy or risk exception stored as structured data in a repository, with owner, scope and expiry. | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec_17_4_2">17.4.2</a> |
| Evaluation suite | A set of scored test prompts, including attacks, run against an AI feature whenever its model, prompt, sources or tools change. | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec_8_3_4">8.3.4</a> |
| Excessive agency | Giving an AI agent more permissions, tools or autonomy than its task needs. | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_1_4">10.1.4</a> |
| Expected behaviour profile | A description of what a workload normally does at run time, used by runtime sensors. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_5_2">18.5.2</a> |
| Fail closed | A design in which an error or missing decision results in denial rather than access. | <a href="../chapters/ch05-secure-coding-practices.md#sec_5_4_1">5.4.1</a> |
| False positive | A reported finding that is not a real vulnerability in the context where it was found. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_4_3">7.4.3</a> |
| Feature flag | A run-time switch that enables or disables functionality for all or selected users. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_2_4">19.2.4</a> |
| Federation (workload identity) | Exchanging a short-lived token issued to a job or workload for cloud credentials, replacing stored keys. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_3_1">15.3.1</a> |
| Findings store | The single system holding all vulnerability findings with a common schema, owners and history. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_1_2">20.1.2</a> |
| Fuzzing | Testing by feeding large numbers of generated, often malformed inputs to find crashes and unexpected behaviour. | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec_8_4_1">8.4.1</a> |
| Gate | A check that blocks a change from progressing until a condition is met. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_5_1">7.5.1</a> |
| GitOps | A deployment model in which an in-cluster agent applies the desired state from a version-controlled repository. | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec_16_3_5">16.3.5</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_4_2">18.4.2</a> |
| Golden path | See paved road. | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec_16_4_2">16.4.2</a> |
| Guardrail | A control that keeps teams within safe limits while letting them move fast, often automated. | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec_17_2_1">17.2.1</a> |
| Hermetic build | A build whose inputs are all declared and fetched before the build, which then runs without network access. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_1_2">13.1.2</a> |
| Hook | A command that runs automatically at a fixed point of an agent’s work. | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_3_6">10.3.6</a> |
| Infrastructure as code | Defining infrastructure in declarative, version-controlled files applied by tools. | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec_16_1_1">16.1.1</a> |
| in-toto | A framework and format for signed attestations about the steps and artefacts of a software supply chain. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_3_2">13.3.2</a> |
| Install script | Code that a package manager runs when installing a package; a common vector for malicious packages. | <a href="../chapters/ch12-dependency-management.md#sec_12_4_3">12.4.3</a> |
| Interactive testing (IAST) | Testing with instrumentation inside the running application that observes data flows during tests. | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec_8_2_1">8.2.1</a> |
| Internal registry | An organization-controlled package or image registry that proxies, caches and filters external sources. | <a href="../chapters/ch12-dependency-management.md#sec_12_2_3">12.2.3</a> |
| KEV | Known Exploited Vulnerabilities catalogue: CISA’s list of vulnerabilities with evidence of exploitation. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_2_2">20.2.2</a> |
| Keyless signing | Signing with short-lived certificates bound to a workload identity, recorded in a transparency log. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_4_3">13.4.3</a> |
| Least privilege | Granting an identity only the permissions its task requires. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_3_3">15.3.3</a> |
| Living threat model | A threat model kept with the code and updated with each triggered change. | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec_4_1_4">4.1.4</a> |
| Lock file | A file recording the exact resolved versions and hashes of all dependencies. | <a href="../chapters/ch12-dependency-management.md#sec_12_2_2">12.2.2</a> |
| Memory safety | Protection against classes of bugs such as buffer overflows and use-after-free. | <a href="../chapters/ch05-secure-coding-practices.md#sec_5_2_1">5.2.1</a> |
| Minimum release age | A delay before newly published package versions may be installed, giving time to detect malicious releases. | <a href="../chapters/ch12-dependency-management.md#sec_12_3_3">12.3.3</a> |
| Mitigation (vulnerability) | A measure that reduces the likelihood or impact of exploitation without removing the vulnerability. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_3_2">20.3.2</a> |
| ML-BOM | Machine learning bill of materials: an inventory of models, datasets and their provenance. | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_5_4">10.5.4</a> |
| Multi-stage build | A container build that compiles in one stage and copies only results into a minimal final stage. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_1_3">18.1.3</a> |
| Network policy | A declaration of which pods may connect to which destinations in a cluster. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_3_4">18.3.4</a> |
| Non-human identity (NHI) | An identity used by software, such as a pipeline, workload, bot or agent. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_3_5">15.3.5</a> |
| OpenVEX | A lightweight format for VEX statements. | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec_14_3_2">14.3.2</a> |
| Patch gap | The time between the publication of a fix and its installation, during which the fix shows attackers where the flaw is. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_3_6">20.3.6</a> |
| Paved road | A supported, opinionated path for a common engineering task that includes security controls by default. | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec_1_4_4">1.4.4</a>, <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec_23_3_1">23.3.1</a> |
| Penetration test | A time-boxed attempt by skilled testers to find and exploit weaknesses within agreed rules. | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec_9_1_1">9.1.1</a> |
| Pipeline | An automated sequence of jobs that builds, tests and deploys software. | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec_1_2_1">1.2.1</a> |
| Plan-based check | A policy check run against the planned changes of an infrastructure tool before they are applied. | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec_16_2_2">16.2.2</a> |
| Pod Security Admission | The Kubernetes mechanism that enforces the Pod Security Standards per namespace. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_3_1">18.3.1</a> |
| Pod Security Standards | Kubernetes profiles — privileged, baseline and restricted — for workload security settings. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_3_1">18.3.1</a> |
| Policy as code | Expressing rules as code that engines evaluate automatically, with tests and versioning. | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec_17_1_1">17.1.1</a> |
| Policy engine | A component that evaluates policies against inputs and returns decisions. | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec_17_1_1">17.1.1</a> |
| Product liability | No-fault liability of a manufacturer for damage caused by a defective product, which under Directive (EU) 2024/2853 includes software. | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_2_6">22.2.6</a> |
| Product with digital elements | Under the CRA, a software or hardware product and its remote data processing solutions. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_5_1">3.5.1</a> |
| Progressive delivery | Releasing a change gradually to increasing shares of users or traffic. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_2_1">19.2.1</a> |
| Prompt injection | Instructions hidden in content an AI system processes that cause it to act against its user’s intent. | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_1_3">10.1.3</a> |
| Provenance | A record of how an artefact was built: source, builder, inputs and process. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_3_1">13.3.1</a> |
| PSIRT | Product security incident response team: the function that handles vulnerabilities in shipped products. | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_1_1">21.1.1</a> |
| Reachability analysis | Determining whether application code can call a vulnerable function in a dependency. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_2_3">7.2.3</a> |
| Rebuild chain | Pipeline logic that rebuilds, tests and redeploys dependent images when a base changes. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_2_4">18.2.4</a> |
| Release record | A generated record listing a release’s change, class, evidence and approvals. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_1_3">19.1.3</a> |
| Remediation target | The maximum time allowed to fix or mitigate a finding of a given class. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_3_1">20.3.1</a> |
| Reproducible build | A build that produces bit-for-bit identical output from the same inputs, allowing independent verification. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_1_3">13.1.3</a> |
| Risk acceptance | A documented decision by an accountable person to leave a known risk untreated for a defined period. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_3_3">20.3.3</a> |
| Risk classification (change) | Assigning a change to a class from what it touches, so that review matches risk. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_1_2">19.1.2</a> |
| Ruleset | A source control configuration applying protections to many repositories and branches by pattern. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_4_1">15.4.1</a> |
| Runner | The machine or container that executes pipeline jobs. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_2_1">15.2.1</a> |
| Runtime sensor | A component observing process, file and network behaviour of workloads to detect attacks. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_5_1">18.5.1</a> |
| S2C2F | Secure Supply Chain Consumption Framework: an OpenSSF maturity framework for consuming open source. | <a href="../chapters/ch11-software-supply-chain-threats.md#sec_11_3_4">11.3.4</a> |
| SAMM | OWASP Software Assurance Maturity Model: a prescriptive maturity model for software security. | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec_2_2_1">2.2.1</a> |
| SARIF | Static Analysis Results Interchange Format: an OASIS format for analysis results. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_1_4">7.1.4</a> |
| SBOM | Software bill of materials: a formal inventory of the components of a piece of software. | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec_14_1_1">14.1.1</a> |
| Secrets scanning | Detecting credentials and keys in code, history, logs and artefacts. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_3_3">7.3.3</a> |
| Security champion | An engineer in a delivery team who spends part of their time on security. | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec_2_5_1">2.5.1</a> |
| Security chaos engineering | Controlled experiments that introduce security failures to verify controls and responses. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_4_1">19.4.1</a> |
| Security context | Pod and container settings controlling user, privileges, capabilities and file system. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_3_1">18.3.1</a> |
| Security signal | A runtime measure indicating whether a change has weakened security, used in canary analysis. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_2_2">19.2.2</a> |
| Segregation of duties | Ensuring no single person can make and release a change without independent review. | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_5_2">22.5.2</a> |
| Self-spreading package | A malicious package that steals publishing rights and uses them to publish infected versions of other packages. | <a href="../chapters/ch12-dependency-management.md#sec_12_4_6">12.4.6</a> |
| Shift left | Moving security activities earlier in delivery, where feedback is cheaper. | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec_1_3_1">1.3.1</a> |
| Signature verification | Checking that an artefact was signed by a trusted identity before using it. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_5_1">13.5.1</a> |
| Skill | A package of instructions, often with scripts, that an agent loads for a task. | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_3_6">10.3.6</a> |
| SLSA | Supply-chain Levels for Software Artifacts: an OpenSSF framework of levels for build and source integrity. | <a href="../chapters/ch11-software-supply-chain-threats.md#sec_11_3_1">11.3.1</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-slsa-build-levels">13.2</a> |
| SPDX | Software Package Data Exchange: an SBOM specification, standardized as ISO/IEC 5962. | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec_14_1_2">14.1.2</a> |
| SSDF | Secure Software Development Framework: NIST SP 800-218, a set of outcome-based secure development practices. | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec_2_1_1">2.1.1</a> |
| SSVC | Stakeholder-Specific Vulnerability Categorization: a decision-tree model mapping vulnerability context to actions. | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_2_4">20.2.4</a> |
| Static analysis (SAST) | Analysing source or compiled code without running it to find weaknesses. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_1_1">7.1.1</a> |
| STRIDE | Threat categories: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec_4_2_1">4.2.1</a> |
| Supply chain attack | An attack that compromises software through its sources, dependencies, build or distribution. | <a href="../chapters/ch11-software-supply-chain-threats.md#sec_11_1_1">11.1.1</a> |
| Support period | The time during which a manufacturer must handle vulnerabilities and provide security updates. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_5_5">3.5.5</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_4_5">21.4.5</a> |
| Synthetic data | Generated test data that respects schemas and rules without containing real personal data. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_5_3">19.5.3</a> |
| Technical documentation (CRA) | Documents showing how a product meets the CRA essential requirements, kept for authorities. | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_2_3">22.2.3</a> |
| Threat model | A structured analysis of what can go wrong with a system or change and what to do about it. | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec_4_1_1">4.1.1</a> |
| Tier (service) | A classification of services by business criticality that sets the depth of controls. | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec_3_2_4">3.2.4</a> |
| Transparency log | An append-only public or private log of signatures or certificates that can be audited. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec_13_4_4">13.4.4</a> |
| Triage | The initial assessment of a finding to confirm validity, applicability and class. | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_4_1">7.4.1</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_1_5">20.1.5</a> |
| Trigger question | A question whose yes answer means a change needs a threat model. | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec_4_1_3">4.1.3</a> |
| Trust policy | The conditions under which a cloud role accepts a federated token, such as repository and branch. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_3_2">15.3.2</a> |
| Trusted build template | A reusable, platform-owned pipeline definition that builds, signs and attests artefacts. | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-worked-example">13.6</a> |
| Typosquatting | Publishing packages with names similar to popular ones to trick users into installing them. | <a href="../chapters/ch12-dependency-management.md#sec_12_4_2">12.4.2</a> |
| VEX | Vulnerability Exploitability eXchange: statements saying whether a product is affected by a vulnerability. | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec_14_3_1">14.3.1</a> |
| Virtual patch | A runtime rule that blocks exploitation of a vulnerability until the code is fixed. | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec_19_3_1">19.3.1</a> |
| Vulnerability disclosure policy | A public statement of how an organization receives and handles vulnerability reports. | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec_9_3_1">9.3.1</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec_21_2_1">21.2.1</a> |
| Workflow injection | Untrusted input interpolated into pipeline scripts, letting an attacker run commands in the pipeline. | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec_15_4_4">15.4.4</a> |
| Workload identity | An identity bound to a running workload, used to call APIs and cloud services without stored keys. | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec_18_3_3">18.3.3</a> |



<!-- /library -->

---

← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
