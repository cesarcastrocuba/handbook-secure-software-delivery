← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Frameworks and Regulations

This appendix brings together, in one place, the frameworks, standards, specifications and regulations used in the book. Each entry gives the issuer and the edition the book relies on, what the reference is for in secure delivery work, and the chapters that use it. Full citations are in the References.

**How to read the catalogue.** The entries are grouped by topic, in the order of the parts of the book. *Frameworks* give a method or a structure for organizing work; *standards* are formal documents from a standards body or an industry council; *specifications* define formats and protocols; *regulations* are law. <a href="appendix-c-control-crosswalk.md#sec_app_c">Appendix C</a> maps the practices of the book to five of these references in detail.

**Editions.** Editions are those current in December 2026, when this edition of the handbook was written. Standards are revised often, specifications are superseded and regulations gain implementing acts and guidance; check the current edition before relying on a specific clause.

<a id="sec_g_1"></a>

## G.1 Secure Development Frameworks and Maturity Models

<a id="tbl-g-1"></a>



Table G.1: Secure development frameworks and maturity models

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| Secure Software Development Framework (SSDF) | NIST, SP 800-218 version 1.1 (2022); version 1.2 in draft | Outcome-based secure development practices; basis of attestations | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>, <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |
| OWASP SAMM | OWASP, version 2 | Maturity assessment and roadmap for software assurance | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a>, <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> |
| BSIMM | Black Duck, BSIMM16 (2025) | Observed software security activities across organizations | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a>, <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> |
| Secure by Design | CISA and partner agencies (2023) | Principles for manufacturers to take ownership of customer security outcomes | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>, <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a> |
| Memory safe roadmaps | CISA, NSA and partners (2023, 2025) | Planning the move to memory-safe languages | <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a> |
| DORA metrics and SPACE | DORA research; Forsgren and others (2021) | Delivery performance and developer experience measures | <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> |
| Product Security Bad Practices | CISA and FBI, version 2 (2025) | Practices manufacturers should avoid, such as default passwords and missing patches | <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a> |



<a id="sec_g_2"></a>

## G.2 Requirements, Verification and Vulnerability Classes

<a id="tbl-g-2"></a>



Table G.2: Requirements, verification and vulnerability class references

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| Application Security Verification Standard (ASVS) | OWASP, 5.0 (2025) | Verification requirements for web applications and APIs | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>, <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">6</a>, <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a> |
| OWASP Top 10 | OWASP, 2025 edition | Awareness of the main web application risk categories | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>, <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>, <a href="appendix-e-vulnerability-and-test-catalog.md#sec_app_e">Appendix E</a> |
| OWASP API Security Top 10 | OWASP, 2023 edition | Main API risk categories | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>, <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a>, <a href="appendix-e-vulnerability-and-test-catalog.md#sec_app_e">Appendix E</a> |
| OWASP Top 10 for LLM Applications | OWASP, 2026 edition | Risks of applications built on language models | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>, <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a>, <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>, <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a> |
| OWASP Top 10 for Agentic Applications | OWASP, 2026 edition (December 2025) | Risks of AI agents that plan, use tools and keep memory | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>, <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a>, <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a> |
| CWE and CWE Top 25 | MITRE, 2025 list | Weakness taxonomy for rules, findings and advisories | <a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">5</a>, <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |
| OWASP Web Security Testing Guide | OWASP, version 4.2 (2020) | Methodology for testing web applications | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a>, <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">9</a> |
| Penetration Testing Execution Standard | PTES working group, current | Phases of a penetration test | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">9</a> |
| NIST SP 800-115 | NIST (2008) | Planning and conducting security tests | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">9</a> |
| Guidelines on Minimum Standards for Developer Verification of Software | NIST, NISTIR 8397 (2021) | Minimum verification techniques for developers, from threat modelling to fuzzing | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a> |



<a id="sec_g_3"></a>

## G.3 Threat Modelling

<a id="tbl-g-3"></a>



Table G.3: Threat modelling references

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| Threat Modeling Manifesto | Threat Modeling Manifesto working group (2020) | Values and principles for threat modelling | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a> |
| STRIDE | Described by Shostack (2014) | Threat categories per element and flow | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a> |
| LINDDUN | KU Leuven, current | Privacy threat categories | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a> |
| MITRE ATLAS | MITRE, current | Adversarial techniques against AI systems | <a href="../chapters/ch04-threat-modelling-in-delivery-teams.md#sec-threat-modelling-delivery">4</a>, <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a> |



<a id="sec_g_4"></a>

## G.4 Supply Chain, Build Integrity and Transparency

<a id="tbl-g-4"></a>



Table G.4: Supply chain, build integrity and transparency references

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| SLSA | OpenSSF, version 1.2 (2025) | Build and source track levels for artefact integrity | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>, <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> |
| S2C2F | OpenSSF, current | Maturity framework for consuming open source | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>, <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">12</a> |
| NIST SP 800-161 | NIST, Revision 1 (2022) | Cybersecurity supply chain risk management | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a> |
| NIST SP 800-204D | NIST (2024) | Supply chain security in DevSecOps pipelines | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a>, <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a> |
| in-toto | in-toto project, attestation framework | Format for signed statements about software artefacts | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> |
| Sigstore | Sigstore project, current | Keyless signing and transparency log | <a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">13</a> |
| SPDX | Linux Foundation, version 3.0 (2024); ISO/IEC 5962:2021 | SBOM format | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> |
| CycloneDX | Ecma International, ECMA-424 (2024) | SBOM, VEX and ML-BOM format | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> |
| Minimum elements for an SBOM | NTIA (2021) | Baseline SBOM content | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> |
| VEX minimum requirements | CISA (2023) | Exploitability statements | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> |
| CSAF | OASIS, version 2.0 (2022) | Machine-readable advisories and VEX | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |
| OpenSSF Scorecard | OpenSSF, current | Automated health checks of open source projects and workflows | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a>, <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">12</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> |
| OWASP Top 10 CI/CD Security Risks | OWASP (2022) | Main risks of CI/CD systems | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> |
| Defending CI/CD Environments | NSA and CISA (2023) | Hardening guidance for pipelines | <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> |
| Secure by Demand Guide | CISA and FBI (2024) | Questions customers ask software manufacturers before buying | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a> |
| Software Acquisition Guide for Government Enterprise Consumers | CISA ICT Supply Chain Risk Management Task Force (2024) | Supplier questions across the acquisition lifecycle | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a> |
| Good Practices for Supply Chain Cybersecurity | ENISA (2023) | Supply chain security practices for organizations in the EU | <a href="../chapters/ch11-software-supply-chain-threats.md#sec-supply-chain-threats">11</a> |
| Principles for Package Repository Security | OpenSSF and CISA (2024) | Security capabilities expected of package registries | <a href="../chapters/ch12-dependency-management.md#sec-dependency-management">12</a> |
| Framing Software Component Transparency | CISA, 3rd edition (2024) | Common SBOM terms and minimum and recommended practices | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> |
| Software Component Verification Standard (SCVS) | OWASP, version 1.0 (2020) | Verification requirements for component analysis and SBOMs | <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a> |



<a id="sec_g_5"></a>

## G.5 Infrastructure, Containers and Policy

<a id="tbl-g-5"></a>



Table G.5: Infrastructure, container and policy references

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| CIS Benchmarks | Center for Internet Security, current | Configuration baselines for clouds and Kubernetes | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a> |
| NIST SP 800-190 | NIST (2017) | Application container security | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a> |
| Kubernetes Pod Security Standards | Kubernetes project, current | Privileged, baseline and restricted workload profiles | <a href="../chapters/ch16-infrastructure-as-code-security.md#sec-iac-security">16</a>, <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">17</a>, <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a> |
| Kubernetes Hardening Guide | NSA and CISA, version 1.2 (2022) | Cluster hardening guidance | <a href="../chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">18</a> |
| Common Expression Language | CEL project, current | Expression language for built-in admission policies | <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">17</a> |
| SARIF | OASIS, version 2.1.0 (2020) | Exchange format for static analysis results | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a> |



<a id="sec_g_6"></a>

## G.6 Vulnerability Management and Disclosure

<a id="tbl-g-6"></a>



Table G.6: Vulnerability management and disclosure references

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| European Vulnerability Database (EUVD) | ENISA, under NIS2, since May 2025 | European vulnerability identifiers and exploited vulnerabilities | <a href="../chapters/ch07-static-and-composition-analysis.md#sec_7_2_2">7.2.2</a> |
| CVSS | FIRST, version 4.0 (2023) | Severity scoring | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> |
| EPSS | FIRST, current | Probability of exploitation | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> |
| SSVC | CISA guide (2022) | Decision tree for vulnerability prioritization | <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> |
| Known Exploited Vulnerabilities Catalog | CISA, continuously updated | Evidence of exploitation | <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a> |
| ISO/IEC 29147 | ISO/IEC, 2018 edition | Vulnerability disclosure | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">9</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |
| ISO/IEC 30111 | ISO/IEC, 2019 edition | Vulnerability handling processes | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">9</a>, <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |
| PSIRT Services Framework | FIRST, version 1.1 (2020) | Services of a product security incident response team | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |
| CVE Program CNA rules | CVE Program, current | Assigning and publishing CVE records | <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |
| security.txt | IETF, RFC 9116 (2022) | Publishing security contact information | <a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec-pentest-bounty-disclosure">9</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a> |



<a id="sec_g_7"></a>

## G.7 Regulation, Compliance and Assurance

<a id="tbl-g-7"></a>



Table G.7: Regulation, compliance and assurance references

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| Product Liability Directive | EU, Directive (EU) 2024/2853; transposition by 9 December 2026 | No-fault liability for defective products, software included; missing security updates as a defect | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec_22_2_6">22.2.6</a> |
| Cyber Resilience Act | EU, Regulation (EU) 2024/2847; reporting from 11 September 2026, main obligations from 11 December 2027 | Essential requirements, vulnerability handling and reporting for products with digital elements | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>, <a href="../chapters/ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">14</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |
| PCI DSS | PCI Security Standards Council, v4.0.1 (2024) | Requirement 6 for secure systems and software; change management | <a href="../chapters/ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">3</a>, <a href="../chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |
| ISO/IEC 27001 | ISO/IEC, 2022 edition, Annex A 8.25–8.31 | Secure development controls in an ISMS | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |
| Secure Software Development Attestation Form | CISA (2024) | Attestation of secure development practices | <a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">2</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |
| AI RMF Generative AI Profile | NIST, AI 600-1 (2024) | Risks of generative AI, including in development | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a> |
| SSDF Community Profile for Generative AI | NIST, SP 800-218A (2024) | AI-specific secure development practices for model and AI system producers and acquirers | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |
| ISO/IEC 42001 | ISO/IEC, 2023 edition | AI management system | <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |
| EU AI Act | EU, Regulation (EU) 2024/1689; Annex III high-risk obligations from 2 December 2027 | Obligations of providers and deployers of AI systems; serious incident reporting | <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a>, <a href="../chapters/ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">21</a>, <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">22</a> |



<a id="sec_g_8"></a>

## G.8 Protocols and Token Practices

<a id="tbl-g-8"></a>



Table G.8: Protocol and token references

| Reference | Issuer and edition | Use in secure delivery | See |
|:---|:---|:---|:---|
| OAuth 2.0 Security Best Current Practice | IETF, RFC 9700 (2025) | Secure implementation of OAuth clients and servers | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a> |
| JSON Web Token Best Current Practices | IETF, RFC 8725 (2020) | Validating and issuing tokens safely | <a href="../chapters/ch08-dynamic-interactive-and-api-testing.md#sec-dynamic-api-testing">8</a> |

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
