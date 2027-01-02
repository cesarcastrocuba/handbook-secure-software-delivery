← [21. Product Security Incident Response and Disclosure](ch21-product-security-incident-response-and-disclosure.md) · [Contents](../../README.md) · [23. Measuring and Scaling Secure Delivery](ch23-measuring-and-scaling-secure-delivery.md) →

<a id="sec-compliance-assurance"></a>

# 22. Compliance and Assurance for Delivery

Every control in this book produces evidence as a side effect: pull request reviews, scan results, signed attestations, policy decision logs, release records and vulnerability timelines. Yet many organizations still prepare for audits by asking engineers to take screenshots, fill spreadsheets and write narratives about what they did months ago. That approach is slow, error-prone and disliked, and it says little about whether controls work between audits. This chapter shows how to use the delivery system itself as the source of assurance: mapping delivery controls to standards and regulations, meeting the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s requirements for products with digital elements, collecting evidence from pipelines, producing secure development attestations, and auditing continuous delivery. It applies the control framework and continuous compliance practices in [Section 15.5.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_5_2) and [Section 15.5.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_5_4) to software delivery, uses the security reference in <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> of the *Solutions Architecture Handbook*, and leaves enterprise security governance to the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Audit preparation takes weeks of engineers’ time for screenshots and narratives.
> - Several standards and regulations, such as <span data-source="pci-dss-4-0-1">PCI DSS</span>, <span data-source="iso-iec-27001">ISO/IEC 27001</span> and the CRA, ask for overlapping evidence.
> - Auditors are uncomfortable with continuous delivery and ask for change boards and release windows.
> - Customers or public sector buyers ask for secure development attestations.
> - The organization manufactures products with digital elements and must prepare CRA conformity.

> [!TIP]
>
> ### Key Takeaway
>
> Map each delivery control once to all the standards it satisfies; generate evidence from pipelines, policies and release records rather than from screenshots; keep that evidence tamper-evident and retained for the audit period; produce attestations from the same evidence; and show auditors how continuous delivery controls each change more reliably than periodic approvals.

<a id="sec-control-mapping"></a>

## 22.1 Mapping Delivery Controls to Standards

Most organizations face several standards and regulations at once, each with its own wording for similar requirements. Mapping delivery controls to all of them once, rather than answering each separately, saves effort and reveals gaps. <a href="#fig-22-1">Figure 22.1</a> shows one delivery control mapped to several standards.



<a id="fig-22-1"></a>

![One delivery control mapped to several standards](../../assets/diagrams/rendered/ch22-control-mapping.png)

*Figure 22.1: One delivery control mapped to several standards*



<a id="sec_22_1_1"></a>

### 22.1.1 The Standards That Touch Delivery

**Definition.** Delivery-relevant standards are the frameworks, regulations and contractual requirements that contain obligations for how software is designed, built, tested, released and maintained.

**Purpose.** Knowing which standards apply defines the scope of compliance work for the delivery system.

**What it includes.** Secure development frameworks such as NIST <span data-source="nist-2022-secure-software-development">SSDF</span>; information security management standards such as <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> with its Annex A controls 8.25 to 8.31, together with 8.4, 8.32 and 8.33; sector requirements such as <span data-source="pci-dss-4-0-1">PCI DSS</span> requirement 6; product regulations such as the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>; procurement requirements such as secure development attestations; and customer contracts.

**Why it is needed.** Without a clear list, teams receive requests from each auditor separately and cannot see which controls serve which obligations.

ISO/IEC 27001:2022 Annex A groups secure development into a compact set of controls: secure development life cycle (8.25), application security requirements (8.26), secure system architecture and engineering principles (8.27), secure coding (8.28), security testing in development and acceptance (8.29), outsourced development (8.30) and separation of development, test and production environments (8.31). Three further controls also govern delivery: access to source code (<a href="ch08-dynamic-interactive-and-api-testing.md#sec-fuzzing">8.4</a>), change management (8.32) and test information (8.33). PCI DSS requirement 6 covers similar ground with more prescriptive detail for payment environments. The SSDF provides a vocabulary that most of these map to.

AI adds three references for teams that build or embed models. <span data-source="nist-2024-secure-software-development">NIST SP 800-218A</span>, published in July 2024, is an SSDF community profile for generative AI and dual-use foundation models; it adds AI-specific practices, tasks and considerations to SSDF 1.1 for producers of AI models, producers of AI systems that use them and acquirers of those systems. <span data-source="iso-iec-42001">ISO/IEC 42001</span> sets requirements for an AI management system. The <span data-source="eu-regulation-2024-1689">EU AI Act</span> places obligations on providers and deployers of high-risk AI systems, with the main obligations for Annex III systems applying from 2 December 2027. For delivery teams that embed third-party models in their features, SP 800-218A is closest to daily practice, and it fits the common control set as additional tasks under existing SSDF practices rather than as a separate framework.

<a id="sec_22_1_2"></a>

### 22.1.2 A Common Control Set

**Definition.** A common control set is a single list of the organization’s own delivery controls, each mapped to the external requirements it satisfies.

**Purpose.** A common control set lets one control and one body of evidence satisfy many requirements.

**What it includes.** Control statements in the organization’s own words; owners; the implementation, such as a policy, pipeline step or template; the evidence produced; and mappings to <span data-source="nist-2022-secure-software-development">SSDF</span> practices, <span data-source="iso-iec-27001">ISO/IEC 27001</span> controls, <span data-source="pci-dss-4-0-1">PCI DSS</span> requirements, CRA essential requirements and customer clauses.

**Why it is needed.** Answering each standard separately multiplies work and produces inconsistent descriptions of the same control.

[Section 15.5.2 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_5_2) describes the common control framework at enterprise level. For delivery, the control set is usually small, a few dozen controls, because many requirements collapse into the same practices: reviewed changes, protected branches, scanned dependencies, signed builds, separated environments, managed vulnerabilities. The policy repository of [Chapter 17](ch17-policy-as-code-and-guardrails.qmd) is a natural home for the mapping, because many controls are implemented there.

Control statements should be written so that a test can show whether they hold. “Changes are reviewed” is hard to test; “every change merged to a protected branch of an in-scope repository has at least one approving review by someone other than the author” can be tested with a query over the evidence store. Writing controls in this testable form from the start makes the continuous monitoring of <a href="#sec-pipeline-evidence">Section 22.3</a> a matter of turning each statement into a query, and gives auditors an unambiguous description of what the organization claims.

<a id="sec_22_1_3"></a>

### 22.1.3 Mapping at the Right Level

**Definition.** Mapping granularity is the level of detail at which delivery controls are linked to external requirements.

**Purpose.** The right granularity makes mappings useful for audits without becoming unmaintainable.

**What it includes.** Mapping each control to specific requirement identifiers, not to whole sections; noting partial coverage explicitly; recording the rationale for each mapping; and reviewing mappings when standards change.

**Why it is needed.** Mappings that are too coarse hide gaps; mappings that are too fine become a project of their own.

Partial coverage is the most important thing to record. A branch protection control may satisfy most of a change management requirement but not its requirement to confirm security after significant changes. Writing “partial” with the missing element makes the gap visible and assignable, instead of letting a mapping imply more than the control delivers.

<a id="sec_22_1_4"></a>

### 22.1.4 Gaps and Overlaps

**Definition.** Gap analysis identifies external requirements not covered by any delivery control; overlap analysis identifies controls that serve no requirement or duplicate others.

**Purpose.** Gap and overlap analysis directs investment to missing controls and removes waste.

**What it includes.** A matrix of requirements against controls; requirements with no or partial coverage; controls with no mapped requirement and no clear risk rationale; and a plan for each gap.

**Why it is needed.** Organizations often over-invest in controls that auditors notice and under-invest in controls that matter but are rarely examined.

Controls without a mapped requirement are not necessarily waste. Some controls exist because of the organization’s own threat model, such as <span data-source="slsa-spec">SLSA</span> Build Level 3 for tier 1 services, which no standard yet requires. The analysis should distinguish these from genuinely redundant controls, such as two scanners producing the same findings.

Gap analysis should also look at scope. A control may be implemented perfectly in checkout but not in the services of an acquired business, in mobile app builds or in firmware pipelines. Mapping each control to the systems where it is implemented, not only to the requirements it meets, shows where a requirement is covered for some products and not others. The retailer’s failure scenarios in earlier chapters, from the imported gift card repository in <a href="ch15-securing-the-ci-cd-system.md#sec-securing-cicd">Chapter 15</a> to the loyalty batch job in Chapter 18, are all scope gaps of this kind.

<a id="sec_22_1_5"></a>

### 22.1.5 Keeping Mappings Current

**Definition.** Mapping maintenance is the process of updating control mappings as standards, regulations and the delivery system change.

**Purpose.** Current mappings keep compliance claims true.

**What it includes.** Owners for each standard; monitoring of new versions and regulatory guidance; review of mappings when controls change; versioning of the mapping; and change records.

**Why it is needed.** Standards are revised, regulations gain implementing acts and harmonized standards, and delivery controls evolve; stale mappings lead to failed audits or false assurance.

The CRA is a current example. Its essential requirements are being supported by harmonized standards that will give a presumption of conformity, and guidance continues to appear. The Commission published CRA guidance in July 2026, on scope, support periods, conformity assessment and reporting; mappings should be checked against it. A mapping written in 2025 will need revision as harmonized standards are published. Assigning an owner for each regulation and reviewing the mapping at least twice a year keeps up with such changes.

**Example.** The reference retailer’s product security team built a common control set of 42 delivery controls for checkout and its products, each mapped to <span data-source="nist-2022-secure-software-development">SSDF</span> practices, <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> Annex A, <span data-source="pci-dss-4-0-1">PCI DSS</span> requirement 6 and the CRA essential requirements. The mapping lived in the policy repository next to the policies that implemented 27 of the controls. Gap analysis found five requirements with partial coverage, including the confirmation of security requirements after significant changes in PCI DSS 6.5.2, and four controls with no external mapping, all retained for risk reasons.

> [!WARNING]
>
> ### Common Pitfall
>
> One spreadsheet per auditor. Each standard has its own spreadsheet, maintained by different people, describing the same controls in different words. Answers diverge and gaps hide between them. Maintain one control set mapped to all standards, and generate auditor views from it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a base framework for the common control set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Organization’s own controls only | Mature governance; few external standards | Fits practice; mappings built from scratch |
> | NIST SSDF as backbone | Software-focused organization; US customers | Widely recognized; needs mapping to ISO and sector rules |
> | ISO/IEC 27001 Annex A as backbone | Certified ISMS in place | Fits existing audits; less detail for software delivery |

<a id="sec-cra-conformity"></a>

## 22.2 CRA Conformity for Products With Digital Elements

The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> sets horizontal cybersecurity requirements for products with digital elements placed on the EU market. Its main obligations apply from 11 December 2027; vulnerability and incident reporting has applied since 11 September 2026. This section describes what conformity means for the delivery system. <a href="#fig-22-2">Figure 22.2</a> shows CRA conformity built from delivery evidence.



<a id="fig-22-2"></a>

![CRA conformity built from delivery evidence](../../assets/diagrams/rendered/ch22-cra-conformity.png)

*Figure 22.2: CRA conformity built from delivery evidence*



<a id="sec_22_2_1"></a>

### 22.2.1 Scope and Classification

**Definition.** CRA scope covers products with digital elements, meaning software or hardware products and their remote data processing solutions, made available on the EU market; classification determines whether a product is a default product, an important product of class I or II, or a critical product.

**Purpose.** Classification determines the conformity assessment route and the evidence needed.

**What it includes.** An inventory of products with digital elements; checking each against the lists of important and critical products; identifying exclusions, such as products covered by sector regulations; and recording the classification and its rationale.

**Why it is needed.** The obligations, including whether third-party assessment is required, depend on the classification.

Most consumer products fall into the default category, for which the manufacturer can perform a self-assessment. Products with specific security functions, such as password managers or certain smart home security devices, fall into important classes with stricter routes. The classification should be made carefully and reviewed with legal advice, because it determines the rest of the conformity effort.

<a id="sec_22_2_2"></a>

### 22.2.2 Essential Requirements

**Definition.** The CRA essential requirements, set out in Annex I, are the cybersecurity properties a product must have and the vulnerability handling processes a manufacturer must operate.

**Purpose.** The essential requirements define what conformity must demonstrate.

**What it includes.** Part I, product properties such as no known exploitable vulnerabilities at release, secure by default configuration, protection from unauthorized access, confidentiality and integrity of data, minimization of attack surface and security updates; and Part II, vulnerability handling, such as identifying and documenting components including an SBOM, addressing vulnerabilities without delay, regular testing, coordinated disclosure policy and secure distribution of updates.

**Why it is needed.** Conformity assessment, the CE marking and market access depend on meeting these requirements.

Most Part II requirements correspond directly to chapters of this book: the SBOM to [Chapter 14](ch14-sbom-vex-and-transparency.qmd), vulnerability handling to [Chapter 20](ch20-vulnerability-management-for-software.qmd), coordinated disclosure to [Chapter 21](ch21-product-security-incident-response-and-disclosure.qmd), secure update distribution to <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>. Part I requirements depend on design and testing, covered in Parts I and II. A delivery organization that has implemented these practices has most of the evidence; what remains is to organize it as technical documentation.

The requirement to place products on the market without known exploitable vulnerabilities deserves particular attention, because it ties the release decision directly to vulnerability management. A release gate checks the SBOM of each product release against known exploited vulnerabilities and open findings in the Act category of <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>. Exploitable but not yet exploited vulnerabilities in the product also block the release unless a VEX statement shows that they are not exploitable, because Annex I asks for no known exploitable vulnerabilities, which is broader than known exploited. Described in Chapters <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">19</a> and <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">20</a>, this gate turns the requirement into a pipeline control with evidence for every release. Exceptions, if any, need a documented rationale in the technical file.

<a id="sec_22_2_3"></a>

### 22.2.3 Technical Documentation

**Definition.** CRA technical documentation is the set of documents that demonstrates how a product meets the essential requirements, kept available for market surveillance authorities.

**Purpose.** Technical documentation is the basis of the conformity assessment and of any later inquiry by authorities.

**What it includes.** A description of the product and its intended purpose; design and development information, including system architecture; the cybersecurity risk assessment; how each essential requirement is met; the SBOM; vulnerability handling processes; test reports; the support period; and the EU declaration of conformity.

**Why it is needed.** The documentation must be kept for at least ten years after the product is placed on the market or for the support period, whichever is longer.

Technical documentation is easiest to maintain if it is generated, as far as possible, from the delivery system. The threat model and risk assessment live in the repository; the SBOM and provenance come from the build; test reports come from the pipeline; vulnerability handling records come from the findings store and PSIRT case records. A documentation build that assembles these per release produces a current technical file without a separate writing project.

<a id="sec_22_2_4"></a>

### 22.2.4 Conformity Assessment Routes

**Definition.** A conformity assessment route is the procedure used to demonstrate that a product meets the essential requirements, such as internal control, EU-type examination by a notified body, or full quality assurance.

**Purpose.** Choosing the right route determines who assesses the product and what evidence they need.

**What it includes.** Internal control for default products; harmonized standards or certification schemes that can simplify assessment for important class I products; third-party assessment for important class II products; and European cybersecurity certification for critical products where a delegated act requires it.

The conformity route depends on the product’s class, as the table summarizes.

<a id="tbl-22-1"></a>



Table 22.1: Cyber Resilience Act conformity routes by product class

| Product class | Route |
|:---|:---|
| Default | Internal control by the manufacturer |
| Important, class I | Internal control simplified by harmonized standards or certification schemes; otherwise third-party assessment |
| Important, class II | Third-party assessment |
| Critical | European cybersecurity certification where a delegated act requires it; otherwise third-party assessment as for class II |



**Why it is needed.** Placing a product on the market without the correct assessment is a breach of the regulation.

For default products under internal control, the manufacturer assesses itself, but the assessment must still be documented and defensible. Using harmonized standards, once available, gives a presumption of conformity and reduces argument about interpretation. Building the delivery evidence now, ahead of the main application date, avoids a rush in 2027.

<a id="sec_22_2_5"></a>

### 22.2.5 Obligations Across the Support Period

**Definition.** Ongoing CRA obligations are the manufacturer’s duties after placing a product on the market, including vulnerability handling, security updates and reporting throughout the support period.

**Purpose.** Ongoing obligations ensure that products remain secure while in use.

**What it includes.** Security updates for the support period; free security updates where technically feasible; keeping updates available for a period after release; reporting under Article 14; and updating technical documentation when the product changes.

**Why it is needed.** Conformity at release is not enough; a product that stops receiving security fixes becomes non-compliant.

The delivery system must therefore keep working for old product versions. Firmware branches, toolchains and signing infrastructure must remain usable; vulnerability monitoring must continue to cover components of every supported version. The retailer’s six-year support period for the kitchen scales is a planning constraint for its platform team, not only a statement in a declaration.

**Example.** The reference retailer classified the kitchen scales and the loyalty mobile app as default products with digital elements, with internal control as the conformity route, after review with its legal team. A documentation build assembled, per firmware release, the risk assessment from the threat model repository, the SBOM and provenance, test reports from the pipeline, the vulnerability handling procedure and PSIRT records. A gap review against Annex I found three items to strengthen, including documented secure-by-default settings for the scales’ companion app.

<a id="sec_22_2_6"></a>

### 22.2.6 Product Liability for Software

**Definition.** Product liability for software makes the manufacturer of a product with software liable, without proof of fault, for damage caused by a defect in that software.

**Purpose.** It adds a civil-law consequence to the security and update duties that the CRA sets as product requirements.

**What it includes.** The revised Product Liability Directive, (EU) 2024/2853, had to be transposed by 9 December 2026 and applies to products placed on the market after that date. Software is a product, however it is supplied, including software as a service. Free and open-source software developed or supplied outside a commercial activity is excluded. A product is defective when it does not provide the safety a person may expect, and the Directive names a lack of security updates and non-compliance with cybersecurity requirements as relevant circumstances. Manufacturers remain liable for updates they supply or should have supplied. Damage includes death, personal injury, including recognised psychological harm, damage to property and the destruction or corruption of data not used for professional purposes. Damage to the defective product itself and to property used exclusively for professional purposes is excluded. Courts can order disclosure of evidence, and defectiveness is presumed in some cases, such as when the manufacturer fails to disclose. Claims expire ten years after the product was placed on the market, or 25 years for latent personal injury.

**Why it is needed.** Under the old Directive, software was rarely treated as a product, and victims had to prove fault. Now a missing security update can found a claim without proof of negligence. Organizations that sell software or devices with software must keep their delivery evidence for at least as long as claims can be made.

For delivery, the consequences are practical. The evidence of <a href="#sec-pipeline-evidence">Section 22.3</a> becomes the defence: it shows which version was released, which vulnerabilities were known and when updates were offered. The support period declared under the CRA defines how long updates are expected. Components from suppliers need contracts that pass liability back where their defect caused the damage.

**Example.** The reference retailer sells own-brand smart scales and a mobile app for its loyalty programme. Its legal team classified the scales’ firmware and the app as products under the new Directive. The delivery team extended the retention of release evidence for these two products from 13 months to eleven years after the last unit of each release is placed on the market: the ten-year expiry, which counts from each unit, not from the release date, plus time for proceedings already started. A scale sold three years after its firmware release is exposed until three years later than one sold on release day. Retention was set from the liability period, not from the storage budget. The supplier contract for the scales’ firmware was amended to cover security updates for the declared support period.

> [!WARNING]
>
> ### Common Pitfall
>
> CRA as a document project. The organization hires consultants to write a technical file once, disconnected from the delivery system. The file is outdated by the next release. Generate as much of the technical documentation as possible from the repositories and pipelines, per release.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how CRA technical documentation is produced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Written manually per product | Few, rarely changing products | Simple start; goes stale quickly |
> | Generated per release from delivery evidence | Frequent releases; mature pipelines | Current and consistent; tooling investment |
> | Hybrid: generated evidence, written narrative | Most manufacturers | Balances effort and readability; narrative needs review per release |

<a id="sec-pipeline-evidence"></a>

## 22.3 Evidence From Pipelines

The delivery system already records almost everything an auditor needs. The work is to collect it, keep it trustworthy and present it in a form auditors can use. <a href="#fig-22-3">Figure 22.3</a> shows pipeline evidence gathered in one evidence store.



<a id="fig-22-3"></a>

![Pipeline evidence gathered in one evidence store](../../assets/diagrams/rendered/ch22-evidence-store.png)

*Figure 22.3: Pipeline evidence gathered in one evidence store*



<a id="sec_22_3_1"></a>

### 22.3.1 Evidence as a By-Product

**Definition.** By-product evidence is audit evidence generated automatically by the systems that perform controls, rather than prepared separately for an audit.

**Purpose.** By-product evidence reduces audit effort and reflects what actually happened.

**What it includes.** Pull request reviews and approvals; branch ruleset configurations and change history; pipeline run logs; scan results; signed attestations and provenance; policy decision logs; release records; and vulnerability and PSIRT records.

**Why it is needed.** Evidence prepared for an audit shows how things should work; by-product evidence shows how they did work, for every change.

The shift is from sampling to population. A manual audit samples a few changes and asks for screenshots. With by-product evidence, every change has a record, and the auditor can sample from a complete population or test all of it with a query. This is more convincing and, once set up, far less work.

<a id="sec_22_3_2"></a>

### 22.3.2 Collecting and Normalizing Evidence

**Definition.** Evidence collection gathers records from source control, pipelines, registries, policy engines and trackers into a store where they can be queried and retained.

**Purpose.** Collection brings scattered records together and protects them from loss.

**What it includes.** Connectors or exports from each system; a common schema with change, service, control, time and result; links between records, such as from a release record to its pull request and attestations; and indexes for querying.

**Why it is needed.** Records left in each tool are subject to its retention limits, access controls and formats, and cannot be correlated easily.

The release record introduced in [Chapter 19](ch19-secure-release-deployment-and-runtime-feedback.qmd) is the natural spine of the evidence store. Each release record links to the pull requests, reviews, scans, attestations and policy decisions for that release. An auditor who starts from a production deployment can follow the links back to the code review and forward to the runtime state.

Normalization does not mean copying everything. Large artefacts, such as full logs and images, can stay in their original stores if their integrity is protected and the evidence store keeps references and hashes. What the evidence store must hold itself are the facts an auditor tests: who reviewed what, which checks passed, which policy decision was made, which digest was deployed and when. Keeping these facts small and structured makes them cheap to retain for many years.

<a id="sec_22_3_3"></a>

### 22.3.3 Integrity and Retention

**Definition.** Evidence integrity is the assurance that records have not been altered or deleted; retention is the period for which records are kept.

**Purpose.** Integrity and retention make evidence trustworthy and available for the whole audit period.

**What it includes.** Append-only or write-once storage; signatures or hashes for records; access controls separating those who perform controls from those who can change evidence; retention periods matching the longest applicable requirement; and tests that evidence can be retrieved.

**Why it is needed.** Evidence that the audited team could alter has little value, and evidence deleted by default tool retention before the audit is useless.

Retention periods vary. A <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment typically looks back over the period since the previous assessment. PCI DSS requirement 10.5.1 asks for audit log history of at least twelve months, three of them immediately available; the CRA requires technical documentation for at least ten years; customer contracts may add their own terms. Default retention in many source control and pipeline platforms is much shorter, often 90 days for logs. The failure scenario in <a href="#sec-compliance-worked-example">Section 22.6</a> shows what happens when this is missed.

<a id="sec_22_3_4"></a>

### 22.3.4 Continuous Control Monitoring

**Definition.** Continuous control monitoring evaluates whether controls are operating as intended on an ongoing basis, using automated checks over the evidence.

**Purpose.** Continuous monitoring detects control failures between audits and gives management current assurance.

**What it includes.** Queries that test each control over its population, such as “every production deployment had a reviewed pull request”; dashboards of control health; alerts on failures; and reports for management and auditors.

**Why it is needed.** Point-in-time audits miss control failures that occur and are corrected between audits, as well as those that persist.

Continuous monitoring turns compliance from an annual event into a property of the system. It also changes the conversation with auditors: instead of proving that controls worked on sampled dates, the organization shows the results of its own monitoring and invites the auditor to test the monitoring.

<a id="sec_22_3_5"></a>

### 22.3.5 Presenting Evidence to Auditors

**Definition.** Evidence presentation is the way in which evidence is made available to auditors so they can test it efficiently and independently.

**Purpose.** Good presentation lets auditors rely on the evidence and reduces back-and-forth.

**What it includes.** Read-only access to the evidence store or exports; documentation of the schema and collection process; walk-throughs of the controls and pipelines; the control mapping; and sample queries.

**Why it is needed.** Auditors unfamiliar with modern delivery systems may not know where to look or how to judge automated evidence.

Auditors need to trust the evidence pipeline itself. Showing how records are collected, how integrity is protected and how the collection is monitored, ideally with the auditor’s own sample traced end to end, builds that trust. Once established, it carries over from audit to audit.

**Example.** The reference retailer built an evidence store fed by source control, the pipelines, the registry, the policy engines and the findings store, with release records linking them. Records were written to write-once storage. Operational evidence was kept 13 months; release evidence and technical documentation of the scales and the loyalty app, eleven years after the last unit of each release was placed on the market. Continuous monitoring ran 18 control queries daily, such as reviewed changes for every production deployment and signature verification for every tier 1 image, with a dashboard reviewed monthly by the product security lead.

> [!WARNING]
>
> ### Common Pitfall
>
> Evidence in the tool, deleted by the tool. The organization relies on pipeline logs and pull request histories kept by its platforms, and discovers at audit time that logs older than 90 days are gone. Export evidence to storage you control, with retention set to the longest requirement.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how auditors access evidence.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Prepared evidence packs | Auditor unfamiliar with automation | Familiar; effort per audit; sample bias |
> | Exports from the evidence store | Moderate trust established | Less effort; auditors test complete populations |
> | Read-only query access | Long auditor relationship; mature store | Least effort; auditors test independently; requires training |

<a id="sec-attestations"></a>

## 22.4 Secure Development Attestations

Customers and public buyers often ask suppliers to attest that their software is developed securely. An attestation is a formal statement, often signed by an officer of the company, that carries legal weight. It should be backed by evidence, not by hope. <a href="#fig-22-4">Figure 22.4</a> shows attestation backed by evidence from the delivery system.



<a id="fig-22-4"></a>

![Attestation backed by evidence from the delivery system](../../assets/diagrams/rendered/ch22-attestation.png)

*Figure 22.4: Attestation backed by evidence from the delivery system*



<a id="sec_22_4_1"></a>

### 22.4.1 What Attestations Are

**Definition.** A secure development attestation is a formal statement by a software producer that its development practices meet a defined set of secure development requirements.

**Purpose.** Attestations give customers assurance about practices they cannot inspect directly.

**What it includes.** The requirements attested to, often derived from NIST <span data-source="nist-2022-secure-software-development">SSDF</span>; the scope of products; the signatory; exceptions or plans of action; and supporting evidence available on request.

**Why it is needed.** Software buyers, especially in the public sector, need a basis to trust their suppliers’ development practices; many contracts and some procurement rules ask for it.

The CISA Secure Software Development Attestation Form was required for software sold to US federal agencies until January 2026. OMB memorandum M-26-05 made it optional; agencies may still request it under a risk-based approach. It asks producers to attest to practices such as secure development environments, trusted source code supply chains, provenance for internal and third-party components, and vulnerability management. Similar requests appear in private contracts, many of them still adapted from the same form.

<a id="sec_22_4_2"></a>

### 22.4.2 Backing Attestations With Evidence

**Definition.** Evidence-backed attestation means that each statement in an attestation is linked to controls and evidence that demonstrate it.

**Purpose.** Evidence protects the signatory and makes the attestation meaningful.

**What it includes.** A mapping from each attestation statement to controls in the common control set; evidence references; known exceptions with remediation plans; and review by product security and legal before signature.

**Why it is needed.** An attestation signed without evidence exposes the signatory and the company to legal risk if it turns out to be untrue.

Because the attestation requirements largely follow the <span data-source="nist-2022-secure-software-development">SSDF</span>, the common control set of <a href="#sec-control-mapping">Section 22.1</a> already maps to them. Producing an attestation becomes a matter of checking coverage and evidence for the products in scope, noting any gaps honestly, and obtaining the signature. The same evidence answers follow-up questions from customers.

The signatory needs a short, readable summary rather than the full mapping. A one-page brief per attestation, listing each statement, the controls that support it, the evidence available and any declared gaps, lets an executive sign with understanding. Keeping these briefs with the signed attestations also helps when a customer asks, months later, how a particular statement was supported.

<a id="sec_22_4_3"></a>

### 22.4.3 Machine-Readable Attestations

**Definition.** Machine-readable attestations are signed statements about software artefacts, such as <span data-source="slsa-spec">SLSA</span> provenance or SBOM attestations, that tools can verify automatically.

**Purpose.** Machine-readable attestations let customers verify claims about specific artefacts, not only about practices in general.

**What it includes.** Provenance attestations for builds; SBOM and VEX attestations; test and scan attestations; signing with identities customers can verify; and publication alongside artefacts.

**Why it is needed.** A practice-level attestation says that the producer generally builds securely; an artefact-level attestation says how this particular artefact was built.

[Chapter 13](ch13-build-integrity-and-provenance.qmd) described provenance and signing for internal use. Offering the same attestations to customers, for example with the loyalty app SDK or firmware images, lets them apply their own verification policies. Over time, artefact-level attestations are likely to complement or replace parts of practice-level forms.

<a id="sec_22_4_4"></a>

### 22.4.4 Supplier Attestations

**Definition.** Supplier attestations are attestations the organization requests from its own software suppliers.

**Purpose.** Supplier attestations extend assurance to the organization’s own supply chain.

**What it includes.** Attestation requirements in contracts; acceptance of standard forms; evidence requests for critical suppliers; tracking of received attestations; and follow-up on exceptions.

**Why it is needed.** The organization’s products and services depend on supplier software; its own attestations and CRA obligations include components from suppliers.

The retailer’s supplier requirements in [Chapter 11](ch11-software-supply-chain-threats.qmd) included SSDF-aligned attestations from its 14 critical delivery suppliers. Tracking these in the same system as its own controls lets the organization see where its assurance depends on suppliers and where supplier gaps create risk.

<a id="sec_22_4_5"></a>

### 22.4.5 Honest Exceptions

**Definition.** Exceptions in attestations are requirements the producer does not fully meet, declared with a plan of action and milestones.

**Purpose.** Honest exceptions preserve the credibility of the attestation and give customers accurate information.

**What it includes.** A clear statement of the gap; compensating controls; a remediation plan with dates; and updates as the plan progresses.

**Why it is needed.** Overstated attestations are discovered eventually, through incidents or audits, with far worse consequences than declared gaps.

Most buyers accept plans of action for genuine gaps, particularly when the producer shows progress. What they do not accept is discovering that an attested practice never existed. A culture where the product security team can tell the signatory “we cannot attest to this yet” without pressure to sign anyway is part of a sound attestation process.

**Example.** The reference retailer was asked by a public sector partner integrating the loyalty SDK for an attestation based on the CISA form. The product security team mapped each statement to the common control set and found evidence for all but one: provenance for third-party components of the SDK was complete for direct dependencies but not yet verified for all transitive ones. The attestation was signed by the CTO with that item declared as a plan of action due within two quarters, and <span data-source="slsa-spec">SLSA</span> provenance attestations were published with each SDK release.

> [!WARNING]
>
> ### Common Pitfall
>
> Sign first, check later. An attestation arrives with a sales deadline and is signed by an executive without checking the evidence. A later incident reveals that an attested practice was missing. Route every attestation through product security with evidence mapping, and declare gaps as plans of action.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what to offer customers as assurance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Practice-level attestation form | Procurement requirement; broad scope | Standardized; general claims |
> | Artefact-level attestations | Technical customers; distributed artefacts | Verifiable per artefact; customers need tooling |
> | Both, from the same evidence | Products sold to demanding customers | Strongest assurance; maintenance of both |

<a id="sec-auditing-cd"></a>

## 22.5 Auditing Continuous Delivery

Many audit approaches were designed for infrequent, manually approved releases. Continuous delivery, with many small changes each day, can look to an auditor like the absence of control. This section describes how to show that it is the opposite. <a href="#fig-22-5">Figure 22.5</a> shows segregation of duties in automated delivery.



<a id="fig-22-5"></a>

![Segregation of duties in automated delivery](../../assets/diagrams/rendered/ch22-segregation.png)

*Figure 22.5: Segregation of duties in automated delivery*



<a id="sec_22_5_1"></a>

### 22.5.1 The Auditor’s Concerns

**Definition.** Auditor concerns about continuous delivery are the doubts auditors commonly raise about frequent, automated releases, such as lack of segregation of duties, lack of approval and lack of testing.

**Purpose.** Understanding these concerns allows the organization to address them directly.

**What it includes.** Concerns that developers can deploy their own code to production; that no one approves changes; that automated tests replace human testing; that emergency changes bypass controls; and that evidence is hard to sample.

Each auditor concern has an answer in an automated delivery system, as the table shows.

<a id="tbl-22-2"></a>



Table 22.2: Auditor concerns and how an automated delivery system answers them

| Concern | Answer | Evidence |
|:---|:---|:---|
| Developers deploy their own code | Required review by someone other than the author; deployment only from pipelines | Branch rulesets, review records |
| No one approves changes | Approval on the pull request and, for some classes, on the release | Approval records per change |
| Tests replace human testing | Risk-based human testing alongside automated tests | Test plans, penetration test reports |
| Emergency changes bypass controls | Emergency path through the same pipelines with after-the-fact review | Break-glass logs and reviews |
| Evidence is hard to sample | Queries over complete populations | Continuous control monitoring results |



**Why it is needed.** Unaddressed concerns lead auditors to recommend change boards and release windows that slow delivery without improving control.

Most concerns stem from the assumption that control requires a human gate between development and production. The answer is to show where the controls are in the automated path and that they apply to every change, which a periodic human gate cannot guarantee.

<a id="sec_22_5_2"></a>

### 22.5.2 Segregation of Duties in Automated Delivery

**Definition.** Segregation of duties in continuous delivery means that no single person can make and release a change to production without independent review, enforced by the platform rather than by procedure.

**Purpose.** Segregation prevents fraud and errors from being introduced by a single person.

**What it includes.** Required reviews by someone other than the author; branch rulesets that prevent bypass; deployment only from protected branches through pipelines; no direct production access for developers; and monitoring of ruleset changes and break-glass use.

**Why it is needed.** Segregation of duties is a core requirement in financial and payment standards; continuous delivery must satisfy it differently from traditional approvals.

The controls of [Chapter 15](ch15-securing-the-ci-cd-system.qmd) and the release approvals of <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> provide this. The key evidence is that the platform enforces them: the ruleset configuration, its change history and a query showing that every production deployment had a reviewer other than the author. That is stronger than a signature on a change form, because it cannot be skipped.

<a id="sec_22_5_3"></a>

### 22.5.3 Emergency Changes

**Definition.** Emergency changes are changes made outside the normal process to restore service or address urgent security issues.

**Purpose.** A controlled emergency path allows urgent action while preserving accountability.

**What it includes.** A defined emergency path through the same pipelines with reduced but not absent review; break-glass access with time limits and alerts; retrospective review within a set period; and metrics on emergency change frequency.

**Why it is needed.** Emergency paths that bypass the delivery system entirely are where most control failures occur.

In a mature delivery system, most emergencies use the normal pipeline, because it is fast enough. Retrospective review of each emergency change, and a trend of emergency change frequency, give auditors confidence that the path is used rarely and properly.

Break-glass access deserves its own monitoring. Each use should raise an alert to the security operations team and the service owner, record who used it and why, and expire automatically after a short period. A monthly review of break-glass events, comparing them with incidents and emergency change records, shows whether the path is used only when needed and whether any use lacked a corresponding emergency.

<a id="sec_22_5_4"></a>

### 22.5.4 Testing Controls Over Populations

**Definition.** Population testing is the evaluation of a control across all relevant transactions, such as all production deployments in a period, rather than a sample.

**Purpose.** Population testing gives stronger assurance than sampling and uses the evidence store’s capabilities.

**What it includes.** Queries over complete populations; exceptions listed and explained; reconciliation of populations, such as deployments seen in clusters against release records; and auditor re-performance of queries.

**Why it is needed.** Sampling a handful of changes from thousands gives limited assurance; automated evidence makes complete testing possible.

Reconciliation is essential. If the evidence store lists 6,000 releases but the clusters ran images from 6,050 deployments, the 50 missing ones are exactly where a control may have been bypassed. Comparing runtime inventories with release records, as <a href="ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security">Chapter 18</a> does for images, closes this loop.

Population testing also changes what an exception means. In a sample, one missing review is a finding about a sampled change; in a population, it is a precise list of every change that lacked a review, with dates, authors and services. That list can be explained item by item, for example as emergency changes reviewed afterwards, and the remaining unexplained items show exactly where the control failed. Auditors generally find this more convincing than a clean sample.

<a id="sec_22_5_5"></a>

### 22.5.5 Working With Auditors Over Time

**Definition.** Auditor engagement is the ongoing relationship with internal and external auditors in which the organization explains its delivery controls and agrees on evidence.

**Purpose.** Engagement builds shared understanding and avoids surprises during audits.

**What it includes.** Early walk-throughs of new controls; agreement on evidence types and queries before the audit period; regular updates on changes; and joint review of findings.

**Why it is needed.** Auditors who first see a new delivery model during fieldwork tend to fall back on familiar requirements.

Internal audit is a natural ally. Involving it in the design of the evidence store and control queries produces evidence that internal audit trusts, which in turn helps external auditors rely on it.

**Example.** The reference retailer’s internal audit function reviewed the checkout delivery controls in a series of walk-throughs before the <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment period. It agreed on population queries for review, segregation of duties, signature verification and environment separation, and on a reconciliation of release records against cluster deployment events. In the first quarter, reconciliation found 12 deployments without release records, all from a batch job scheduler that bypassed the GitOps path; the scheduler was moved onto the standard path.

> [!WARNING]
>
> ### Common Pitfall
>
> Change board for the auditor. To satisfy an auditor, the organization reintroduces a weekly change board for all changes, while the real controls remain in the pipeline. Delivery slows and nothing improves. Walk the auditor through the automated controls and evidence instead, and agree on population tests.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how segregation of duties is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate release team | Infrequent releases; legacy systems | Familiar to auditors; slow; release team rubber-stamps |
> | Peer review enforced by platform | Continuous delivery; protected branches | Every change reviewed; requires ruleset protection |
> | Peer review plus targeted approvals | Regulated, high-risk changes | Strong and proportionate; classification logic needed |

<a id="sec-compliance-worked-example"></a>

## 22.6 Worked Example — PCI DSS Requirement 6 Evidence Without Manual Screenshots

**Context and constraints.** In the year before the programme, the reference retailer’s preparation for its <span data-source="pci-dss-4-0-1">PCI DSS</span> assessment of requirement 6 took about 30 person-days of engineering time. Engineers collected about 400 screenshots of pull requests, pipeline runs and scan results for sampled changes, and wrote narratives for the qualified security assessor. The assessor raised two findings: inconsistent evidence of code review for one service and no evidence that test data had been removed before production for another. The next assessment would cover a full year of continuous delivery at about 120 production deployments a week.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-22-3"></a>



Table 22.3: Options considered for producing PCI DSS Requirement 6 evidence

| Option | Approach | Main drawback |
|:---|:---|:---|
| Better screenshot process | Templates and a shared folder for screenshots | Still manual; sample-based; effort grows with volume |
| Compliance tool overlay | Third-party tool scraping platforms periodically | Faster; partial coverage; another system to trust |
| Evidence from the delivery system | Release records, evidence store, population queries, mapping to requirement 6 | Requires store, retention and auditor engagement |



**Outcome.** The retailer chose evidence from the delivery system. Each PCI DSS requirement 6 sub-requirement in scope was mapped to controls in the common control set and to evidence types and queries. Release records linked every deployment of in-scope services to pull request reviews, scans, signatures and test leftover checks. The assessor was given read-only access to exports from the evidence store, walked through the collection pipeline, and selected samples directly from complete populations, re-performing three of the population queries. <a href="#fig-22-6">Figure 22.6</a> shows the path from release records to assessor-tested evidence for requirement 6.



<a id="fig-22-6"></a>

![From release records to assessor-tested evidence for requirement 6](../../assets/diagrams/rendered/ch22-pci-evidence.png)

*Figure 22.6: From release records to assessor-tested evidence for requirement 6*



**Costs and measures.** Building the evidence store, the mappings and the queries took about 40 person-days of platform and product security time, reused for <span data-source="iso-iec-27001">ISO/IEC 27001</span> surveillance audits and CRA documentation. Preparation for the next assessment took about 8 person-days. The assessor sampled 25 changes from the release records and tested segregation of duties across all in-scope deployments. No findings were raised on requirement 6, and the previous two findings were closed.

**Failure scenario.** During preparation, the team found that pipeline run logs for the first three months of the assessment period had been deleted by the platform’s default 90-day retention, before the evidence store export was enabled for one group of repositories imported from the acquired chain. Release records and pull request data were intact, but scan results for those months were missing. The assessor accepted the release records with a compensating re-scan of the images still in production. The team added a control query that alerts when any in-scope repository’s evidence export is missing for more than a day.

> [!NOTE]
>
> ### Review Checklist — Compliance and Assurance for Delivery
>
> - □ Applicable standards and regulations for delivery are listed with owners.
> - □ One common control set maps delivery controls to all applicable requirements, with partial coverage marked.
> - □ Gaps and controls without mapped requirements are reviewed and decided.
> - □ CRA classification, essential requirements and technical documentation are addressed for each product.
> - □ Technical documentation is generated from delivery evidence per release where possible.
> - □ Evidence is collected from all delivery systems into tamper-evident storage with sufficient retention.
> - □ Continuous control monitoring tests controls over complete populations, with reconciliation against runtime.
> - □ Attestations are mapped to evidence, reviewed before signature and declare gaps honestly.
> - □ Segregation of duties and emergency changes are enforced and evidenced by the platform.
> - □ Auditors are engaged early, with agreed evidence and queries.

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Mapping delivery controls once to several standards avoids parallel compliance programmes.
- CRA conformity for products with digital elements can draw its technical documentation from delivery evidence.
- The delivery system already records almost everything an auditor needs; the work is to collect it, keep it trustworthy and present it.
- Secure development attestations can be offered at practice level, artefact level or both, from the same evidence.
- Continuous delivery can look like the absence of control to an auditor, so segregation of duties must be shown in the platform.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  Which framework should be the backbone of the common control set (<a href="#sec-control-mapping">Section 22.1</a>)?
2.  How should CRA technical documentation be produced (<a href="#sec-cra-conformity">Section 22.2</a>)?
3.  How should auditors access evidence from pipelines (<a href="#sec-pipeline-evidence">Section 22.3</a>)?
4.  What should be offered to customers as assurance about secure development (<a href="#sec-attestations">Section 22.4</a>)?
5.  In the <span data-source="pci-dss-4-0-1">PCI DSS</span> Requirement 6 evidence, why were some scan results missing, and how did the assessor accept the gap (<a href="#sec-compliance-worked-example">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act). Annex I and conformity assessment procedures. Official Journal of the European Union, 2024.
- Cybersecurity and Infrastructure Security Agency. *Secure Software Development Attestation Form*. CISA, 2024.
- ISO/IEC 27001:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements*. Annex A controls 8.25 to 8.31, with 8.4, 8.32 and 8.33.
- National Institute of Standards and Technology. *Secure Software Development Framework (SSDF) Version 1.1*, SP 800-218. 2022.
- Kim, G., Humble, J., Debois, P., Willis, J. and Forsgren, N. *The DevOps Handbook*. 2nd edition, IT Revolution, 2021.

<!-- /library -->

---

← [21. Product Security Incident Response and Disclosure](ch21-product-security-incident-response-and-disclosure.md) · [Contents](../../README.md) · [23. Measuring and Scaling Secure Delivery](ch23-measuring-and-scaling-secure-delivery.md) →
