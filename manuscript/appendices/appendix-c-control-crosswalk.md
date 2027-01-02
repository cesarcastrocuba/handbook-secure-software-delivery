← [Appendix B — Templates](appendix-b-templates.md) · [Contents](../../README.md) · [Appendix D — Secure Delivery Checklists](appendix-d-secure-delivery-checklists.md) →

<a id="sec_app_c"></a>

# Appendix C — Control Crosswalk

This appendix maps the practices of the handbook to five frameworks that delivery organizations are most often asked to show: the NIST <span data-source="nist-2022-secure-software-development">Secure Software Development Framework</span> (SSDF), <span data-source="owasp-samm-2">OWASP SAMM</span>, the <span data-source="slsa-spec">SLSA</span> build track, OWASP <span data-source="owasp-2025-application-security-verification">ASVS</span> and the essential requirements of the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>. It is meant to help a product security engineer answer “where does the handbook cover this requirement?” and an auditor answer “which practice implements it?”. It is a starting point for the organization’s own common control set (<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-control-mapping">Section 22.1</a>), not a replacement for it: each organization maps its own controls, with its own evidence, to the editions that apply to it.

**Reading the tables.** Each row names the framework element in the maintainer’s words, abbreviated where necessary, and the chapters and sections of this handbook that treat it in depth. Where a framework element is only partly a delivery concern, the table says which sibling book covers the rest. Tables have at most five columns so that they print legibly.

<a id="sec_c_1"></a>

## C.1 NIST SSDF Version 1.1

The SSDF (<span data-source="nist-2022-secure-software-development">NIST SP 800-218</span>) groups 19 practices in four groups: prepare the organization (PO), protect the software (PS), produce well-secured software (PW) and respond to vulnerabilities (RV).

<a id="tbl-c-1"></a>



Table C.1: SSDF practices and the chapters that implement them

| Practice | Short name | Main chapters | Key sections |
|:---|:---|:---|:---|
| PO.1 | Define security requirements for software development | 2, 3 | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-ssdf">2.1</a>, <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirement-sources">3.1</a>, <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirements-backlog">3.2</a> |
| PO.2 | Implement roles and responsibilities | 2 | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-owasp-samm">2.2</a>, <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-bsimm">2.3</a> |
| PO.3 | Implement supporting toolchains | 7, 15 | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-worked-example">7.6</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-identity">15.3</a> |
| PO.4 | Define and use criteria for software security checks | 7, 17, 19 | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-gates-delivery">7.5</a>, <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-testing-releasing-policies">17.5</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-gates">19.1</a> |
| PO.5 | Implement and maintain secure environments for software development | 10, 15 | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-guardrails">10.2</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-runner-isolation">15.2</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| PS.1 | Protect all forms of code from unauthorized access and tampering | 15 | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-protecting-source-control">15.4</a> |
| PS.2 | Provide a mechanism for verifying software release integrity | 13 | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-provenance-attestations">13.3</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a> |
| PS.3 | Archive and protect each software release | 13, 14, 22 | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms">14.2</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-pipeline-evidence">22.3</a> |
| PW.1 | Design software to meet security requirements and mitigate security risks | 3, 4 | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-abuse-misuse-cases">3.3</a>, <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a> |
| PW.2 | Review the software design to verify compliance with requirements and risk information | 4, 6 | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-techniques">4.2</a>, <a href="../chapters/ch06-secure-code-review.md#sec-risk-based-review">6.2</a> |
| PW.4 | Reuse existing, well-secured software | 11, 12 | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supplier-requirements">11.5</a>, <a href="../chapters/ch12-dependency-management.md#sec-selecting-open-source">12.1</a> |
| PW.5 | Create source code by adhering to secure coding practices | 5, 10 | <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-framework-defaults">5.3</a>, <a href="../chapters/ch05-secure-coding-practices.md#sec-coding-standards">5.5</a>, <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-guardrails">10.2</a> |
| PW.6 | Configure the compilation, interpreter and build processes to improve executable security | 5, 13 | <a href="../chapters/ch05-secure-coding-practices.md#sec-memory-safety">5.2</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-hermetic-reproducible">13.1</a> |
| PW.7 | Review and/or analyze human-readable code | 6, 7 | <a href="../chapters/ch06-secure-code-review.md#sec-review-goals-checklists">6.1</a>, <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-engines">7.1</a> |
| PW.8 | Test executable code | 8, 9 | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dast-pipelines">8.1</a>, <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-api-security-testing">8.3</a>, <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-testing-methodologies">9.2</a> |
| PW.9 | Configure software to have secure settings by default | 16, 18, 19 | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-secure-modules">16.4</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-workload-settings">18.3</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-config-environments">19.5</a> |
| RV.1 | Identify and confirm vulnerabilities on an ongoing basis | 9, 14, 20 | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-consuming-supplier-sboms">14.4</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-intake">20.1</a> |
| RV.2 | Assess, prioritize and remediate vulnerabilities | 20 | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-prioritization">20.2</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale">20.4</a> |
| RV.3 | Analyze vulnerabilities to identify their root causes | 9, 20, 21 | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-findings-to-fixes">9.4</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-intake">20.1</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-incident-handoff">21.5</a> |



<a id="sec_c_2"></a>

## C.2 OWASP SAMM Version 2

<span data-source="owasp-samm-2">SAMM</span> organizes 15 security practices in five business functions, each with maturity levels from 1 to 3. The retailer assessed itself against SAMM in <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-programmes-worked-example">Section 2.6</a>.

<a id="tbl-c-2"></a>



Table C.2: SAMM practices and the chapters that implement them

| Business function | Practice | Main chapters | Notes |
|:---|:---|:---|:---|
| Governance | Strategy and Metrics | 2, 23 | Programme targets and scorecard |
| Governance | Policy and Compliance | 17, 22 | Policies as code; evidence and attestations |
| Governance | Education and Guidance | 2, 5 | Champions, standards and training |
| Design | Threat Assessment | 4, 11 | Threat models per change; supply chain map |
| Design | Security Requirements | 3, 11 | Requirement catalogue; supplier requirements |
| Design | Security Architecture | 4, 5 | Secure defaults and frameworks; depth in the *Security Architecture Handbook* |
| Implementation | Secure Build | 12, 13, 15 | Dependencies, provenance, pipelines |
| Implementation | Secure Deployment | 16, 18, 19 | IaC, containers, releases, secrets |
| Implementation | Defect Management | 20 | Findings store, prioritization, targets |
| Verification | Architecture Assessment | 4, 6 | Design review in delivery |
| Verification | Requirements-driven Testing | 3, 8 | Abuse case and authorization tests |
| Verification | Security Testing | 7, 8, 9 | Static, dynamic, API and penetration testing |
| Operations | Incident Management | 21 | Product incidents; operational depth in the *Detection and Incident Response Handbook* |
| Operations | Environment Management | 16, 18 | Configuration hardening and patching |
| Operations | Operational Management | 19, 20 | Data protection in test, retirement of services |



<a id="sec_c_3"></a>

## C.3 SLSA Version 1.2 Build Track

The <span data-source="slsa-spec">SLSA</span> build track defines levels of assurance that an artefact was built as claimed. <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a> describes the levels and the retailer’s path to Build Level 3.

<a id="tbl-c-3"></a>



Table C.3: SLSA build levels and the chapters that implement them

| Level | Requirement in summary | Main chapters | Retailer status |
|:---|:---|:---|:---|
| Build L0 | No guarantees | 1, 11 | Most repositories at baseline |
| Build L1 | Provenance exists, describing how the artefact was built | 13 | All checkout services after the trusted template |
| Build L2 | Hosted build platform; provenance signed by the platform | 13, 15 | All checkout services within six months |
| Build L3 | Hardened build platform; runs isolated; signing material not accessible to user-defined steps | 13, 15 | Order, payments, checkout, base images, firmware |



<a id="sec_c_4"></a>

## C.4 OWASP ASVS Version 5.0

<span data-source="owasp-2025-application-security-verification">ASVS</span> 5.0 groups verification requirements in 17 chapters. The handbook treats requirements as delivery inputs in <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">Chapter 3</a>, and their verification in Chapters <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">6</a> to 9; the design of the controls behind them is covered in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch05-security-requirements-and-control-design.md#sec-security-requirements-controls).

<a id="tbl-c-4"></a>



Table C.4: ASVS chapters and the chapters that verify them

| ASVS chapter | Topic | Main chapters | Verified mainly by |
|:---|:---|:---|:---|
| V1 | Encoding and Sanitization | 5 | Static analysis, review |
| V2 | Validation and Business Logic | 3, 6 | Abuse case tests, review |
| V3 | Web Frontend Security | 5, 19 | Dynamic testing, content security policy checks |
| V4 | API and Web Service | 8 | API testing, schema checks |
| V5 | File Handling | 5, 8 | Dynamic testing, review |
| V6 | Authentication | 3, 4 | Penetration testing, review |
| V7 | Session Management | 3, 8 | Dynamic testing |
| V8 | Authorization | 3, 8 | Authorization model tests |
| V9 | Self-contained Tokens | 5, 8 | Review, API testing |
| V10 | OAuth and OIDC | 5, 8 | Review, penetration testing |
| V11 | Cryptography | 5, 7 | Static analysis rules, review |
| V12 | Secure Communication | 16, 18 | IaC and admission policies |
| V13 | Configuration | 16, 19 | Policy checks, configuration as code |
| V14 | Data Protection | 3, 19 | Review, test data controls |
| V15 | Secure Coding and Architecture | 5, 12 | Static and composition analysis |
| V16 | Security Logging and Error Handling | 5, 19 | Review, runtime telemetry checks |
| V17 | WebRTC | 5 | Review where used |



<a id="sec_c_5"></a>

## C.5 Cyber Resilience Act, Annex I

Annex I sets the essential cybersecurity requirements for products with digital elements: Part I for the properties of the product and Part II for the manufacturer’s vulnerability handling. <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-cra-conformity">Section 22.2</a> describes conformity; the table abbreviates each requirement.

<a id="tbl-c-5"></a>



Table C.5: CRA Annex I requirements and the chapters that implement them

| Requirement | Summary | Main chapters | Key sections |
|:---|:---|:---|:---|
| I(1) | Appropriate level of cybersecurity based on the risks | 3, 4 | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-cra-essential-requirements">3.5</a>, <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-lightweight-threat-modelling">4.1</a> |
| I(2)(a) | Made available without known exploitable vulnerabilities | 20, 22 | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-prioritization">20.2</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-cra-conformity">22.2</a> |
| I(2)(b) | Secure by default configuration | 16, 18 | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-secure-modules">16.4</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-workload-settings">18.3</a> |
| I(2)(c) | Vulnerabilities addressed through security updates | 20, 21 | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale">20.4</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| I(2)(d) | Protection from unauthorized access | 3, 8 | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-abuse-misuse-cases">3.3</a>, <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-testing-authn-authz">8.5</a> |
| I(2)(e)–(f) | Confidentiality and integrity of data and functions | 3, 13 | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-abuse-misuse-cases">3.3</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a> |
| I(2)(g) | Data minimization | 3, 19 | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-requirements-backlog">3.2</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-config-environments">19.5</a> |
| I(2)(h)–(i) | Availability of essential functions; limited impact on other devices | 3, 19 | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-acceptance-criteria">3.4</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-security-chaos">19.4</a> |
| I(2)(j)–(k) | Limited attack surface; exploitation mitigation | 5, 18 | <a href="../chapters/ch05-secure-coding-practices.md#sec-memory-safety">5.2</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-minimal-images">18.1</a> |
| I(2)(l) | Recording and monitoring of relevant internal activity | 19 | <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-runtime-protection">19.3</a> |
| I(2)(m) | Secure removal of data and settings | 3 | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-cra-essential-requirements">3.5</a> |
| II(1) | Identify and document vulnerabilities and components, including an SBOM | 14 | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-generating-sboms">14.2</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-regulatory-sbom">14.5</a> |
| II(2) | Address and remediate vulnerabilities without delay | 20 | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-remediation-targets">20.3</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale">20.4</a> |
| II(3) | Regular tests and reviews of security | 7, 8, 9 | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-analysis-worked-example">7.6</a>, <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dast-pipelines">8.1</a>, <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-retesting-evidence">9.5</a> |
| II(4) | Share and publicly disclose information on fixed vulnerabilities | 21 | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| II(5) | Coordinated vulnerability disclosure policy | 9, 21 | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-bug-bounty-vdp">9.3</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-coordinated-disclosure">21.2</a> |
| II(6) | Facilitate information sharing and provide a contact address | 21 | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-services">21.1</a> |
| II(7) | Secure distribution of updates | 13, 21 | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-signing-artifacts">13.4</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |
| II(8) | Updates disseminated without delay and free of charge, with advisories | 20, 21 | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale">20.4</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-advisories">21.3</a> |

---

← [Appendix B — Templates](appendix-b-templates.md) · [Contents](../../README.md) · [Appendix D — Secure Delivery Checklists](appendix-d-secure-delivery-checklists.md) →
