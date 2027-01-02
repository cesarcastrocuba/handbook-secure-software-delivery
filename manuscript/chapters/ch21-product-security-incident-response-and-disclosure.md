← [20. Vulnerability Management for Software](ch20-vulnerability-management-for-software.md) · [Contents](../../README.md) · [22. Compliance and Assurance for Delivery](ch22-compliance-and-assurance-for-delivery.md) →

<a id="sec-psirt-disclosure"></a>

# 21. Product Security Incident Response and Disclosure

An organization that ships software to customers, whether as a mobile app, device firmware or a software development kit, has obligations that an organization running only its own services does not. Customers and partners run the vulnerable code on their own devices and in their own products; they need to learn about vulnerabilities, receive fixes and know what to do. Researchers who find flaws need a trusted place to report them. Regulators, under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, now require manufacturers of products with digital elements to report actively exploited vulnerabilities within hours. A product security incident response team (PSIRT) is the function that handles all of this. This chapter covers PSIRT services, coordinated vulnerability disclosure, advisories and CVE records, reporting under the CRA, and the hand-off to incident response. It extends the vulnerability management overview in [Section 13.6 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_6) and the customer disclosure practices in [Section 18.7.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch18-secure-software-design.md#sec_18_7_5); the operational incident response it hands off to is covered in the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch04-incident-response-readiness.md#sec-ir-readiness).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The organization ships apps, firmware, SDKs or other software that runs outside its own infrastructure.
> - External researchers report vulnerabilities in products, and nobody owns the response.
> - Customers or partners learn about vulnerabilities from the press rather than from advisories.
> - The organization is a manufacturer of products with digital elements under the Cyber Resilience Act.
> - It is unclear when a product vulnerability becomes an incident and who leads the response.

> [!TIP]
>
> ### Key Takeaway
>
> Establish a PSIRT with defined services, even as a small virtual team; publish a disclosure policy and handle reports on predictable timelines; issue clear advisories with CVE identifiers and machine-readable <span data-source="csaf-2-0">CSAF</span> documents; rehearse the CRA reporting timelines before they are needed; and agree in advance when a product vulnerability becomes an incident and how the PSIRT and the incident response team work together.

<a id="sec-psirt-services"></a>

## 21.1 PSIRT Services

A PSIRT is not the same as a security operations centre or a computer security incident response team. Its focus is the organization’s products and the people who use them, rather than the organization’s own infrastructure. This section describes what a PSIRT does and how to set one up at a size that fits. <a href="#fig-21-1">Figure 21.1</a> shows PSIRT services between reporters, product teams and customers.



<a id="fig-21-1"></a>

![PSIRT services between reporters, product teams and customers](../../assets/diagrams/rendered/ch21-psirt-services.png)

*Figure 21.1: PSIRT services between reporters, product teams and customers*



<a id="sec_21_1_1"></a>

### 21.1.1 What a PSIRT Is

**Definition.** A product security incident response team is the function that receives, assesses and coordinates the response to vulnerabilities in an organization’s products, and communicates with reporters, customers, partners and authorities about them.

**Purpose.** A PSIRT gives products a single, accountable owner for vulnerability response and disclosure.

**What it includes.** Intake of vulnerability reports; triage and coordination with product teams; communication with reporters; advisories and notifications; CVE assignment where the organization is a CVE numbering authority; regulatory reporting; and learning from cases.

**Why it is needed.** Without a PSIRT, product vulnerability reports land with whoever happens to receive them, and response depends on individual goodwill.

The FIRST <span data-source="first-psirt-services-framework">PSIRT Services Framework</span> describes the services a mature PSIRT offers, grouped into stakeholder ecosystem management, vulnerability discovery, triage, remediation, disclosure, and training and education. Few organizations need all of them on day one. The framework is useful as a checklist of what to decide, even if many services are initially performed by people with other roles.

<a id="sec_21_1_2"></a>

### 21.1.2 Scope: Which Products

**Definition.** PSIRT scope is the list of products and components for which the PSIRT takes responsibility.

**Purpose.** A clear scope tells reporters, product teams and customers what the PSIRT handles and what it does not.

**What it includes.** Products distributed to customers, such as apps, firmware and SDKs; services where the organization chooses to treat vulnerabilities as product issues, such as public APIs used by partners; open source projects the organization maintains; and boundaries with the internal vulnerability management of <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>.

**Why it is needed.** Vulnerabilities in distributed products require coordination and communication that internal service vulnerabilities do not, and products under the CRA carry legal obligations.

The distinction matters because the response differs. A vulnerability in an internal service is fixed and deployed by the organization; the fix reaches all users at once. A vulnerability in firmware or an app needs a release, a distribution channel, user action or automatic update, and communication so that users and partners know they must act. Public-facing services sit in between: the fix is deployed centrally, but customers may still need to know.

Open source projects maintained by the organization need explicit treatment. Their users are often unknown, their fixes are public the moment they are committed, and their maintainers may include people outside the organization. The PSIRT should agree with each project how reports are received, for example through private vulnerability reporting on the code hosting platform, and how fixes and advisories are coordinated, so that the project’s own process and the organization’s PSIRT do not contradict each other.

Features built on AI are inside that scope. A report that a product’s assistant can be made to reveal hidden context, or steered by text in a product review, reaches the PSIRT through the same channels as any other and follows the same timelines. Two points need deciding in advance: whether model behaviour without security impact, such as an off-topic or embarrassing answer, is in scope of the disclosure policy or goes to the product team, and how a fix that changes a prompt, a filter or a tool permission rather than shipping a release is recorded and announced. Where an AI system is high-risk under the <span data-source="eu-regulation-2024-1689">AI Act</span>, serious incidents have their own reporting route under Article 73, which the PSIRT should map next to the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>’s.

<a id="sec_21_1_3"></a>

### 21.1.3 Organization and Staffing

**Definition.** PSIRT organization is how the PSIRT function is staffed, where it sits and how it relates to product teams, product security and incident response.

**Purpose.** A suitable organization makes the PSIRT effective without creating an isolated team.

**What it includes.** A PSIRT lead; a virtual team drawn from product security specialists and product security champions; named contacts in each product team; an on-call rota for urgent cases; links to legal, communications and customer support; and a reporting line to the CISO or head of product security.

**Why it is needed.** A PSIRT needs both security expertise and deep product knowledge; neither security nor product teams alone have both.

For most organizations, a small core with a wider virtual team works best. The core owns process, intake and communication; product teams own analysis and fixes. The champions network from <a href="ch02-secure-development-programmes-and-maturity.md#sec-secure-development-programmes">Chapter 2</a> provides the product-side contacts, and the product security specialists provide triage expertise.

<a id="sec_21_1_4"></a>

### 21.1.4 Intake Channels

**Definition.** Intake channels are the ways in which vulnerability reports reach the PSIRT.

**Purpose.** Clear, well-known channels ensure that reports arrive at the right place quickly.

**What it includes.** A disclosure policy page; a <span data-source="rfc-9116">security.txt</span> file on websites; a dedicated email address with encryption support; the bug bounty platform; routes from customer support and partner managers; supplier and open source notifications; and internal discoveries by testing and fuzzing.

**Why it is needed.** Reports sent to the wrong address, such as general support, are often lost or answered with form replies that alienate researchers.

Customer support and partner management are often the forgotten channels. A customer who reports that “the scale accepts updates from anyone” through the support form has reported a vulnerability; a partner developer who mentions an odd behaviour of the SDK to their account manager may have too. Short training and a routing rule in the support tools prevent such reports from being closed as ordinary tickets.

<a id="sec_21_1_5"></a>

### 21.1.5 Case Management

**Definition.** PSIRT case management is the tracking of each product vulnerability from report to closure, with its status, decisions, communications and deadlines.

**Purpose.** Case management keeps every case moving, meets commitments to reporters and regulators, and leaves an auditable record.

**What it includes.** A case record linked to the findings store; acknowledgement, triage, fix and disclosure deadlines; communications log with reporters, partners and authorities; restricted access for embargoed details; and closure criteria including the advisory and lessons learned.

**Why it is needed.** Product cases often span weeks or months and involve several parties; without a record, deadlines slip and communications contradict each other.

<span data-source="iso-iec-30111">ISO/IEC 30111</span> describes vulnerability handling processes inside a vendor, and <span data-source="iso-iec-29147">ISO/IEC 29147</span> describes disclosure to the outside. The case record is where the two meet: each case shows the internal handling steps and the external communications side by side, which is exactly what an auditor or a regulator will ask to see.

**Example.** The reference retailer formed a virtual PSIRT for its products: the loyalty mobile app, the loyalty app SDK used by partners, the kitchen scales firmware and the public partner APIs. The core was one PSIRT lead and the product security specialists; each product team named a primary and a backup contact. Reports came from the bounty platform, a security contact in <span data-source="rfc-9116">security.txt</span>, customer support and partner managers. In its first year, the PSIRT handled 37 product reports, of which 9 were valid vulnerabilities, leading to 3 public advisories.

> [!WARNING]
>
> ### Common Pitfall
>
> The PSIRT mailbox nobody reads. A security contact address is published, but it forwards to a shared mailbox without an owner or rota. A researcher’s report waits six weeks, and the researcher publishes. Assign an owner and an on-call rota for the intake channel, and acknowledge every report within a published time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to staff the PSIRT.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Dedicated PSIRT team | Many products; high report volume | Expertise and focus; cost; risk of isolation from product teams |
> | Virtual team with a small core | Few products; moderate volume | Efficient; depends on product team availability |
> | Outsourced intake with internal handling | Very small organization | Covers intake; internal knowledge still needed for analysis |

<a id="sec-coordinated-disclosure"></a>

## 21.2 Coordinated Vulnerability Disclosure

Coordinated vulnerability disclosure (CVD) is the process by which a reporter and a vendor work together so that a fix is available before details of a vulnerability are published. It balances the vendor’s need for time against users’ right to know and researchers’ wish for recognition. <a href="#fig-21-2">Figure 21.2</a> shows the coordinated disclosure timeline from report to advisory.



<a id="fig-21-2"></a>

![Coordinated disclosure timeline from report to advisory](../../assets/diagrams/rendered/ch21-cvd-timeline.png)

*Figure 21.2: Coordinated disclosure timeline from report to advisory*



<a id="sec_21_2_1"></a>

### 21.2.1 The Disclosure Policy

**Definition.** A vulnerability disclosure policy is a public statement of how the organization receives and handles vulnerability reports, what it expects from reporters and what reporters can expect in return.

**Purpose.** The policy sets expectations on both sides and gives good-faith researchers confidence to report.

**What it includes.** Scope; how to report; what information to include; response timelines; safe harbour for good-faith research; disclosure timing expectations; recognition; and links to the bug bounty programme where one exists.

**Why it is needed.** Without a policy, researchers do not know whether reporting is welcome or risky, and the organization has no agreed basis for its response.

[Chapter 9](ch09-penetration-testing-bug-bounty-and-disclosure.qmd) described disclosure policies and bug bounty programmes from the testing side. For products, the policy should also say how the organization will notify customers and partners, and that it may share information with authorities as required by law, including under the CRA. The CRA itself requires manufacturers to have a coordinated vulnerability disclosure policy for their products.

<a id="sec_21_2_2"></a>

### 21.2.2 Response Timelines

**Definition.** Response timelines are the published and internal deadlines for acknowledging, triaging, fixing and disclosing reported vulnerabilities.

**Purpose.** Timelines make the response predictable for reporters and drive internal action.

**What it includes.** Acknowledgement within a few working days; triage outcome within a set period; regular status updates; a default disclosure deadline, often 90 days, with extensions by agreement; and faster timelines for actively exploited vulnerabilities.

**Why it is needed.** Researchers who hear nothing tend to publish; customers exposed to known but undisclosed vulnerabilities for long periods are harmed.

A 90-day default disclosure deadline has become a common reference point in the industry. Some fixes take longer, for example firmware that must pass certification. In such cases, early and honest communication with the reporter about the reason and the expected date usually secures an extension; silence does not.

Internally, the timelines should be tied to the remediation targets of <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a>. A product vulnerability classified as Act needs a fix in days, not in the 90 days the disclosure policy allows; the disclosure deadline is an outer limit agreed with the reporter, not a target for the fix. Separating the two prevents a team from treating the public deadline as the time available for work, and leaves room for partner coordination before publication.

<a id="sec_21_2_3"></a>

### 21.2.3 Working With Reporters

**Definition.** Reporter relations are the practices that make the collaboration between the PSIRT and the people who report vulnerabilities productive and respectful.

**Purpose.** Good relations encourage future reports and reduce the risk of uncoordinated disclosure.

**What it includes.** Prompt, personal responses; clear questions when reports are incomplete; status updates; credit in advisories with the reporter’s consent; rewards where a bounty applies; and agreement on publication of the reporter’s own write-up.

**Why it is needed.** Researchers choose where to spend their time; organizations that treat them well receive more and better reports.

Disagreements will happen, about severity, about whether something is a vulnerability at all, or about timing. A PSIRT that explains its reasoning, offers to involve a neutral coordinator where needed and keeps its commitments usually reaches agreement. Legal threats against good-faith researchers, by contrast, damage reputation far more than the vulnerability would have.

<a id="sec_21_2_4"></a>

### 21.2.4 Multi-Party Coordination

**Definition.** Multi-party coordination is disclosure involving several vendors, such as when a vulnerability affects a shared component, a partner’s product or an upstream open source project.

**Purpose.** Coordination ensures that all affected parties can prepare fixes before publication.

**What it includes.** Identification of affected parties from SBOMs and partner lists; embargoed notifications; coordination through national CSIRTs or coordinators where appropriate; a common publication date; and consistent advisories.

**Why it is needed.** Disclosure by one party before others are ready exposes users of the other products.

SDKs make this concrete. When the retailer’s loyalty app SDK has a vulnerability, every partner app that embeds it is affected, and the partners must update and release their apps. The PSIRT must know who the partners are, how to reach their security contacts and how long they need, which the failure scenario in <a href="#sec-psirt-worked-example">Section 21.6</a> shows is easy to get wrong.

<a id="sec_21_2_5"></a>

### 21.2.5 Embargo and Information Handling

**Definition.** Embargo handling is the protection of vulnerability details until the agreed disclosure date.

**Purpose.** Careful handling prevents early leaks that would expose users before fixes are available.

**What it includes.** Restricted access to case records and code changes; private repositories or branches for fixes; neutral commit messages; need-to-know distribution; encrypted communication with reporters and partners; and a plan for early publication if details leak.

**Why it is needed.** Vulnerability details can leak through public commits, issue trackers, chat channels or partner notifications; a leak before fixes are ready gives attackers an advantage.

Delivery practices need small adjustments for embargoed fixes. Public open source repositories should receive the fix in the same commit as the advisory, not days before. Internal pull requests for embargoed fixes should use neutral titles and restricted visibility, while still passing all normal checks and reviews. The release pipeline should support releasing on a set date and time across app stores and update channels.

**Example.** The reference retailer published a disclosure policy for its products with acknowledgement within two working days, a triage outcome within ten working days, monthly status updates and a default disclosure deadline of 90 days. Kitchen scales firmware fixes, which needed a certification test of about three weeks, were agreed with reporters on a case-by-case basis. Partner security contacts for the SDK were collected in the partner onboarding process, with a commitment to notify them at least 14 days before public disclosure.

> [!WARNING]
>
> ### Common Pitfall
>
> Fix in public, advise in private. A fix is committed to a public repository or released in an app with a release note that describes the vulnerability, days before the advisory and before partners are notified. Attackers read diffs and release notes. Coordinate the fix, the release notes and the advisory to appear together.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a default disclosure deadline.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No fixed deadline | Very complex products; few reports | Flexible; researchers may distrust the process |
> | 90 days default with extensions | Most products | Predictable and widely understood; needs reliable release capacity |
> | Shorter deadline, such as 45 days | Fast release cycles; services and apps | Faster protection; hard for firmware and partner products |

<a id="sec-advisories"></a>

## 21.3 Advisories, CVE Records and CSAF

An advisory tells users and partners about a vulnerability and what they must do. A CVE identifier gives the vulnerability a common name across tools and organizations. A machine-readable advisory lets customers’ tools act on it automatically. This section covers all three. <a href="#fig-21-3">Figure 21.3</a> shows the path from a confirmed vulnerability to a published advisory.



<a id="fig-21-3"></a>

![From a confirmed vulnerability to a published advisory](../../assets/diagrams/rendered/ch21-advisory-pipeline.png)

*Figure 21.3: From a confirmed vulnerability to a published advisory*



<a id="sec_21_3_1"></a>

### 21.3.1 Writing Advisories

**Definition.** A security advisory is a public notice that describes a vulnerability in a product, the affected and fixed versions, its impact and the actions users should take.

**Purpose.** Advisories let users and partners decide and act quickly and correctly.

**What it includes.** A title and identifier; affected products and versions; fixed versions; a description of the vulnerability and its impact without exploit details; severity; workarounds and mitigations; credit to reporters; references such as CVE identifiers; and revision history.

**Why it is needed.** Vague or missing advisories leave users unable to judge their exposure, and support teams overwhelmed by questions.

The best advisories are written for the person who must act: a partner developer who must update an SDK, or a customer who must update an app or a device. They answer three questions at the top: am I affected, what is the risk, and what must I do. Technical detail follows for those who need it. Advisories should be published on a stable page that also lists previous advisories, so that users and tools can track them.

<a id="sec_21_3_2"></a>

### 21.3.2 CVE Records and the CNA Role

**Definition.** A CVE record is an entry in the Common Vulnerabilities and Exposures list that assigns a unique identifier and description to a publicly disclosed vulnerability; a CVE numbering authority (CNA) is an organization authorized to assign CVE identifiers within its scope.

**Purpose.** CVE identifiers let scanners, advisories and people refer unambiguously to the same vulnerability.

**What it includes.** Requesting or assigning an identifier; publishing the record with affected products, versions, problem types such as CWE and references; updating the record when information changes; and following the CVE Program rules for the CNA’s scope.

**Why it is needed.** Without a CVE identifier, scanners and customers’ vulnerability management tools often cannot match the vulnerability to their inventory.

Becoming a CNA for one’s own products gives control over the timing and quality of records. The CVE Program rules set obligations, such as publishing records promptly once a vulnerability is public and keeping them accurate. For an organization with a small product portfolio, the overhead is modest once the process is in place, and it removes the dependency on another CNA’s queue at critical moments.

<a id="sec_21_3_3"></a>

### 21.3.3 Machine-Readable Advisories With CSAF

**Definition.** The Common Security Advisory Framework (<span data-source="csaf-2-0">CSAF</span>) is an OASIS standard for machine-readable security advisories, including profiles for security advisories and VEX.

**Purpose.** CSAF lets customers’ tools ingest advisories automatically and match them to their inventories.

**What it includes.** A CSAF document per advisory with product tree, vulnerabilities, statuses and remediations; publication through a provider metadata file and a distribution directory; signing of documents; and alignment with the human-readable advisory.

**Why it is needed.** Customers with many suppliers cannot read every advisory by hand; machine-readable advisories make large-scale vulnerability management possible.

[Chapter 14](ch14-sbom-vex-and-transparency.qmd) covered CSAF as a VEX format. For PSIRTs, CSAF’s security advisory profile is the main use: each public advisory has a CSAF twin that tools can process. Generating both from the same case record avoids inconsistencies, and the CSAF provider metadata lets aggregators discover the organization’s advisories automatically.

<a id="sec_21_3_4"></a>

### 21.3.4 Notifying Users and Partners

**Definition.** User and partner notification is the active delivery of advisory information to the people who need to act, beyond publishing it on a web page.

**Purpose.** Notification ensures that affected users and partners learn about vulnerabilities in time.

**What it includes.** In-app messages and forced minimum versions for apps; device update notifications; email to registered owners; partner security contact lists with advance notice; developer portal notices for SDK and API consumers; and support scripts.

Each kind of user is reached through its own channel, as the table summarizes.

<a id="tbl-21-1"></a>



Table 21.1: Notification channels per audience

| Audience | Channel |
|:---|:---|
| App users | In-app messages and forced minimum versions |
| Device owners | Device update notifications and email to registered owners |
| Partners | Security contact lists with advance notice |
| SDK and API consumers | Developer portal notices |
| Customers who call support | Support scripts |



**Why it is needed.** Few users read advisory pages; without active notification, vulnerable versions remain in use for months.

For apps, a server-side minimum supported version check, which prompts or forces users to update, is the most effective tool, but it must be used with care: forcing an update on a large user base can overload support and app store review. For firmware, automatic updates with user consent at setup remove most of the problem, and telemetry on installed versions shows how quickly a fix spreads.

Partner notification deserves its own procedure. Partners need technical detail, fixed versions and a realistic deadline before publication, delivered to a verified security contact rather than to a business contact. A short partner advisory, marked as embargoed and shared through an encrypted channel, followed by a confirmation of receipt, gives the PSIRT evidence that each partner was informed and allows it to chase those who do not answer.

<a id="sec_21_3_5"></a>

### 21.3.5 Advisory Quality and Consistency

**Definition.** Advisory quality is the accuracy, clarity and consistency of advisories across products and over time.

**Purpose.** Consistent, accurate advisories build trust with customers, partners and researchers.

**What it includes.** Templates; review by product, security and legal before publication; consistent severity methods; updates when new information emerges; and correction of errors with visible revision history.

**Why it is needed.** Inaccurate advisories, such as wrong affected versions, cause customers to miss fixes or waste effort, and undermine trust in future advisories.

A short review checklist catches most errors: are the affected and fixed versions verified against the build records, does the <span data-source="csaf-2-0">CSAF</span> document match the text, is the CVE record consistent, has the reporter seen the draft, and are partners notified. Using SBOM and build data to generate the affected version list removes a common source of mistakes.

**Example.** The reference retailer published advisories on a product security page, each with a CSAF 2.0 twin listed in its provider metadata. As a CNA for its own products, it had assigned identifiers for two firmware vulnerabilities found by fuzzing, described in <a href="ch14-sbom-vex-and-transparency.md#sec-sbom-vex-transparency">Chapter 14</a>. The loyalty app used a server-side minimum version check, and the kitchen scales reported firmware versions through their companion app, which showed that 80 percent of active scales installed a fix within 30 days.

> [!WARNING]
>
> ### Common Pitfall
>
> Advisory as a press release. An advisory is written by communications to minimize alarm and omits affected versions and actions. Customers cannot tell whether they are affected. Lead with affected versions, risk and actions; let communications help with tone, not substance.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to obtain CVE identifiers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Request from another CNA | Few vulnerabilities per year | No overhead; dependent on another CNA’s timing |
> | Become a CNA for own products | Several products; regular advisories | Control of timing and quality; programme obligations |
> | No CVE identifiers | Never for products used by others | Saves effort; scanners and customers cannot match |

<a id="sec-cra-reporting"></a>

## 21.4 Reporting Exploited Vulnerabilities Under the CRA

The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> introduces, from 11 September 2026, obligations for manufacturers of products with digital elements to report actively exploited vulnerabilities and severe incidents affecting the security of their products. The deadlines are short, which means the process must exist and be rehearsed before the first case. <a href="#fig-21-4">Figure 21.4</a> shows the CRA reporting timeline for an actively exploited vulnerability.



<a id="fig-21-4"></a>

![CRA reporting timeline for an actively exploited vulnerability](../../assets/diagrams/rendered/ch21-cra-timeline.png)

*Figure 21.4: CRA reporting timeline for an actively exploited vulnerability*



<a id="sec_21_4_1"></a>

### 21.4.1 What Must Be Reported

**Definition.** Under Article 14 of the CRA, manufacturers must notify actively exploited vulnerabilities contained in their products with digital elements, and severe incidents having an impact on the security of those products.

**Purpose.** Reporting gives authorities early visibility of exploitation across the market so that they can warn others and coordinate response.

**What it includes.** Actively exploited vulnerabilities, meaning those for which there is reliable evidence of exploitation by a malicious actor; severe incidents affecting the product’s security; notification through the single reporting platform to the CSIRT designated as coordinator and to ENISA; and information to affected users.

**Why it is needed.** The obligation is legal; failure to report can lead to penalties, and late reporting deprives others of warning.

Not every vulnerability triggers reporting; the trigger is reliable evidence of active exploitation. That makes the PSIRT’s judgment about exploitation a legal decision, not only a technical one. The process should define what counts as reliable evidence, who decides, and how the decision is recorded, including decisions not to report.

<a id="sec_21_4_2"></a>

### 21.4.2 Deadlines

**Definition.** The CRA reporting deadlines are the maximum times between the manufacturer becoming aware of an actively exploited vulnerability or severe incident and each required notification.

**Purpose.** Knowing the deadlines precisely allows the process and staffing to be designed around them.

**What it includes.** For actively exploited vulnerabilities: an early warning within 24 hours of becoming aware; a vulnerability notification within 72 hours with general information, including the nature of the exploit and corrective measures taken or available; and a final report no later than 14 days after a corrective or mitigating measure is available. Severe incidents follow a similar early warning and 72-hour notification, with a final report within one month.

The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> sets three reporting stages, as the table summarizes.

<a id="tbl-21-2"></a>



Table 21.2: Cyber Resilience Act reporting stages and deadlines

| Stage | Actively exploited vulnerability | Severe incident |
|:---|:---|:---|
| Early warning | Within 24 hours of becoming aware | Within 24 hours of becoming aware |
| Notification | Within 72 hours, with the nature of the exploit and corrective measures | Within 72 hours |
| Final report | No later than 14 days after a corrective or mitigating measure is available | Within one month |



**Why it is needed.** A 24-hour deadline cannot be met by a process that starts with finding out who should write the report.

The clock starts when the manufacturer becomes aware, not when analysis is complete. A PSIRT that receives a report on Friday evening with credible evidence of exploitation has until Saturday evening for the early warning. On-call coverage, pre-agreed templates and access to the reporting platform are therefore part of compliance.

<a id="sec_21_4_3"></a>

### 21.4.3 Preparing the Reporting Process

**Definition.** CRA reporting preparation is the set of roles, templates, access and rehearsals that allow notifications to be made on time.

**Purpose.** Preparation turns a legal obligation into a routine procedure.

**What it includes.** A named decision maker and deputy for reporting; templates for each notification stage; registration and access to the reporting platform; criteria for active exploitation; links to legal and communications; integration with the PSIRT case record; and tabletop exercises.

**Why it is needed.** The first real case is the worst time to discover missing access, unclear authority or an empty template.

Exercises should use realistic scenarios for each product: an exploited firmware flaw discovered by a researcher, an exploited app vulnerability reported by a partner, a severe incident affecting the update infrastructure. Each exercise should time the steps against the deadlines and record what slowed them down.

Criteria for active exploitation should be concrete enough for an on-call engineer to apply at night. Examples include exploitation observed in the organization’s own telemetry, a credible report from a partner or customer with evidence, inclusion in a public catalogue of exploited vulnerabilities, or a statement from a CSIRT. Uncertain cases should be escalated to the decision maker rather than held back, and the decision, including the evidence considered, should be recorded in the case.

<a id="sec_21_4_4"></a>

### 21.4.4 Informing Users

**Definition.** User information under the CRA is the manufacturer’s obligation to inform impacted users, and where appropriate all users, about an actively exploited vulnerability or severe incident and the measures they can take.

**Purpose.** User information ensures that people using the product can protect themselves.

**What it includes.** Timely notification after becoming aware; information about risk mitigation and corrective measures; structured, machine-readable formats where appropriate; and coordination with the CSIRT on timing.

**Why it is needed.** Users cannot protect themselves from risks they do not know about.

The notification tools of <a href="#sec_21_3_4">Section 21.3.4</a>, such as in-app messages and device notifications, serve this obligation. <span data-source="csaf-2-0">CSAF</span> advisories provide the machine-readable form. Agreeing the message with the coordinating CSIRT, especially when the fix is not yet available, avoids contradictory public communication.

<a id="sec_21_4_5"></a>

### 21.4.5 Support Periods and Ongoing Obligations

**Definition.** The support period is the time during which a manufacturer must handle vulnerabilities effectively and provide security updates for a product with digital elements, as required by the CRA.

**Purpose.** Defining and communicating support periods sets expectations for customers and planning for the PSIRT.

**What it includes.** A declared support period per product reflecting expected use; security updates throughout; separation of security updates from feature updates where feasible; and retention of documentation and update availability.

**Why it is needed.** A product sold today may be in use for years; the PSIRT must be able to handle vulnerabilities in old versions for as long as they are supported.

Support periods shape engineering decisions. The kitchen scales’ six-year support period means the firmware toolchain, signing infrastructure and build reproducibility must remain usable for six years after the last unit is sold. This is one reason the retailer invested in reproducible builds and HSM-held keys with rehearsed revocation, as described in <a href="ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance">Chapter 13</a>.

**Example.** The reference retailer’s PSIRT lead was the named decision maker for CRA reporting, with the head of product security as deputy. The PSIRT registered with the reporting platform, prepared templates for the early warning, notification and final report, and ran a tabletop exercise with an exploited kitchen scales vulnerability. The early warning was drafted in 5 hours, but the exercise showed that the legal contact was not on the on-call rota and that firmware version telemetry needed a day to query; both were fixed.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for certainty. The PSIRT delays the early warning until it has confirmed the root cause and has a fix, and misses the 24-hour deadline. The early warning needs only what is known. Report on time with the information available and update in the later notifications.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who decides on CRA reporting.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Legal function | Legal team with on-call coverage | Strong legal judgment; may lack technical context |
> | PSIRT lead with legal advice | PSIRT on call; legal available | Fast and informed; requires clear authority |
> | Committee | Large organization; high stakes | Broad input; risk of missing the 24-hour deadline |

<a id="sec-psirt-incident-handoff"></a>

## 21.5 Hand-off to Incident Response

A product vulnerability can become an incident: when it is exploited against the organization’s own systems or customers, when it exposes customer data, or when the build and update infrastructure is compromised. This section describes how the PSIRT and the incident response team work together. <a href="#fig-21-5">Figure 21.5</a> shows when a product vulnerability becomes an incident.



<a id="fig-21-5"></a>

![When a product vulnerability becomes an incident](../../assets/diagrams/rendered/ch21-psirt-ir.png)

*Figure 21.5: When a product vulnerability becomes an incident*



<a id="sec_21_5_1"></a>

### 21.5.1 When a Vulnerability Becomes an Incident

**Definition.** Escalation criteria are the conditions under which a PSIRT case is escalated to the incident response process.

**Purpose.** Clear criteria ensure that exploitation and data exposure receive the full incident response capability.

**What it includes.** Evidence of exploitation against the organization’s systems or customers; exposure or likely exposure of personal or payment data; compromise of build, signing or update infrastructure; and regulatory notification triggers beyond the CRA, such as data protection breach notification.

**Why it is needed.** A PSIRT is set up for coordination and disclosure, not for forensic investigation and containment; an incident handled only as a vulnerability case may miss evidence and obligations.

The criteria should be agreed with the incident response team in advance and written into both teams’ procedures. Some cases are clearly one or the other; many are both, which is why the next unit describes joint handling.

<a id="sec_21_5_2"></a>

### 21.5.2 Joint Handling

**Definition.** Joint handling is the coordinated response to a case that is both a product vulnerability and a security incident, with defined roles for the PSIRT and the incident response team.

**Purpose.** Joint handling uses each team’s strengths without duplication or gaps.

**What it includes.** An incident commander from incident response; the PSIRT responsible for product analysis, fixes, advisories and CRA reporting; shared case records with restricted access; a common timeline; and agreed communication owners.

**Why it is needed.** Without agreed roles, teams duplicate work, contradict each other in communication or each assume the other is reporting to authorities.

A simple rule helps: incident response owns containment, investigation and internal coordination; the PSIRT owns the product fix, external advisories and product regulatory reports. Both feed a single timeline, which later supports regulatory final reports and the post-incident review.

<a id="sec_21_5_3"></a>

### 21.5.3 Compromise of Build and Update Infrastructure

**Definition.** A build or update infrastructure compromise is an incident in which an attacker gains control over the systems that build, sign or distribute the organization’s products.

**Purpose.** Planning for this scenario ensures that the organization can restore trust in its products.

**What it includes.** Detection of unexpected builds, signatures or releases; key revocation and rotation; rebuilding from trusted sources; identification of affected releases from provenance and transparency logs; customer notification; and regulatory reporting as a severe incident.

**Why it is needed.** A compromised update channel turns the organization’s products into a distribution mechanism for attackers; it is among the most serious incidents a manufacturer can face.

The build integrity controls of [Chapter 13](ch13-build-integrity-and-provenance.qmd) are what make recovery possible: provenance shows which releases came from trusted builds, transparency logs show every signature made with a key, and rehearsed key revocation limits how long a stolen key is useful. Without them, the organization may be unable to tell customers which updates to trust.

<a id="sec_21_5_4"></a>

### 21.5.4 Communication During Incidents

**Definition.** Incident communication for products is the coordinated messaging to customers, partners, authorities, reporters and the public during a product security incident.

**Purpose.** Coordinated communication keeps messages accurate and consistent and meets obligations.

**What it includes.** A single communication owner; pre-approved templates; coordination of advisory, press and support messages; notifications to authorities under the CRA and other regimes; and updates as facts change.

**Why it is needed.** Contradictory or premature messages damage trust and can create legal exposure.

Support teams are often the first to hear from worried customers and the last to be briefed. Including customer support in the communication plan, with scripts that match the advisory, prevents mixed messages and reduces load on the response team.

<a id="sec_21_5_5"></a>

### 21.5.5 Learning Across PSIRT and Delivery

**Definition.** PSIRT learning is the analysis of product vulnerability cases to improve product design, delivery controls and the PSIRT process.

**Purpose.** Learning ensures that each external report reduces the chance of similar vulnerabilities.

**What it includes.** Root cause analysis for each valid report; classification by vulnerability class and phase where it could have been caught; actions in threat models, standards, tests and tools; trends across cases; and feedback to reporters on what changed.

**Why it is needed.** An externally reported vulnerability is evidence that internal controls missed something; ignoring that evidence wastes the most expensive kind of finding.

The same incident-to-control principle as in <a href="ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback">Chapter 19</a> applies: each valid product report should lead to at least one change in the delivery system. For example, a deep link vulnerability in an app suggests a new abuse case in threat models for mobile features and a test pattern in the mobile secure coding standard.

**Example.** The reference retailer’s PSIRT and incident response teams agreed escalation criteria and a joint handling model with an incident commander from the security operations team. A joint exercise simulated a stolen firmware signing key: the HSM-held key was revoked within two hours, affected releases were identified from the transparency log, and a draft early warning and customer notice were ready within six hours. The exercise led to a pre-signed revocation announcement template for the scales’ companion app.

> [!WARNING]
>
> ### Common Pitfall
>
> Two teams, two timelines. The PSIRT and incident response each keep their own records and send their own messages to authorities with different facts. Agree roles in advance, keep one shared timeline, and name one owner for each external communication.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how PSIRT and incident response are organized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate teams, escalation criteria | Distinct product and IT security functions | Clear focus; needs strong hand-off rules |
> | PSIRT inside incident response | Small organization; few products | One team; product disclosure may be neglected |
> | Joint team for products and services | Products and services tightly linked | Integrated; may overload one team |

<a id="sec-psirt-worked-example"></a>

## 21.6 Worked Example — Disclosing a Flaw in the Retailer’s Mobile App

**Context and constraints.** A researcher reported through the bug bounty platform that the retailer’s loyalty mobile app on Android accepted a deep link that could make it send the user’s session token to an attacker-controlled address, allowing account takeover of loyalty accounts, including stored points and saved delivery addresses. The vulnerable handler was in the loyalty app SDK, so partner apps that embedded the SDK were also affected. The app had about 1.8 million active installations; 6 partner apps embedded the SDK. The PSIRT had to fix the app and SDK, coordinate with partners, decide whether the case triggered CRA reporting and publish an advisory.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-21-3"></a>



Table 21.3: Options considered for disclosing the mobile app flaw

| Option | Approach | Main drawback |
|:---|:---|:---|
| Silent fix | Release a fixed app and SDK without an advisory | Partners and users unaware; violates disclosure policy and CRA expectations |
| Immediate public advisory | Publish as soon as the app fix is released | Partner apps exposed before they can update |
| Coordinated disclosure | Fix app and SDK, notify partners under embargo, publish advisory and CVE when partners are ready | Longer exposure window for partner users; needs partner contacts and coordination |



**Outcome.** The PSIRT chose coordinated disclosure. Triage confirmed the vulnerability within one working day; logs showed no evidence of exploitation, so CRA reporting was not triggered, and the decision was recorded. The fix validated deep link targets against an allow list and bound session tokens to the app instance. A fixed app and SDK were released within nine days; a server-side change rejected token use from unbound clients for app versions with the fix, and the minimum supported version was raised two weeks later. Partners were notified under embargo with the fixed SDK, and the advisory with a CVE identifier and <span data-source="csaf-2-0">CSAF</span> document was published 30 days after the report. <a href="#fig-21-6">Figure 21.6</a> shows coordinated disclosure of the app and SDK flaw.



<a id="fig-21-6"></a>

![Coordinated disclosure of the app and SDK flaw](../../assets/diagrams/rendered/ch21-app-disclosure.png)

*Figure 21.6: Coordinated disclosure of the app and SDK flaw*



**Costs and measures.** The case took about 25 person-days across the mobile team, the PSIRT and partner management. The researcher received a bounty in the high band and was credited in the advisory. Within 30 days of the fixed release, 93 percent of active app installations were on the fixed version. The case added a deep link abuse case to mobile threat models and a static analysis rule for unvalidated deep link targets, which found two similar handlers in other features.

**Failure scenario.** One partner did not respond to the embargoed notification. The contact in the partner onboarding record belonged to a developer who had left, and the partner’s app continued to embed the vulnerable SDK for three weeks after the advisory. The PSIRT reached the partner through its account manager and the partner released a fix. The PSIRT added an annual verification of partner security contacts, a requirement in the SDK terms for partners to maintain a security contact, and server-side detection of SDK versions in partner traffic, so that unpatched partner apps can be identified directly.

> [!NOTE]
>
> ### Review Checklist — Product Security Incident Response and Disclosure
>
> - □ A PSIRT with a lead, a defined scope and services exists, even as a virtual team.
> - □ Intake channels, including support and partner routes, reach the PSIRT with an on-call owner.
> - □ A public disclosure policy sets timelines, safe harbour and disclosure expectations.
> - □ Embargoed fixes, releases and advisories are coordinated to appear together.
> - □ Partners and downstream vendors are identified and have verified security contacts.
> - □ Advisories state affected versions, risk and actions, with CVE identifiers and CSAF twins.
> - □ Users are actively notified through in-app, device and partner channels.
> - □ CRA reporting roles, templates, access and criteria for active exploitation are in place and rehearsed.
> - □ Escalation criteria and joint handling with incident response are agreed in advance.
> - □ Each valid report leads to at least one change in threat models, standards, tests or tools.

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- A PSIRT focuses on the organization’s products and their users, not on its own infrastructure.
- Coordinated vulnerability disclosure lets reporter and vendor work together so that a fix exists before details are published.
- Advisories tell users what to do, CVE identifiers give vulnerabilities a common name and <span data-source="csaf-2-0">CSAF</span> makes advisories machine-readable.
- The <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> adds obligations to report actively exploited vulnerabilities in products with digital elements.
- A product vulnerability can become an incident, so PSIRT and incident response need clear hand-off.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  How should a PSIRT be staffed (<a href="#sec-psirt-services">Section 21.1</a>)?
2.  What default disclosure deadline should an organization set, and why (<a href="#sec-coordinated-disclosure">Section 21.2</a>)?
3.  When should an organization become a CNA rather than request CVE identifiers from another (<a href="#sec-advisories">Section 21.3</a>)?
4.  Who should decide on CRA reporting of an exploited vulnerability (<a href="#sec-cra-reporting">Section 21.4</a>)?
5.  In disclosing the mobile app flaw, why did one partner keep the vulnerable SDK for three weeks, and what changed for partner contacts (<a href="#sec-psirt-worked-example">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- FIRST. *PSIRT Services Framework*. Version 1.1, FIRST, 2020.
- ISO/IEC 29147:2018. *Information technology — Security techniques — Vulnerability disclosure*.
- ISO/IEC 30111:2019. *Information technology — Security techniques — Vulnerability handling processes*.
- CVE Program. *CVE Numbering Authority (CNA) Operational Rules*. Current version.
- OASIS. *Common Security Advisory Framework (CSAF) Version 2.0*. OASIS Standard, 2022.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act). Article 14. Official Journal of the European Union, 2024.

<!-- /library -->

---

← [20. Vulnerability Management for Software](ch20-vulnerability-management-for-software.md) · [Contents](../../README.md) · [22. Compliance and Assurance for Delivery](ch22-compliance-and-assurance-for-delivery.md) →
