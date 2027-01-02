← [8. Dynamic, Interactive and API Testing](ch08-dynamic-interactive-and-api-testing.md) · [Contents](../../README.md) · [10. Securing AI-Assisted Development](ch10-securing-ai-assisted-development.md) →

<a id="sec-pentest-bounty-disclosure"></a>

# 9. Penetration Testing, Bug Bounty and Disclosure Programmes

Automated testing finds what tools are built to recognize. People find the rest: the chain of three low-severity weaknesses that together give access to customer data, the business flow that can be abused for profit, the configuration that nobody thought to check. Penetration testers, bug bounty researchers and members of the public who report what they stumble on are the human layer of security testing. They are also expensive, intermittent and easy to waste: a penetration test with the wrong scope, a bounty programme that cannot handle its reports, or a disclosure policy that nobody answers produces little and sometimes harms relationships with the people who could have helped. This chapter treats human testing as a programme that runs alongside delivery: scoped carefully, done with sound methods, open to outside researchers, connected to the backlog and to fixes, and producing evidence that auditors and customers trust. It builds on the penetration testing overview in [Section 13.5.5 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5_5) and the place of security testing in a test strategy in [Section 16.3.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch16-testing-and-quality-verification.md#sec_16_3_2).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Penetration tests are bought annually for compliance and their reports are filed rather than acted on.
> - Testers spend the first days of each engagement discovering what to test.
> - Outside researchers who find a weakness have no clear way to report it.
> - A bug bounty programme is being considered, or one has been launched and is overwhelmed.
> - Auditors or customers ask for evidence of testing and remediation that is hard to produce.

> [!TIP]
>
> ### Key Takeaway
>
> Run human testing as a continuous programme: scope each test by risk and recent change, choose methods and testers to match the question, publish a disclosure policy before launching any bounty, route every finding into the same backlog as other work, and retest so that evidence shows fixes, not only findings.

<a id="sec-scope-rules-engagement"></a>

## 9.1 Scope and Rules of Engagement

The value of a penetration test is decided before it starts. A test scoped to a system that has not changed, or one that excludes the components attackers would actually target, produces a clean report and false comfort. This section covers how to choose what to test, how to brief testers and how to agree the rules that keep testing safe and legal. <a href="#fig-9-1">Figure 9.1</a> illustrates scoping a test with a fixed core and a variable part.



<a id="fig-9-1"></a>

![Scoping a test with a fixed core and a variable part](../../assets/diagrams/rendered/ch09-scope-core-variable.png)

*Figure 9.1: Scoping a test with a fixed core and a variable part*



<a id="sec_9_1_1"></a>

### 9.1.1 Choosing What to Test

**Definition.** Test scoping is the selection of the systems, interfaces, user roles and attack paths that a penetration test will examine, and of those it will not.

**Purpose.** Good scoping directs expensive expert time to where weaknesses are most likely and most damaging.

**What it includes.** Systems ranked by service tier and exposure; changes since the last test, such as new features, new integrations and new authentication methods; findings and incidents from the past year; threat models and their open questions; regulatory requirements, such as annual and post-change testing under <span data-source="pci-dss-4-0-1">PCI DSS</span>; and explicit exclusions with reasons.

**Why it is needed.** Scopes copied from the previous year test what was risky last year. Scopes chosen by budget alone test what is cheap.

The most productive scope usually combines a fixed core and a variable part. The core covers the systems where a breach would hurt most, such as checkout, payments and customer accounts, and is tested every year. The variable part targets what changed: a new mobile app version, a partner integration, a migration to a new platform. Threat models from [Chapter 4](ch04-threat-modelling-in-delivery-teams.qmd) are a good source for the variable part, especially questions the team could not answer with confidence, such as whether a new trust boundary can be crossed.

<a id="sec_9_1_2"></a>

### 9.1.2 Briefing the Testers

**Definition.** A tester briefing is the package of information, access and context given to testers before they start.

**Purpose.** A good briefing lets testers spend their time attacking rather than discovering, and points them to the questions the organization most wants answered.

**What it includes.** Architecture diagrams and data flows; API specifications; test accounts for each role, with data; threat models and known risks; recent changes; previous reports and their status; points of contact for technical questions and emergencies; and the specific questions the test should answer.

**Why it is needed.** Testers who start with only a URL spend days mapping what the organization already knows, leaving less time for depth.

There is a tension between briefing and realism. An attacker does not receive diagrams and test accounts, so a fully briefed test may find weaknesses an attacker would take longer to find. That is usually the point: the organization wants to know what weaknesses exist, not how long an outsider takes to find them. Tests that measure an outsider’s progress, such as red team exercises, have a different purpose and are discussed in <a href="#sec-testing-methodologies">Section 9.2</a>.

<a id="sec_9_1_3"></a>

### 9.1.3 Rules of Engagement

**Definition.** Rules of engagement are the written agreement on what testers may and may not do, when, from where and with what precautions.

**Purpose.** Rules of engagement keep testing legal, protect production systems and data, and make sure everyone knows how to stop a test if something goes wrong.

**What it includes.** Written authorization from the system owner; in-scope and out-of-scope targets, including third-party services; permitted techniques and prohibited ones, such as denial of service or social engineering of customers; testing windows; source addresses of testers; handling of data accessed during testing; immediate reporting of critical findings; and emergency contacts on both sides.

**Why it is needed.** Testing without clear authorization can break laws and contracts; testing without precautions can cause outages or data exposure.

Third-party services deserve explicit attention. Testers must not attack the payment provider, the cloud provider’s shared infrastructure or a software-as-a-service platform without that party’s permission, even if the organization’s data is there. Many providers publish testing policies that state what customers may test without prior notice. The rules of engagement should list each third party touched by the scope and the basis on which it may be tested.

<a id="sec_9_1_4"></a>

### 9.1.4 Production or Test Environments

**Definition.** The environment choice decides whether testing runs against production systems, a production-like test environment or both.

**Purpose.** The choice balances realism against the risk of disrupting customers or exposing data.

**What it includes.** An assessment of how closely test environments match production in configuration, data volume and integrations; controls for testing in production, such as dedicated accounts, monitoring and windows; and rules for which techniques are allowed where.

**Why it is needed.** Test environments are safer but often differ from production in exactly the ways that matter, such as edge configuration, identity integration or network rules.

A common compromise is to test application logic thoroughly in a production-like environment and to test the production perimeter, configuration and authentication more lightly but directly. Infrastructure as code, described in <a href="ch16-infrastructure-as-code-security.md#sec-iac-security">Chapter 16</a>, makes test environments closer to production and strengthens the case for testing there. Whatever the choice, the detection team should know when and from where testing happens, so that real attacks are not dismissed as testing and testing is not escalated as a real attack.

<a id="sec_9_1_5"></a>

### 9.1.5 Selecting Testers

**Definition.** Tester selection is the choice of internal or external testers, and of the firm and individuals, for each engagement.

**Purpose.** The right testers bring the skills the scope needs and a fresh view of the systems.

**What it includes.** Required skills, such as web and API testing, mobile, cloud, embedded devices or business logic; certifications and references as indicators, not guarantees; rotation of firms or individuals every few years; contractual terms on confidentiality, data handling and liability; and independence requirements from regulators or customers.

**Why it is needed.** A tester skilled in network infrastructure may miss API authorization flaws; the same tester every year may miss what they no longer notice.

Internal teams and external firms complement each other. Internal testers know the systems, can test continuously and can retest quickly; external testers bring independence, broader experience and credibility with auditors. Many organizations use internal or contracted testers for change-driven testing during the year and an external firm for the annual independent test required by standards or customers.

**Example.** The reference retailer redesigned its penetration test scoping for checkout. The fixed core covered the storefront, checkout, payments and customer accounts APIs every year; the variable part was chosen each quarter from the threat models with open questions and the changes with the most risk, such as the partial refunds feature and text message sign-in. Testers received specifications, test accounts for five roles and the relevant threat models. In the first year, 61% of high and critical findings came from the variable part, which had previously not been tested at all.

> [!WARNING]
>
> ### Common Pitfall
>
> Last year’s scope. The penetration test scope is copied from the previous year’s purchase order. New features, integrations and authentication methods are not included, and the report is clean because the tested systems have not changed. Combine a fixed core with a variable part chosen from recent changes and open threat model questions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how penetration tests are scoped.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed annual scope | Compliance-driven; stable estate | Predictable; misses new risk |
> | Change-driven scope only | Rapid change; strong internal testing | Follows risk; core may go untested for years |
> | Fixed core plus variable part | Regulated core; frequent change elsewhere | Balanced; needs scoping effort each cycle |

<a id="sec-testing-methodologies"></a>

## 9.2 Testing Methodologies

Penetration testing is a craft, but it benefits from method. Published methodologies give structure, make results comparable and help the organization judge whether a test was thorough. Different questions also need different kinds of test. This section covers methodologies, test types, how to judge the quality of a test, and tests of resistance to reverse engineering. <a href="#fig-9-2">Figure 9.2</a> illustrates choosing the kind of test for the question.



<a id="fig-9-2"></a>

![Choosing the kind of test for the question](../../assets/diagrams/rendered/ch09-test-types.png)

*Figure 9.2: Choosing the kind of test for the question*



<a id="sec_9_2_1"></a>

### 9.2.1 Published Methodologies

**Definition.** A penetration testing methodology is a documented approach that describes the phases, activities and outputs of a test.

**Purpose.** Methodologies make tests repeatable and help buyers check that important areas were covered.

**What it includes.** The Penetration Testing Execution Standard (<span data-source="ptes">PTES</span>), with phases from pre-engagement through intelligence gathering, threat modelling, vulnerability analysis, exploitation, post-exploitation and reporting; <span data-source="nist-sp-800-115">NIST SP 800-115</span>, a technical guide to information security testing; the OWASP Web Security Testing Guide for web applications; and the OWASP Mobile Application Security Testing Guide for mobile apps.

The published methodologies differ in scope and in what they are best used for, as the table summarizes.

<a id="tbl-9-1"></a>



Table 9.1: Published penetration testing methodologies

| Methodology | Scope | Best used for |
|:---|:---|:---|
| PTES | Whole engagement, from pre-engagement to reporting | Agreeing phases and deliverables with a tester |
| NIST SP 800-115 | Technical security testing in general | Planning and governing a testing programme |
| <span data-source="owasp-wstg-4-2">OWASP Web Security Testing Guide</span> | Web applications | Test cases for web and API applications |
| OWASP Mobile Application Security Testing Guide | Mobile apps | Test cases for app storage, communication and platform use |



**Why it is needed.** Without a methodology, the scope of a test depends on what each tester happens to try, and two tests of the same system cannot be compared.

The organization does not need to choose a single methodology, but it should ask testers which they follow and how their report maps to it. For web and API testing, the OWASP Web Security Testing Guide provides a detailed checklist of test cases that can be used to confirm coverage. A report that lists which test cases were performed, and which were not and why, is far more useful than one that lists only findings.

<a id="sec_9_2_2"></a>

### 9.2.2 Black, Grey and White Box

**Definition.** Box testing levels describe how much information testers receive: none (black box), partial such as accounts and documentation (grey box), or full including source code (white box).

**Purpose.** The level determines how efficiently testers can find weaknesses and what kind of weaknesses they find.

**What it includes.** Black box tests that simulate an outsider with no knowledge; grey box tests with accounts, specifications and architecture; white box tests with source code access, often combined with code review; and hybrid approaches that start black box and add information later.

The amount of information given to testers changes what a test can show, as the table compares.

<a id="tbl-9-2"></a>



Table 9.2: Black, grey and white box testing compared

| Approach | Testers receive | Shows best | Limitation |
|:---|:---|:---|:---|
| Black box | Nothing beyond the target | What an outsider can find | Time spent on discovery instead of depth |
| Grey box | Accounts, specifications and architecture | Authorization and business logic flaws | Less realistic as an outsider view |
| White box | Source code, often with code review | Weaknesses deep in the code | Needs more skill and time per line |
| Hybrid | Information added during the test | Outsider view first, then depth | Harder to plan and compare |



**Why it is needed.** Each level answers a different question; choosing the wrong one wastes the test.

For most application tests, grey or white box gives the best value. Testers with source code can confirm suspected weaknesses quickly, find logic flaws by reading code and spend their time on depth rather than discovery. Black box testing is useful mainly to measure what an outsider can find from the outside, such as exposed services and information leakage, and as part of red team exercises.

<a id="sec_9_2_3"></a>

### 9.2.3 Red Teaming and Purple Teaming

**Definition.** A red team exercise simulates a realistic adversary pursuing an objective, such as access to customer data, over weeks, testing prevention, detection and response together; a purple team exercise has attackers and defenders working together to improve detection.

**Purpose.** These exercises test the organization’s ability to detect and respond, not only the presence of weaknesses in one system.

**What it includes.** Objectives agreed with leadership; threat intelligence about realistic adversaries; techniques mapped to frameworks such as MITRE ATT&CK; limited knowledge of the exercise among defenders for red teams, shared knowledge for purple teams; and reports that cover both attack paths and detection gaps.

**Why it is needed.** An organization can have few application weaknesses and still fail to notice an attacker who uses stolen credentials and legitimate tools.

For software delivery, red team exercises increasingly target the delivery system itself: source control, build pipelines, package registries and deployment credentials. A red team that compromises a developer laptop and reaches production through the pipeline tests the controls described in Part III and Part IV of this book in a way no application test can. These exercises are coordinated with the detection team, which is the subject of the [*Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch20-exercises-adversary-emulation.md#sec-purple-teaming).

<a id="sec_9_2_4"></a>

### 9.2.4 Specialized Testing

**Definition.** Specialized testing addresses targets that need specific skills or equipment: mobile apps, embedded devices, cloud configurations, AI features and payment systems.

**Purpose.** Specialized targets have weaknesses general testers may not know to look for.

**What it includes.** Mobile testing of app storage, communication and platform integration; hardware and firmware testing of devices, including debug interfaces and update mechanisms; cloud configuration review against benchmarks; testing of AI features for prompt injection and data leakage; and payment testing under the rules of card schemes.

**Why it is needed.** Products with digital elements, such as connected devices, carry regulatory duties and attack surfaces that web testers do not cover.

Device testing is a good example. The reference retailer’s kitchen scales are a product with digital elements under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>; testing them involves opening the device, examining its firmware, attacking its wireless interfaces and its companion app. Few web testing firms do this well. The scope for such products should name the specialized skills needed, and selection should check them.

<a id="sec_9_2_5"></a>

### 9.2.5 Judging Test Quality

**Definition.** Test quality assessment is the evaluation of whether a penetration test was thorough, competent and useful.

**Purpose.** Assessment helps the organization choose testers, improve scopes and avoid paying for weak tests.

**What it includes.** Coverage of the agreed scope and methodology test cases; depth, such as whether weaknesses were chained and exploited; accuracy, measured by false positives; quality of reproduction steps and remediation advice; comparison with findings from other sources such as bug bounty; and feedback from the teams who received the report.

**Why it is needed.** Clean reports can mean secure systems or weak testing, and buyers often cannot tell the difference.

A useful check is to compare each test with what other sources found in the same systems. If the bug bounty programme or an internal tester finds serious weaknesses in a system shortly after a clean penetration test, the test was probably shallow. Some organizations also include a known weakness in the scope, with the testers’ agreement in advance, to calibrate coverage. Over a few years, these comparisons show which firms and testers deliver.

<a id="sec_9_2_6"></a>

### 9.2.6 Testing Resistance to Reverse Engineering

**Definition.** A test of resistance to reverse engineering examines what a skilled person can learn from the delivered app, or change in it, within a fixed time.

**Purpose.** The test shows whether anything in the app depends on nobody looking inside.

**What it includes.** The release build from the store, plus a build without protections so that the time is not spent only on removing them; a fixed effort, such as five days; a search for keys, internal addresses and hidden functions; removal of checks in the app; requests to the server from a changed app; and, if the app claims them, the resilience controls of the OWASP Mobile Application Security Verification Standard, tested with the cases of its Testing Guide (<a href="#sec_9_2_1">Section 9.2.1</a>).

The value of the test lies in how the results are judged.

<a id="tbl-9-3"></a>



Table 9.3: How to judge the results of a reverse-engineering test

| Result | Judgement |
|:---|:---|
| The code can be read | Expected; no finding |
| A secret in the app gives access to data or functions | High or critical, depending on what it opens; revoke it and move the function to the server |
| An identifier that is meant to be public, such as a restricted map key | No finding if its restrictions work |
| The server accepts a forbidden action from a changed app | Severity according to the action (<a href="#sec_9_4_2">Section 9.4.2</a>); the check is missing on the server |
| A protection that was meant to hold for five days was removed in two | Finding only if the app relies on the protection |



**Why it is needed.** Functional tests use the app as it was built, and everything works as intended. An attacker changes the app or sends requests without it. A changed copy leaves out the check of the discount and sends the result.

Testers and attackers now both use AI tools to read compiled code. The test should therefore allow the tester such tools; otherwise the result understates what an attacker can do today. Agreements on tools and on confidential code belong in the rules of engagement (<a href="#sec_9_1_3">Section 9.1.3</a>). Which parts belong on the server at all is an architecture decision, described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch17-application-and-api-security.md#sec-browser-front-end-security).

**Example.** The reference retailer asked its testing firms to report against the OWASP Web Security Testing Guide test cases and to state which cases were not performed. For the kitchen scales, it selected a firm with hardware testing experience that examined the firmware and Bluetooth pairing. Comparing two years of reports with bug bounty findings showed that one firm’s tests had missed several authorization flaws later found by researchers; the retailer did not renew that contract.

> [!WARNING]
>
> ### Common Pitfall
>
> The scanner with a report. A low-cost penetration test turns out to be an automated scan with a branded report. It finds missing headers and outdated versions but no logic or authorization flaws. Ask which methodology test cases were performed, require evidence of manual testing and chaining, and compare results with other sources.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the kind of test for a question.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Grey or white box application test | Find weaknesses in a system | Efficient and deep; not a test of detection |
> | Black box external test | Measure outsider view of exposure | Realistic perimeter view; shallow on logic |
> | Red or purple team exercise | Test detection and response end to end | Tests the organization; costly, needs maturity |

<a id="sec-bug-bounty-vdp"></a>

## 9.3 Bug Bounty and Vulnerability Disclosure Policies

People outside the organization find vulnerabilities in its products and services, whether invited or not. A vulnerability disclosure policy tells them how to report safely; a bug bounty programme pays them for valid findings. This section covers both, in the order an organization should adopt them. <a href="#fig-9-3">Figure 9.3</a> illustrates adopting disclosure and bounty in order.



<a id="fig-9-3"></a>

![Adopting disclosure and bounty in order](../../assets/diagrams/rendered/ch09-disclosure-ladder.png)

*Figure 9.3: Adopting disclosure and bounty in order*



<a id="sec_9_3_1"></a>

### 9.3.1 Vulnerability Disclosure Policies

**Definition.** A vulnerability disclosure policy (VDP) is a public statement that tells people how to report security weaknesses, what the organization will do with reports and what protection reporters have when acting in good faith.

**Purpose.** A VDP turns accidental discoveries and research into reports the organization receives, instead of public posts, sales on markets or nothing at all.

**What it includes.** Scope of systems and products covered; how to report, such as a form or address; what information to include; a commitment to acknowledge and keep reporters informed; safe harbour language stating the organization will not pursue legal action for good-faith research within the policy; expectations on coordinated disclosure timing; and a <span data-source="rfc-9116">security.txt</span> file (RFC 9116) on websites pointing to the policy.

**Why it is needed.** Without a VDP, a reporter does not know whom to contact or whether they will be threatened, and many simply do not report.

Templates make writing a VDP straightforward. The disclose.io project publishes policy templates with safe harbour language, and CISA has published a template for US federal agencies that many private organizations adapt. <span data-source="iso-iec-29147">ISO/IEC 29147</span> describes vulnerability disclosure, and <span data-source="iso-iec-30111">ISO/IEC 30111</span> describes the handling processes behind it. For manufacturers of products with digital elements, a coordinated vulnerability disclosure policy is an obligation under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span>, which makes a VDP a requirement rather than a choice.

<a id="sec_9_3_2"></a>

### 9.3.2 From Disclosure to Bounty

**Definition.** A bug bounty programme offers rewards, usually money, for valid vulnerability reports within a defined scope, often run through a platform that manages researchers and payments.

**Purpose.** Bounties attract skilled researchers to test the organization’s systems continuously, paying only for results.

**What it includes.** Scope and exclusions; reward levels by severity; rules of engagement for researchers; a triage process, often supported by the platform; payment terms; and private programmes for invited researchers before or instead of a public programme.

**Why it is needed.** Bounties provide diverse, continuous testing that complements scheduled penetration tests.

The order of adoption matters. An organization should run a VDP and be able to handle its reports reliably before offering money, because a bounty multiplies the number of reports. Starting with a private programme for a small number of invited researchers and a limited scope lets the organization learn to triage, fix and pay before opening the programme to everyone. Launching a public bounty on systems with many known weaknesses produces a flood of duplicate reports and costs.

<a id="sec_9_3_3"></a>

### 9.3.3 Triage of External Reports

**Definition.** External report triage is the process of receiving, validating, rating and routing reports from researchers.

**Purpose.** Fast, fair triage keeps researchers engaged and gets real weaknesses to the right teams.

**What it includes.** Acknowledgement within a published time; reproduction and validation; duplicate detection; severity rating with a consistent scheme such as <span data-source="cvss-4-0">CVSS</span> with organizational context; routing to the owning team through the service catalogue; communication with the researcher about status; and decisions on rewards.

**Why it is needed.** Researchers judge programmes by responsiveness and fairness. Slow or dismissive triage leads to public disclosure, complaints and loss of the best researchers.

Many external reports are low quality: automated scan output, theoretical issues or out-of-scope findings. Triage must handle these quickly and politely while giving serious reports careful attention. Platforms provide triage services that filter noise, which helps organizations with small security teams. Internal triage remains necessary for severity in context and for routing, since the platform does not know the organization’s systems.

<a id="sec_9_3_4"></a>

### 9.3.4 Rewards, Recognition and Researcher Relations

**Definition.** Researcher relations is the way the organization treats the people who report to it, including rewards, recognition and communication.

**Purpose.** Good relations attract skilled researchers and encourage them to report rather than disclose publicly.

**What it includes.** Reward levels that reflect impact and market rates; bonuses for high-quality reports and new attack classes; public acknowledgement for researchers who want it; clear explanations when a report is rejected; and fair handling of disputes.

**Why it is needed.** Skilled researchers choose which programmes to spend time on; programmes that pay little, slowly or unfairly receive mostly low-quality reports.

Rewards also send signals to internal teams. A large reward for a critical authorization flaw in checkout makes the cost of the weakness visible to the product owner in a way a ticket does not. Some organizations charge bounty payments to the owning team’s budget for this reason; others keep them central to avoid discouraging teams from inviting testing. Either way, the totals by service are a useful measure of where weaknesses concentrate.

<a id="sec_9_3_5"></a>

### 9.3.5 Legal and Ethical Boundaries

**Definition.** Legal and ethical boundaries define what researchers may do, what the organization promises in return and how sensitive situations are handled.

**Purpose.** Clear boundaries protect researchers, customers and the organization.

**What it includes.** Safe harbour statements reviewed by legal counsel; prohibitions on accessing more data than needed to demonstrate a weakness, on social engineering of staff and customers, and on denial of service; procedures for reports that reveal real customer data exposure; handling of reports that come with demands for payment outside the programme; and coordination with law enforcement where needed.

**Why it is needed.** Ambiguity leads to researchers overstepping, organizations overreacting and, in the worst case, legal threats against people who were trying to help.

Reports that reveal that personal data was accessible may trigger data protection obligations, such as notification to authorities under the GDPR, even if only the researcher saw the data. The triage process should include a step to assess this, with the data protection officer, as part of the decision tree described for incidents in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape). Handling of demands for payment outside the programme, sometimes called beg bounties or extortion depending on tone, should be decided in advance.

**Example.** The reference retailer published a VDP with safe harbour language and a <span data-source="rfc-9116">security.txt</span> file, then ran a private bounty for checkout APIs with 40 invited researchers for six months before going public. In the first public year, the programme received 1,140 reports, of which 92 were valid and unique; 7 were rated high or critical. The median time to first response was 1.5 days and to triage 4 days, and rewards totalled about 85,000 euros. Two reports revealed personal data exposure and were assessed with the data protection officer; neither required notification.

> [!WARNING]
>
> ### Common Pitfall
>
> The bounty before the basics. A public bug bounty is launched on systems with known weaknesses and no triage capacity. Hundreds of reports arrive, many duplicates of known issues, researchers wait weeks for responses and complain publicly. Publish a VDP first, build triage capacity, run a private programme, then open it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to receive outside reports.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Disclosure policy only | Early programme; limited triage capacity | Safe channel; little incentive for researchers |
> | Private bounty | Triage capacity exists; selected scope | Skilled testing; limited diversity |
> | Public bounty | Mature triage and remediation | Broad, continuous testing; many reports and costs |

<a id="sec-findings-to-fixes"></a>

## 9.4 From Findings to Fixes

A finding that is not fixed is only a record of risk. Penetration test reports and bounty findings often sit in documents and inboxes, separate from the backlogs where teams plan work. This section covers how to turn human findings into tracked work with the same discipline as automated findings, and how to learn from them. <a href="#fig-9-4">Figure 9.4</a> shows human findings flowing into one backlog and back into the programme.



<a id="fig-9-4"></a>

![Human findings flowing into one backlog and back into the programme](../../assets/diagrams/rendered/ch09-findings-backlog.png)

*Figure 9.4: Human findings flowing into one backlog and back into the programme*



<a id="sec_9_4_1"></a>

### 9.4.1 One Backlog for All Findings

**Definition.** A unified findings process treats penetration test, bounty and disclosure findings like any other security finding: recorded in the findings store, routed to the owning team’s backlog and tracked against the same timeframes.

**Purpose.** A single process prevents human findings from being handled ad hoc or forgotten.

**What it includes.** Import of reports into the findings store, ideally in a structured format from the testers; mapping to services and owners; severity in context; target dates from the vulnerability management policy; and links between findings, backlog items and fixes.

**Why it is needed.** Findings delivered as a PDF to a manager who then forwards them by email are among the least reliably fixed in most organizations.

Requiring testers to deliver findings in a structured format, such as a spreadsheet with defined fields or an export compatible with the findings store, removes manual work and errors. The narrative report remains valuable for context, but the findings themselves should arrive as data. The vulnerability management timeframes and escalation described in <a href="ch20-vulnerability-management-for-software.md#sec-vulnerability-management">Chapter 20</a> apply to them without exception.

<a id="sec_9_4_2"></a>

### 9.4.2 Severity in Context

**Definition.** Contextual severity rates a finding by its impact and likelihood in the organization’s environment, rather than by a generic score alone.

**Purpose.** Contextual rating directs remediation to the findings that matter most for the business.

**What it includes.** A base score, for example from <span data-source="cvss-4-0">CVSS</span> version 4.0; adjustments for the service tier, data handled, exposure and compensating controls; consideration of chains, where low-severity findings combine into a serious one; and agreement on the final rating between the tester, the owning team and product security.

**Why it is needed.** Testers rate findings without full knowledge of the business; teams sometimes rate them down to avoid deadlines. A shared process produces ratings both can accept.

Chains deserve particular attention. Testers often report a chain as a single high-severity finding, but the fix may involve several teams, each owning one link. Breaking the most valuable link, often the one that gives access or privilege, may be enough to stop the chain while the rest are fixed on normal timelines. The decision should be explicit, recorded and revisited if the broken link is restored.

<a id="sec_9_4_3"></a>

### 9.4.3 Root Cause and Class Analysis

**Definition.** Root cause analysis of human findings asks why each weakness existed and whether the same cause produces others elsewhere.

**Purpose.** Root cause analysis turns individual findings into structural improvements.

**What it includes.** Classification by CWE and by the organization’s vulnerability classes; questions about why earlier controls missed the weakness, such as threat modelling, review, static or dynamic testing; searches for the same pattern in other code; and proposals for structural fixes.

**Why it is needed.** Human testers find weaknesses that slipped through every other control. Each one is evidence of a gap that may be wider than the finding.

The escape review described for code review in [Chapter 6](ch06-secure-code-review.qmd) applies here too. For each high or critical finding, someone asks which earlier stage should have caught it and why it did not. The answers feed tool rules, review questions, threat library entries and training. A bounty report about one object-level authorization flaw, analysed this way, can lead to the systematic authorization testing described in [Chapter 8](ch08-dynamic-interactive-and-api-testing.qmd).

<a id="sec_9_4_4"></a>

### 9.4.4 Communicating Findings

**Definition.** Findings communication is the way results reach engineering teams, product owners, leadership and, where needed, customers and regulators.

**Purpose.** Each audience needs different information to act.

**What it includes.** Technical detail and reproduction steps for engineers; business impact and effort for product owners; trends and outstanding high risks for leadership; summaries for customers and auditors under confidentiality; and regulatory notifications where a finding indicates an actual breach or an actively exploited vulnerability in a product.

**Why it is needed.** A single report sent to everyone serves nobody: engineers miss the details, leadership misses the message.

Product owners deserve special attention because they decide priorities. A short explanation of what an attacker could do, in business terms such as “any customer could see another customer’s address”, is more effective than a severity score. For products with digital elements, the manufacturer’s obligations to report actively exploited vulnerabilities under the <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> mean that some findings, such as a researcher’s report of exploitation in the wild, must be escalated within hours to the product security incident response process described in <a href="ch21-product-security-incident-response-and-disclosure.md#sec-psirt-disclosure">Chapter 21</a>.

<a id="sec_9_4_5"></a>

### 9.4.5 Learning Across Tests

**Definition.** Cross-test learning is the analysis of findings across many tests, bounty reports and disclosures over time to identify patterns.

**Purpose.** Patterns across tests show systemic weaknesses that no single report reveals.

**What it includes.** A yearly or semi-annual review of all human findings by class, service and stage that missed them; comparison with automated findings; trends in time to fix; and a short list of programme-level improvements.

**Why it is needed.** Each report is handled separately, so recurring themes, such as authorization flaws in every new API or weak session handling in every mobile release, go unnoticed.

This review is a natural input to the secure development programme of [Chapter 2](ch02-secure-development-programmes-and-maturity.qmd). If authorization flaws dominate human findings year after year, the programme should invest in authorization libraries, models and tests, not in another scanner. The review also checks the testing programme itself: whether scopes, testers and bounty rules produce the findings the organization needs.

**Example.** The reference retailer imported all penetration test and bounty findings into the findings store, with testers delivering structured exports. For each high or critical finding, the champion and a product security specialist ran an escape review. A semi-annual review of 64 human findings showed that 27 were authorization flaws in APIs, 11 business logic abuse and 9 session or token handling; the retailer funded the order API authorization model of [Chapter 8](ch08-dynamic-interactive-and-api-testing.qmd) and a shared token validation suite as a result. Median time to fix high human findings fell from 47 to 18 days.

> [!WARNING]
>
> ### Common Pitfall
>
> The report in a drawer. A penetration test report is delivered as a PDF, presented in a meeting and filed. Some findings are fixed, others forgotten; nobody can say which. Import findings as data into the same store and backlogs as other findings, track them against the same timeframes and run escape reviews.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who rates the severity of human findings.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Tester’s rating as delivered | Small programme; trusted testers | Simple; lacks business context |
> | Owning team rates | Teams have champions | Context-aware; risk of downgrading |
> | Tester, team and product security agree | Tier 1 services; disputed findings | Balanced and accepted; slower |

<a id="sec-retesting-evidence"></a>

## 9.5 Retesting and Assurance Evidence

Auditors, customers and regulators want to know not only that testing happened but that findings were fixed. Retesting confirms fixes; evidence records the whole cycle. This section covers how to retest efficiently and how to produce assurance evidence without extra paperwork.

<a id="sec_9_5_1"></a>

### 9.5.1 Retesting Fixes

**Definition.** Retesting is the verification, by the original tester or another qualified person, that a fix removes the weakness and does not introduce new ones.

**Purpose.** Retesting turns a claim of remediation into evidence.

**What it includes.** Retest windows in tester contracts; internal retesting for lower-severity findings; regression tests added by the team for each fixed finding; checks for the same weakness in related code; and records of retest results in the findings store.

**Why it is needed.** Fixes are often partial: a validation added to one parameter but not another, a check added to one endpoint but not its sibling. Retesting catches these.

The most efficient retest is a regression test written by the team when it fixes the finding. It runs on every change thereafter, so the weakness cannot return unnoticed. External retests remain important for high and critical findings, for independence and because external testers may know variations the team does not. Contracts should include a retest window, typically a few months after the report, so that retesting does not require a new engagement.

<a id="sec_9_5_2"></a>

### 9.5.2 Evidence for Auditors and Customers

**Definition.** Assurance evidence is the record that demonstrates testing scope, results, remediation and retesting to third parties.

**Purpose.** Evidence satisfies compliance requirements and customer due diligence without each request becoming a project.

**What it includes.** Scope and rules of engagement; methodology and test coverage; findings with severity; remediation status and dates; retest results; and summaries suitable for sharing under confidentiality.

**Why it is needed.** Standards such as <span data-source="pci-dss-4-0-1">PCI DSS</span> require evidence of penetration testing and remediation; customers increasingly ask for it in contracts; without a ready record, each request consumes days.

When findings are tracked in the findings store with dates and links to fixes and retests, most evidence can be produced as a report from the store. The narrative test report and an executive summary complete the package. <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> describes how this evidence fits into the broader assurance model for delivery, including attestations and continuous compliance.

<a id="sec_9_5_3"></a>

### 9.5.3 Testing After Significant Change

**Definition.** Post-change testing is penetration testing triggered by significant changes to systems, rather than by the calendar.

**Purpose.** Post-change testing finds weaknesses introduced by major changes before attackers do, and meets standards that require testing after significant change.

**What it includes.** A definition of significant change, aligned with the threat modelling triggers; a process for requesting a test; internal or contracted capacity for short-notice testing; and records linking changes to tests.

**Why it is needed.** In continuous delivery, the system an annual test examined may be substantially different months later.

The definition of significant change should be specific enough to apply consistently. Examples include a new authentication method, a new payment flow, a new external integration that handles personal or payment data, a change of hosting platform and a major framework upgrade. Changes that meet the definition are tested before or shortly after release; their threat models from [Chapter 4](ch04-threat-modelling-in-delivery-teams.qmd) inform the scope.

<a id="sec_9_5_4"></a>

### 9.5.4 Continuous Testing Programmes

**Definition.** A continuous testing programme combines scheduled tests, change-driven tests, bounty and internal testing into a steady flow of human testing through the year.

**Purpose.** Continuous programmes align human testing with continuous delivery.

**What it includes.** An annual plan with the fixed core; quarterly change-driven tests; a standing bounty; internal testers or contracted capacity for retests and short engagements; and a calendar that avoids peak business periods for intrusive tests.

**Why it is needed.** A single annual test leaves eleven months in which new weaknesses accumulate untested by humans.

Continuous programmes also smooth costs and workload. Instead of one large report arriving before the busiest season, teams receive smaller sets of findings throughout the year and fix them alongside other work. Penetration testing as a service offerings and retainer contracts with testing firms support this model. The bounty provides continuous coverage between scheduled tests.

<a id="sec_9_5_5"></a>

### 9.5.5 Measuring the Programme

**Definition.** Programme measurement tracks whether human testing finds important weaknesses and whether they are fixed.

**Purpose.** Measurement shows the value of the spend and guides changes to scope, testers and bounty.

**What it includes.** Findings per engagement and per bounty month by severity; share of findings in the variable scope; time to fix and retest by severity; recurrence of weakness classes; bounty response times; and cost per valid high or critical finding by source.

**Why it is needed.** Human testing is one of the larger items in many security budgets; without measurement, decisions about it are based on habit.

Cost per valid high or critical finding is a useful comparative measure across sources: scheduled tests, change-driven tests, bounty and internal testing. It should not be the only measure, because some tests are required for compliance regardless of findings, and a test that finds nothing in a well-protected system has value as evidence. But large differences between sources point to where the next euro should go.

**Example.** The reference retailer’s evidence package for its annual PCI assessment was produced from the findings store in two days, against about two weeks the year before. Change-driven tests ran for six changes in the year, including text message sign-in and partial refunds. Cost per valid high or critical finding was about 9,000 euros for change-driven tests, about 12,000 for bounty and about 30,000 for the annual core test, which the retailer kept for compliance and independence while shifting budget toward change-driven testing.

> [!WARNING]
>
> ### Common Pitfall
>
> Fixed means closed. Findings are marked fixed when a developer says so, without retest or regression test. Months later, the next test reports the same weaknesses, partly fixed or reintroduced. Require a regression test for every fix, retest high and critical findings, and record results in the findings store.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how human testing is spread over the year.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One annual test | Minimal compliance need; stable systems | Lowest effort; long untested periods |
> | Annual test plus change-driven tests | Frequent significant changes | Follows risk; needs short-notice capacity |
> | Continuous programme with bounty and internal testing | Large estate; mature remediation | Steady coverage; highest coordination |

<a id="sec-pentest-worked-example"></a>

## 9.6 Worked Example — The Annual Pentest Before the Sale Season

**Context and constraints.** For years, the reference retailer had bought its annual penetration test of the online platform in September, to finish before the November sale season and to satisfy the PCI assessment. The test usually reported 20 to 30 findings, about a third high or critical, delivered in late October. Teams then faced a choice between fixing findings during the change freeze before the sale, which risked outages, and leaving them open through the busiest weeks of the year. In the previous year, eight high findings had stayed open through the sale, two of them in checkout.

**Alternatives considered.** Three ways to organize testing were compared.

<a id="tbl-9-4"></a>



Table 9.4: Options considered for organizing penetration testing

| Option | Approach | Main drawback |
|:---|:---|:---|
| Keep the September test, add more fixing capacity | Same timing; contractors to fix findings faster | Fixes during freeze remain risky; capacity costly |
| Move the annual test to spring | Same scope, tested in April | Changes made over summer untested before the sale |
| Split: core test in spring, change-driven tests, bounty, pre-sale verification | Annual core in April, quarterly change-driven tests, bounty, short September retest of sale changes | More engagements to coordinate; scope work each quarter |



**Outcome.** The retailer chose the split approach. The annual core test of the storefront, checkout, payments and accounts moved to April, leaving months to fix findings before the sale. Change-driven tests covered the significant changes made over the year, scoped from threat models. The public bounty ran continuously. In September, a short, focused test verified the changes made for the sale, such as a new queue for traffic peaks and new promotion types, and retested open high findings. All findings were imported into the findings store and tracked with the same timeframes as other work. <a href="#fig-9-5">Figure 9.5</a> shows human testing spread across the year before the sale.



<a id="fig-9-5"></a>

![Human testing spread across the year before the sale](../../assets/diagrams/rendered/ch09-pentest-calendar.png)

*Figure 9.5: Human testing spread across the year before the sale*



**Costs and measures.** Total spend on human testing rose by about 15%, to about 210,000 euros a year including bounty rewards. The April core test reported 22 findings, 7 high or critical, all fixed and retested by July. The September verification test found four findings in the sale changes, one high, fixed before the freeze. For the first time, no high or critical finding stayed open through the sale. The PCI assessor accepted the April test and the change-driven tests as the annual and post-change testing evidence.

**Failure scenario.** In the second year, a late decision added a new buy-now-pay-later payment option two weeks before the sale, after the September verification test. It was not tested because no testing slot was available and the change was considered low risk, being an integration with a known provider. A bounty researcher found during the sale that the callback from the provider could be replayed to mark unpaid orders as paid. The team disabled the option within hours, after 11 fraudulent orders. The retailer reserved short-notice testing capacity in its retainer contract and added “new payment method” to the definition of significant change that requires testing before release, even during the sale preparation.

> [!NOTE]
>
> ### Review Checklist — Penetration Testing, Bug Bounty and Disclosure Programmes
>
> - □ Each test has a fixed core and a variable part chosen from recent changes and threat models.
> - □ Testers receive specifications, test accounts, threat models and the questions to answer.
> - □ Rules of engagement are written, authorized and cover third parties and emergency contacts.
> - □ Testers report against a methodology and state which test cases were not performed.
> - □ A vulnerability disclosure policy with safe harbour and <span data-source="rfc-9116">security.txt</span> exists before any bounty.
> - □ External reports are acknowledged and triaged within published times.
> - □ Human findings are imported as data into the findings store and owning teams’ backlogs.
> - □ Every fix has a regression test, and high and critical findings are retested.
> - □ Significant changes, including new payment methods, are tested before release.
> - □ Mobile apps are also tested with a changed client, and no secret shared by all copies is in the app.

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- The value of a penetration test is decided before it starts, by a scope that covers what changed and what attackers would target.
- Published methodologies give tests structure, make results comparable and help the organization judge whether a test was thorough.
- A vulnerability disclosure policy tells outside researchers how to report safely; a bug bounty pays them for valid findings.
- A finding that is not fixed is only a record of risk, so test and bounty findings must enter the backlogs where teams plan work.
- Retesting confirms fixes, and evidence of the whole cycle answers auditors, customers and regulators.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  What are the trade-offs of a fixed annual scope, a change-driven scope and a fixed core with a variable part (<a href="#sec-scope-rules-engagement">Section 9.1</a>)?
2.  Which kind of test answers which question, from a white box application test to a purple team exercise (<a href="#sec-testing-methodologies">Section 9.2</a>)?
3.  When should an organization move from a disclosure policy to a private or public bounty (<a href="#sec-bug-bounty-vdp">Section 9.3</a>)?
4.  Who should rate the severity of findings from human testers (<a href="#sec-findings-to-fixes">Section 9.4</a>)?
5.  In the pre-sale pentest, how did an untested payment option reach the sale, and what rule followed for late changes (<a href="#sec-pentest-worked-example">Section 9.6</a>)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- PTES Technical Guidelines working group. *Penetration Testing Execution Standard*. Current version.
- Scarfone, K. and others. *Technical Guide to Information Security Testing and Assessment*. NIST SP 800-115, 2008.
- OWASP Foundation. *OWASP Web Security Testing Guide*, version 4.2. OWASP, 2020.
- ISO/IEC 29147:2018. *Information technology — Security techniques — Vulnerability disclosure*.
- ISO/IEC 30111:2019. *Information technology — Security techniques — Vulnerability handling processes*.
- disclose.io. *Vulnerability disclosure policy templates*. Current version.
- CISA. *Vulnerability Disclosure Policy Template*. CISA, current version.
- Foudil, E. and Shafranovich, Y. *A File Format to Aid in Security Vulnerability Disclosure*. RFC 9116, IETF, 2022.
- OWASP Foundation. *Mobile Application Security Verification Standard (MASVS)*, MASVS-RESILIENCE. OWASP, current version.

<!-- /library -->

---

← [8. Dynamic, Interactive and API Testing](ch08-dynamic-interactive-and-api-testing.md) · [Contents](../../README.md) · [10. Securing AI-Assisted Development](ch10-securing-ai-assisted-development.md) →
