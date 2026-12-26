[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | Secure Software Delivery Handbook |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.13.0 |
| Status | Released |
| Date | December 2026 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Product Security Engineer Role, Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>–<a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | The architecture trilogy — *Enterprise Architecture Handbook*, *Solutions Architecture Handbook* and *Software Architecture Handbook* — and the sibling security books, *Security Architecture Handbook* and *Detection and Incident Response Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least annually, and whenever a referenced standard, framework or regulation publishes a new version |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.4.0 | December 2026 | Figures and sources edition: 30 new figures in the book’s transparent style, in 22 of the 23 chapters (<a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">Chapter 6</a> already had a figure in every section), such as failing closed (<a href="../chapters/ch05-secure-coding-practices.md#sec-secure-coding-practices">Chapter 5</a>), keyless signing (<a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>), exceptions as code (<a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">Chapter 17</a>) and the evidence store (<a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a>), for 122 figures in all, with figure numbers within each chapter following the new order; Further Reading adds 19 sources, among them CISA’s *Product Security Bad Practices* and *Secure by Demand Guide*, NISTIR 8397, the OpenSSF *Principles for Package Repository Security*, *Framing Software Component Transparency* and books on threat modelling, secure coding, SBOMs and vulnerability management; <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> lists the new standards and guides; toolkit 0.44.1: on a phone, the table of contents opens on the left |
| 1.13.0 | December 2026 | Market examples and new subjects: <a href="../chapters/ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> adds product liability for software under Directive (EU) 2024/2853, and <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">Chapter 7</a> compares vulnerability data sources, including the European Vulnerability Database and the 2025 funding scare of the CVE Program. <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">Chapter 6</a> adds security agents and skill packs. Chapters <a href="../chapters/ch06-secure-code-review.md#sec-secure-code-review">6</a>, <a href="../chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis">7</a>, <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">10</a>, <a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd">15</a> and <a href="../chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code">17</a> add dated tables of market examples, each with an explanation: review of pull requests by AI, security agents and skill packs, analysis tools, modes of AI coding tools, delivery platforms including Azure DevOps, protections of repository hosting and policy engines. Products are named only in these tables, as examples and not recommendations. <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a>, the glossary and the references follow, and the link lock moves to the current editions of the other books. |
| 1.12.1 | December 2026 | Links to a new case: Sections <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-vuln-prioritization">20.2</a> to <a href="../chapters/ch20-vulnerability-management-for-software.md#sec-patching-at-scale">20.4</a> link to the companion case on an emergency patch, and the link lock is refreshed. No other text changes. |
| 1.12.0 | December 2026 | On the web, Reference Cards listed right after the Overview in Study this book, with a box on the Overview, a link to each chapter’s card from the study pages, an index and a full-screen button under each card (toolkit 0.51.0) |
| 1.11.0 | December 2026 | Current attacks edition: eight new units on testing resistance to reverse engineering (<a href="../chapters/ch09-penetration-testing-bug-bounty-and-disclosure.md#sec_9_2_6">9.2.6</a>), agents as a tool for malware (<a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_1_6">10.1.6</a>), agents on the developer’s own machine (<a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_2_6">10.2.6</a>), skills, plug-ins and hooks (<a href="../chapters/ch10-securing-ai-assisted-development.md#sec_10_3_6">10.3.6</a>), packages that spread themselves (<a href="../chapters/ch12-dependency-management.md#sec_12_4_6">12.4.6</a>), waves of vulnerabilities found by AI (<a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_1_6">20.1.6</a>), patches that reveal the flaw (<a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_3_6">20.3.6</a>) and emergency updates of runtimes and frameworks (<a href="../chapters/ch20-vulnerability-management-for-software.md#sec_20_4_6">20.4.6</a>), with new sources, checklist items and glossary terms |
| 1.10.0 | December 2026 | Links to the AI trilogy: <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">Chapter 10</a> opens with a paragraph on the three AI handbooks, and its Further Reading lists the sections of the *Enterprise AI Governance Handbook*, the *AI Systems Architecture Handbook* and the *AI Software Engineering Handbook* that develop its subject. |
| 1.9.0 | December 2026 | Reference cards gathered on one Reference Cards page at the end of the book (on the web, under Study this book), no longer inside the Introduction and each chapter, and without the boxes that repeated the chapter’s text (toolkit 0.50.0) |
| 1.8.0 | December 2026 | Learning inside the book: <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>, Answers to the Review Questions (one short answer per review question, each restating the section it cites); a “Practice this chapter” box after each chapter’s Review Questions (with a QR code in the PDF, Word and EPUB editions); a “Study this book” section with an overview, practice by chapter (flashcards, quiz, mind map with its own control bar, guided tour and per-chapter downloads), reading paths by role, a final exam and the book’s flashcards as Anki and CSV downloads. No chapter text changes. |
| 1.7.0 | December 2026 | Reference cards redrawn: every card stands upright in every edition and is followed by its boxes as text (What it is, Key Takeaways and When to Use This Chapter; for the book card, the Objectives and where to start), and a box that does not fit moves whole to the next page; in Word the card is drawn with native shapes and text boxes laid out as in the PDF, so every word can be searched and edited; the book card prints at the full text width (toolkit 0.48.0) |
| 1.6.2 | December 2026 | Corrections: provenance written by the build’s own steps is SLSA build level 1 (<a href="../chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-worked-example">13.6</a>); three legacy-registry credentials remained for one more quarter (<a href="../chapters/ch15-securing-the-ci-cd-system.md#sec-cicd-worked-example">15.6</a>); the 22 gaps are defined and the programme costs reconciled (<a href="../chapters/ch02-secure-development-programmes-and-maturity.md#sec-programmes-worked-example">2.6</a>, <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-programme-worked-example">23.6</a>); the agent checklist asks for a control that breaks the path (<a href="../chapters/ch10-securing-ai-assisted-development.md#sec-ai-dev-worked-example">10.6</a>) |
| 1.6.1 | December 2026 | Web reference cards sit on the page colour: the light card no longer draws a white background of its own; PDF and Word are unchanged (toolkit 0.46.0) |
| 1.6.0 | December 2026 | Reference cards: the Introduction opens the book with a card of its parts and chapters, and every chapter has a card after “When to Use This Chapter” (one of nine shapes chosen from what the chapter holds, such as its worked example, review checklist, options compared, main table, sections as steps, levels or the cycle of its Key Takeaway), each quoting the chapter word for word; in the PDF and Word editions each card has a page of its own (toolkit 0.45.0) |
| 1.5.0 | December 2026 | Tables edition: 46 new comparison tables, two per chapter, set side by side the assurances, frameworks, personas, testing approaches, pinning rules, build properties, VEX statuses, trust zones, policies and reporting stages each chapter describes (tables grow from 146 to 192) |
| 1.3.0 | December 2026 | Chapter review edition: every chapter closes with Key Takeaways and five Review Questions, each naming the section that answers it, before Further Reading, which moves one number on; *Infrastructure as Code* is cited in its 3rd edition (2025) and <a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">Chapter 23</a> adds *Platform Engineering* (standard profile 1.2.0, toolkit 0.43.0) |
| 1.2.0 | December 2026 | AI edition: AI risks are covered in the chapters outside <a href="../chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development">Chapter 10</a> where they apply, and the AI frameworks are brought up to date (NIST SP 800-218A, OWASP Top 10 for LLM Applications 2026 and for Agentic Applications 2026) |
| 1.1.0 | December 2026 | Links edition: each worked example links to its worked case on the companion DocForge case site, and the references to the sibling security books link to the section they mean |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">1</a>–<a href="../chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-measuring-scaling">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario of the architecture trilogy |



Section and chapter numbers in this history follow the current numbering, so each reference leads to the content it describes.

<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval; the reviewer must not be the author.

- **Minor corrections** — typographical errors, broken references, formatting — are integrated directly.
- **Substantive changes**, including the maintainer’s own, are published as proposals open for comments and independently reviewed before approval.
- **Contributions** from engineers, product security specialists and other practitioners are welcome as proposals with a short rationale and supporting sources. Contributions are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure; a major version changes the structure or the reference scenario. Statements that depend on an external standard, framework or regulation name it and its version, so that they can be rechecked when it changes. Secure delivery standards move quickly: the text reflects the editions in force in December 2026, including NIST SP 800-218 (SSDF) version 1.1, OWASP SAMM 2, OWASP ASVS 5.0, the OWASP Top 10:2025, SLSA 1.2, CycloneDX and SPDX, CSAF 2.0, CVSS 4.0, PCI DSS v4.0.1, ISO/IEC 27001:2022 and the Cyber Resilience Act, whose reporting obligations apply from September 2026 and main obligations from December 2027; for AI, NIST SP 800-218A, the OWASP Top 10 for LLM Applications 2026 and the OWASP Top 10 for Agentic Applications 2026.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0): it may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference, not legal, regulatory, audit or contractual advice. It describes defensive engineering; attack techniques appear only to the level needed to build and test against them. Numeric targets and examples are illustrative. Standards, frameworks and product names cited are the property of their respective owners and appear only as labelled examples. OWASP is a registered trademark of the OWASP Foundation; ISO and IEC standards are the property of their publishers; CVE is a registered trademark of The MITRE Corporation; PCI DSS is a trademark of PCI Security Standards Council, LLC; Kubernetes is a registered trademark of The Linux Foundation.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
