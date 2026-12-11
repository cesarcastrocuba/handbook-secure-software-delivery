# Outline — *Secure Software Delivery Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 2, 2026-12-12 |
| Approval evidence | Owner's choice in the project thread on 2026-12-12; indexes approved on 2026-12-11 |
| Version | 0.1 |
| Date | 2026-12-12 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.1.0` |
| Pilot | None: the owner waived Gate 3 for this book on 2026-12-12 |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway* and ends with a *Worked
Example* (with its *Review Checklist*) and *Further Reading*; those elements are not repeated below.
"EA", "SA" and "SwA" refer to the *Enterprise*, *Solutions* and *Software Architecture Handbooks*;
"SEC" and "DIR" to the *Security Architecture* and *Detection and Incident Response Handbooks*.
A ⚠ marks a topic with a counterpart in the architecture trilogy: this book treats it in more depth
first and then links to that section. A → marks an interface with a sibling security book, named
in plain text until that book has a release the cross-book lock can resolve.

The toolkit groups the reading order into front matter, chapters, appendices and references; the
five parts below are an editorial grouping, presented in the introduction.

## Front matter

- **Document Control**
- **Introduction** — Purpose · Scope · Secure Delivery and the Two Trilogies · Audience and
  Prerequisites · How to Use This Handbook · Conventions · Reference Scenario
- **The Product Security Engineer Role** — Responsibilities · Working with Delivery, Platform and
  Security Architecture Teams (RACI) · Competencies and Career Paths · Anti-Patterns

## Part I — Foundations and Programme

### Chapter 1 — Secure Software Delivery Foundations ⚠ SA 13.5, SwA 18.1

1.1 From a Secure SDLC to Secure Delivery · 1.2 The Delivery System as an Attack Surface · 1.3 Shift
Left, Shift Right · 1.4 Secure by Design and by Default · 1.5 Shared Responsibilities Across Teams ·
1.6 Worked Example — Baseline of the Checkout Delivery System

*Sources:* NIST SP 800-218 (SSDF 1.1) and the SSDF 1.2 draft (SP 800-218r1); CISA Secure by Design
principles; Alice and Bob Learn Application Security; Secure by Design (Johnsson, Deogun and
Sawano).

### Chapter 2 — Secure Development Programmes and Maturity ⚠ SA 13.5.1, EA 6.4

2.1 The Secure Software Development Framework · 2.2 OWASP SAMM · 2.3 BSIMM and Peer Benchmarks · 2.4
Building the Programme Roadmap · 2.5 Security Champions and Enablement · 2.6 Worked Example — From
SAMM Assessment to an 18-Month Plan

*Sources:* NIST SP 800-218; OWASP SAMM 2; BSIMM16; Team Topologies; Building Security In (McGraw).

### Chapter 3 — Security Requirements and Abuse Cases ⚠ SA 13.5.2, SwA 18.7 · → SEC 5 (requirements the design sets)

3.1 Sources of Security Requirements · 3.2 Requirements in the Backlog and the Definition of Done ·
3.3 Abuse and Misuse Cases · 3.4 Security Acceptance Criteria · 3.5 Essential Requirements for
Products with Digital Elements · 3.6 Worked Example — Security Requirements for Saved Carts

*Sources:* OWASP ASVS 5.0; OWASP Proactive Controls; Regulation (EU) 2024/2847 (CRA) Annex I; Agile
Application Security (Bell, Brunton-Spall, Smith and Bird).

### Chapter 4 — Threat Modelling in Delivery Teams ⚠ SA 13.1, SwA 18.1 · → SEC 4.3 (threat modelling a system of systems)

4.1 Lightweight and Continuous Threat Modelling · 4.2 Techniques and When to Use Them · 4.3 Threat
Modelling as Code · 4.4 Modelling APIs, Events and AI Features · 4.5 Scaling and Measuring Threat
Modelling · 4.6 Worked Example — Threat Modelling a Change, Not a System

*Sources:* Threat Modeling: Designing for Security (Shostack); Threat Modeling Manifesto; OWASP
Threat Dragon and pytm as labelled examples; LINDDUN.

## Part II — Writing and Verifying Secure Code

### Chapter 5 — Secure Coding Practices ⚠ SA 13.5.3, SwA 18.3

5.1 Vulnerability Classes and Their Root Causes · 5.2 Memory Safety and Language Choice · 5.3 Secure
Framework Defaults · 5.4 Exceptional Conditions and Error Handling · 5.5 Secure Coding Standards by
Language Family · 5.6 Worked Example — Removing a Class of Injection Bugs

*Sources:* CWE Top 25 (2025); OWASP Top 10:2025; CISA and partner guidance on memory-safe languages;
SEI CERT coding standards; OWASP Cheat Sheet Series.

### Chapter 6 — Secure Code Review ⚠ SA 13.5.4, SwA 16.8

6.1 Goals and Checklists · 6.2 Risk-Based Review Depth · 6.3 Reviewing Generated Code · 6.4 Review
Automation · 6.5 Measuring Review Effectiveness · 6.6 Worked Example — Reviewing the Refund Flow

*Sources:* OWASP Code Review Guide; Software Engineering at Google (code review chapter); research
on reviewing generated code cited at writing time.

### Chapter 7 — Static and Composition Analysis ⚠ SA 13.5.4, SwA 18.3

7.1 Static Analysis Engines and Rules · 7.2 Software Composition Analysis and Reachability · 7.3
Secrets Detection · 7.4 Triage and Baselines · 7.5 Gates That Do Not Stop Delivery · 7.6 Worked
Example — Bringing 40 Repositories Under One Baseline

*Sources:* OWASP Source Code Analysis Tools list; OpenSSF Scorecard; NIST SP 800-218 PW.7 and PW.8;
OWASP Dependency-Track as labelled example.

### Chapter 8 — Dynamic, Interactive and API Testing ⚠ SA 13.5.5, SwA 17 · → SEC 17.2 (API security architecture)

8.1 Dynamic Testing in Pipelines · 8.2 Interactive Testing and Self-Protection · 8.3 API Security
Testing · 8.4 Fuzzing · 8.5 Testing Authentication and Authorization · 8.6 Worked Example — Testing
the Order API for Broken Object-Level Authorization

*Sources:* OWASP Web Security Testing Guide; OWASP API Security Top 10 2023; Fuzzing: Brute Force
Vulnerability Discovery; OSS-Fuzz documentation.

### Chapter 9 — Penetration Testing, Bug Bounty and Disclosure Programmes ⚠ SA 13.5.5, SA 16.3

9.1 Scope and Rules of Engagement · 9.2 Testing Methodologies · 9.3 Bug Bounty and Vulnerability
Disclosure Policies · 9.4 From Findings to Fixes · 9.5 Retesting and Assurance Evidence · 9.6 Worked
Example — The Annual Pentest Before the Sale Season

*Sources:* PTES; OWASP WSTG; NIST SP 800-115; ISO/IEC 29147:2018; disclose.io and CISA VDP template.

### Chapter 10 — Securing AI-Assisted Development ⚠ SwA 25.3–25.5 · → SEC 20 (AI security architecture), DIR 21

10.1 Risks of Code Assistants and Agents · 10.2 Guardrails in the Editor and Pipeline · 10.3
Context, Prompt and Credential Hygiene · 10.4 Provenance of Generated Code · 10.5 The Model and
Dataset Supply Chain · 10.6 Worked Example — Letting a Coding Agent Open Pull Requests Safely

*Sources:* OWASP Top 10 for LLM Applications 2025; NIST AI 600-1; OpenSSF guidance on AI code
assistants; OWASP AI Exchange.

## Part III — The Software Supply Chain

### Chapter 11 — Software Supply Chain Threats ⚠ SA 13.5.6, SwA 18.6, EA 15.2.5

11.1 A Taxonomy of Supply Chain Attacks · 11.2 Lessons from Public Incidents · 11.3 Frameworks:
SLSA, NIST SP 800-161 and SP 800-204D · 11.4 Assessing Supply Chain Risk · 11.5 Requirements for
Software Suppliers · 11.6 Worked Example — Mapping the Checkout's Supply Chain

*Sources:* SLSA 1.2; NIST SP 800-161 Rev. 1; NIST SP 800-204D; Software Supply Chain Security
(Hutchins and others); ENISA Threat Landscape for Supply Chain Attacks.

### Chapter 12 — Dependency Management ⚠ SwA 18.6

12.1 Selecting and Vetting Open Source · 12.2 Pinning, Lock Files and Private Registries · 12.3
Updating at Speed · 12.4 Dependency Confusion and Typosquatting · 12.5 Open Source Policy · 12.6
Worked Example — A Curated Registry for the Storefront

*Sources:* OpenSSF Concise Guide for Evaluating Open Source Software; OpenSSF Scorecard; OpenSSF
Secure Supply Chain Consumption Framework (S2C2F).

### Chapter 13 — Build Integrity and Provenance ⚠ SwA 21.3 · → SEC 15 (keys and PKI)

13.1 Hermetic and Reproducible Builds · 13.2 SLSA Build Levels · 13.3 Provenance and Attestations ·
13.4 Signing Artifacts · 13.5 Verification at Admission · 13.6 Worked Example — Reaching SLSA Build
Level 3 for the Order Service

*Sources:* SLSA 1.2 build track; in-toto attestation framework; Sigstore documentation; Reproducible
Builds project.

### Chapter 14 — SBOM, VEX and Transparency ⚠ SwA 18.6

14.1 SBOM Formats · 14.2 Generating SBOMs Across the Lifecycle · 14.3 VEX and Security Advisories ·
14.4 Consuming Supplier SBOMs · 14.5 Regulatory SBOM Obligations · 14.6 Worked Example — Answering
"Are We Affected?" in One Hour

*Sources:* SPDX 3.0; CycloneDX (ECMA-424); CISA Minimum Elements for an SBOM (2025 update); CSAF
2.0; CISA VEX guidance.

### Chapter 15 — Securing the CI/CD System ⚠ SA 15.1, SwA 21.4 · → SEC 9 (workload identity)

15.1 Threat Model of a Pipeline · 15.2 Runner Isolation and Ephemeral Builders · 15.3 Pipeline
Identity and Federation · 15.4 Protecting Source Control · 15.5 Secrets in Pipelines · 15.6 Worked
Example — Hardening the Shared Build Platform

*Sources:* OWASP Top 10 CI/CD Security Risks; NIST SP 800-204D; SLSA source track; CISA and NSA
guidance on defending CI/CD environments.

## Part IV — Secure Infrastructure and Release

### Chapter 16 — Infrastructure as Code Security ⚠ SA 12.5, EA 18.4 · → SEC 12 (landing zones)

16.1 IaC Threats and Misconfigurations · 16.2 Scanning and Testing IaC · 16.3 Drift and Immutable
Change · 16.4 Secure Modules and Golden Paths · 16.5 State Files and Secrets · 16.6 Worked Example —
Secure Modules for the Landing Zone

*Sources:* CIS Benchmarks; NIST SP 800-204D; Terraform security practice as labelled example;
Infrastructure as Code (Morris).

### Chapter 17 — Policy as Code and Guardrails ⚠ SA 17.7, SwA 21.5, EA 18.4

17.1 Policy Engines and Languages · 17.2 Guardrails at Commit, Build, Deploy and Run · 17.3
Admission Control · 17.4 Exceptions as Code · 17.5 Testing and Releasing Policies · 17.6 Worked
Example — From Warn to Enforce for 18 Standards

*Sources:* Open Policy Agent documentation as labelled example; Kubernetes admission control
documentation; Policy as Code (Ruiz-Ruiz and others).

### Chapter 18 — Container and Kubernetes Delivery Security ⚠ SA 15.2, SwA 22 · → SEC 13.2, DIR 7.4

18.1 Minimal and Hardened Images · 18.2 Image Scanning and Rebuild Cadence · 18.3 Workload Security
Settings · 18.4 Cluster and Namespace Guardrails · 18.5 Hand-off to Runtime Detection · 18.6 Worked
Example — Rebuilding Every Image Within 48 Hours

*Sources:* NIST SP 800-190; CIS Kubernetes Benchmark; Kubernetes Pod Security Standards; Container
Security (Rice).

### Chapter 19 — Secure Release, Deployment and Runtime Feedback ⚠ SwA 21.2, SwA 22 · → DIR 5 (telemetry)

19.1 Release Gates and Risk-Based Approval · 19.2 Progressive Delivery and Security Rollback · 19.3
Runtime Protection and Feedback Loops · 19.4 Security Chaos Engineering · 19.5 Secure Configuration,
Environments and Test Data · 19.6 Worked Example — Releasing a Payment Change Under PCI DSS

*Sources:* PCI DSS 4.0.1 Requirement 6; Security Chaos Engineering (Shortridge and Rinehart);
Accelerate; NIST SP 800-218 PS and RV practices.

## Part V — Vulnerabilities, Compliance and Performance

### Chapter 20 — Vulnerability Management for Software ⚠ SA 13.6, SwA 18.7.5, EA 15.5

20.1 Intake, Deduplication and Ownership · 20.2 Scoring and Prioritization · 20.3 Remediation
Targets and Risk Acceptance · 20.4 Patching Dependencies and Base Images at Scale · 20.5
Vulnerability Metrics · 20.6 Worked Example — A Critical Library Flaw Across 60 Services

*Sources:* CVSS 4.0; EPSS; SSVC; CISA KEV catalog; ISO/IEC 30111:2019.

### Chapter 21 — Product Security Incident Response and Disclosure ⚠ SA 13.6 · → DIR 12, DIR 16.5

21.1 PSIRT Services · 21.2 Coordinated Vulnerability Disclosure · 21.3 Advisories, CVE Records and
CSAF · 21.4 Reporting Exploited Vulnerabilities under the CRA · 21.5 Hand-off to Incident Response ·
21.6 Worked Example — Disclosing a Flaw in the Retailer's Mobile App

*Sources:* FIRST PSIRT Services Framework; ISO/IEC 29147:2018 and 30111:2019; CVE Program rules;
CSAF 2.0; CRA Article 14.

### Chapter 22 — Compliance and Assurance for Delivery ⚠ SA Appendix G, EA 15.5 · → SEC 22 (governance)

22.1 Mapping Delivery Controls to Standards · 22.2 CRA Conformity for Products with Digital Elements
· 22.3 Evidence from Pipelines · 22.4 Secure Development Attestations · 22.5 Auditing Continuous
Delivery · 22.6 Worked Example — PCI DSS Requirement 6 Evidence Without Manual Screenshots

*Sources:* PCI DSS 4.0.1; CRA Annex I and conformity modules; CISA Secure Software Development
Attestation Form; ISO/IEC 27001:2022 Annex A 8.25–8.31.

### Chapter 23 — Measuring and Scaling Secure Delivery ⚠ SwA 23, EA 6.4

23.1 Security and Delivery Metrics Together · 23.2 Developer Experience and Friction · 23.3 Paved
Roads and the Platform Team · 23.4 Economics of Application Security · 23.5 Roadmap and Emerging
Practices · 23.6 Worked Example — Two Years of the Programme in Numbers

*Sources:* Accelerate and DORA research; SPACE framework; BSIMM16; OWASP SAMM 2 measures.

## Back matter

- **Conclusions** — principles of secure delivery
- **References** — deduplicated sources by part

## Appendices

| Appendix | Content |
| --- | --- |
| A. Worked Cases | Six cases on the checkout and the platform; canonical delivery facts table |
| B. Templates | Threat model, requirements, disclosure policy, security advisory, exception |
| C. Control Crosswalk | SSDF, SAMM, SLSA, ASVS and CRA Annex I, in tables of at most five columns |
| D. Secure Delivery Checklists | Repository, pipeline, image, release, product |
| E. Vulnerability and Test Catalog | Vulnerability classes (OWASP Top 10:2025, API Top 10, CWE) and the test that finds each |
| F. Decision Catalog | Generated from the Decision & Trade-off callouts |
| G. Standards, Frameworks and Regulations | Edition, issuer, use and chapter |
| H. Glossary | About 150 terms |

