← [1. Secure Software Delivery Foundations](ch01-secure-software-delivery-foundations.md) · [Contents](../../README.md) · [3. Security Requirements and Abuse Cases](ch03-security-requirements-and-abuse-cases.md) →

<a id="sec-secure-development-programmes"></a>

# 2. Secure Development Programmes and Maturity

Individual practices, such as threat modelling, static analysis or penetration testing, reduce risk only when they are applied consistently, to the right software, at the right depth, by people who know why they do them. A secure development programme is what makes that happen: it sets goals, chooses practices, assigns owners, funds tools and people, measures results and improves over time. Three public models help to build and assess such programmes. The Secure Software Development Framework (<span data-source="nist-2022-secure-software-development">SSDF</span>) states the outcomes; <span data-source="owasp-samm-2">OWASP SAMM</span> describes maturity levels and how to reach them; <span data-source="bsimm16">BSIMM</span> describes what other organizations actually do. This chapter explains each model, shows how to combine them into a roadmap and covers the security champions who carry the programme into every team.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Secure development depends on a few motivated individuals rather than on a programme.
> - A customer, regulator or auditor asks for an attestation of secure development practices.
> - Security tools and training are bought, but nobody can say whether the organization is improving.
> - Leadership asks how the organization compares with its peers and what to fund next.
> - A champions programme exists on paper, but champions have no time, mandate or support.

> [!TIP]
>
> ### Key Takeaway
>
> Use the SSDF for what must be achieved, SAMM to assess and plan maturity per practice, and BSIMM to compare with peers; turn the gaps into a funded roadmap tied to the organization’s risks, and give security champions protected time, a clear mandate and a community.

<a id="sec-ssdf"></a>

## 2.1 The Secure Software Development Framework

The <span data-source="nist-2022-secure-software-development">SSDF</span>, introduced in <a href="ch01-secure-software-delivery-foundations.md#sec-secure-delivery-foundations">Chapter 1</a>, is the most widely referenced statement of secure development outcomes. This section looks at its structure, how organizations use it and where it stops. <a href="#fig-2-1">Figure 2.1</a> shows the four practice groups of the SSDF.



<a id="fig-2-1"></a>

![The four practice groups of the SSDF](../../assets/diagrams/rendered/ch02-ssdf-groups.png)

*Figure 2.1: The four practice groups of the SSDF*



<a id="sec_2_1_1"></a>

### 2.1.1 Structure of the SSDF

**Definition.** The SSDF (<span data-source="nist-2022-secure-software-development">NIST SP 800-218</span>) organizes secure development into four practice groups. Each practice has an identifier, a set of tasks, notional implementation examples and references to other frameworks.

**Purpose.** It gives a vendor-neutral, process-neutral list of what a secure development organization should do, which can be mapped to any lifecycle model.

**What it includes.** Prepare the Organization (PO): requirements, roles, toolchains, criteria for security checks and secure environments. Protect the Software (PS): protection of code from tampering, verification of release integrity and archiving of releases. Produce Well-Secured Software (PW): secure design, reuse of secure software, secure coding, review, testing and secure default configuration. Respond to Vulnerabilities (RV): identification, assessment and remediation of vulnerabilities and analysis of their root causes.

The four SSDF groups each answer one question about secure development, as the table summarizes.

<a id="tbl-2-1"></a>



Table 2.1: The four SSDF practice groups

| Group | Question | Main practices |
|:---|:---|:---|
| Prepare the Organization (PO) | Are people, processes and tools ready? | Requirements, roles, toolchains, criteria for checks, secure environments |
| Protect the Software (PS) | Can code and releases be tampered with? | Code protection, release integrity verification, archiving of releases |
| Produce Well-Secured Software (PW) | Is the software built securely? | Secure design, reuse, coding, review, testing, secure defaults |
| Respond to Vulnerabilities (RV) | Are vulnerabilities found and fixed for good? | Identification, assessment, remediation, root cause analysis |



**Why it is needed.** A structured list prevents gaps: organizations that grow their practices ad hoc often have strong testing and no release integrity, or strong review and no vulnerability response.

The practice groups also give a simple way to explain a programme to executives: preparing, protecting, producing and responding are concepts that need no security background.

In an assessment, the practice groups also help to locate responsibility. Preparing the organization is mostly a matter for leadership and the product security team; protecting the software belongs largely to the platform team that runs source control, builds and registries; producing well-secured software is the daily work of product teams; and responding to vulnerabilities spans product teams, product security and, for disclosure, legal and communications.

<a id="sec_2_1_2"></a>

### 2.1.2 Practices, Tasks and Implementation Examples

**Definition.** Each <span data-source="nist-2022-secure-software-development">SSDF</span> practice is broken into tasks, such as PW.7.2 “Perform the code review and/or code analysis based on the organization’s secure coding standards”, and each task has notional implementation examples.

**Purpose.** Tasks make practices concrete enough to assess, while examples show possible ways of meeting them without mandating any.

**What it includes.** For each task: the task statement, examples (such as using peer review or automated analysis), and references to other publications such as <span data-source="owasp-samm-2">SAMM</span>, <span data-source="bsimm16">BSIMM</span> and ISO/IEC 27034.

**Why it is needed.** Practices alone are too abstract to tell whether an organization meets them. Tasks are the level at which evidence can be collected.

An assessment at task level is precise but long: the framework has more than 40 tasks. Many organizations assess at practice level first and go to task level only for gaps or for attestation.

Implementation examples are deliberately varied. For PW.7, they range from peer review by a second developer to automated analysis in the pipeline and expert review for high-risk code. The framework does not choose among them; the organization does, based on risk. Recording which example a team relies on makes the assessment repeatable.

<a id="sec_2_1_3"></a>

### 2.1.3 Using the SSDF for Attestation

**Definition.** A secure development attestation is a statement by a software producer, signed by an accountable person, that its software was developed according to specified secure development practices.

**Purpose.** It lets customers rely on a producer’s practices without auditing them.

**What it includes.** The practices attested to, the scope of products and versions, the signatory, and where required, evidence or a plan of action for practices not yet met. The CISA Secure Software Development Attestation Form is based on a subset of the <span data-source="nist-2022-secure-software-development">SSDF</span>. It was required for software sold to US federal agencies until January 2026, when OMB memorandum M-26-05 made it optional; agencies may still request it under a risk-based approach.

**Why it is needed.** Customers, public buyers and regulators often ask for such statements. Signing one without evidence creates legal and reputational risk.

<a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> covers attestations in more detail. For programme design the lesson is simple: an organization that may need to attest should collect SSDF-aligned evidence from the start, because reconstructing it later is costly.

An attestation is only as strong as its scope. A statement that covers “all software” of a large organization is rarely true for every product. Attest per product or product line, name the versions covered, and keep the evidence where the person who signs can reach it, because that person, not the security team, carries the accountability.

<a id="sec_2_1_4"></a>

### 2.1.4 SSDF Version 1.2

**Definition.** The draft <span data-source="nist-2022-secure-software-development">SSDF</span> version 1.2 (NIST SP 800-218r1, initial public draft, 2025) updates the framework in response to experience with version 1.1 and to new policy requirements.

**Purpose.** It keeps the framework aligned with current practice, for example in continuous improvement and in the security of the development environment.

**What it includes.** Revised and new practices and tasks, including expectations for the ongoing improvement of the secure development process. The final content may change after public comment.

**Why it is needed.** Programmes aligned with version 1.1 should know where 1.2 changes expectations, so that evidence collected today remains useful.

This book cites version 1.1 as the published reference and notes version 1.2 where its draft adds to it. A programme should track the final publication and update its mapping, which is one reason to keep mappings as data rather than in documents, as <a href="ch22-compliance-and-assurance-for-delivery.md#sec-compliance-assurance">Chapter 22</a> recommends.

Version changes also affect attestations already signed. An organization that attested against version 1.1 is not automatically out of date when version 1.2 is final, but customers may start to ask for the new practices. Keeping the mapping current lets the programme see quickly which new tasks it already meets and which need work.

<a id="sec_2_1_5"></a>

### 2.1.5 Limits of an Outcome Framework

**Definition.** An outcome framework states what must be achieved, not how well or how to get there.

**Purpose.** Recognizing the limit avoids treating <span data-source="nist-2022-secure-software-development">SSDF</span> conformance as maturity.

**What it includes.** The SSDF has no maturity levels, no measurement method and no guidance on the order of improvements. Two organizations can both “implement” PW.7 with very different depth.

**Why it is needed.** Organizations that report only “SSDF practices implemented” cannot show progress once all practices are ticked.

The SSDF therefore works best as the “what”, combined with a maturity model such as <span data-source="owasp-samm-2">SAMM</span> for the “how well” and “what next”. The *Solutions Architecture Handbook* introduces secure development frameworks briefly in [Section 13.5.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch13-security-architecture.md#sec_13_5_1); the rest of this chapter goes deeper into maturity.

There is also no notion of proportionality in the framework itself. A small internal tool and a payment service are asked for the same practices. The programme must decide how deeply each practice applies to each risk tier of software, which is the purpose of the tiering described in <a href="ch03-security-requirements-and-abuse-cases.md#sec-security-requirements-abuse-cases">Chapter 3</a> and the review depth described in <a href="ch06-secure-code-review.md#sec-secure-code-review">Chapter 6</a>.

**Example.** The reference retailer assessed its checkout delivery against the SSDF at practice level before selling its loyalty platform to a business partner who asked for an attestation. It found 14 of 19 practices partly or fully in place; the gaps were concentrated in Protect the Software (no release archiving or integrity verification) and in root-cause analysis of vulnerabilities. The retailer declined to sign an unconditional attestation and instead provided a plan of action with dates, which the partner accepted.

> [!WARNING]
>
> ### Common Pitfall
>
> Ticking the framework. Each SSDF practice is marked “implemented” because some team does something related. The attestation is signed, but the evidence would not survive an audit. Assess at task level for anything you attest to, keep evidence per product and version, and record gaps honestly with a plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of an SSDF assessment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Practice-level self-assessment | First baseline; internal planning | Fast; coarse and optimistic |
> | Task-level assessment with evidence | Attestation or customer audit expected | Defensible; takes weeks per product line |
> | Continuous evidence from pipelines | Mature platform; many products | Always current; needs investment in automation |

<a id="sec-owasp-samm"></a>

## 2.2 OWASP SAMM

The OWASP Software Assurance Maturity Model (<span data-source="owasp-samm-2">SAMM</span>) is an open maturity model for software security. It answers the questions the <span data-source="nist-2022-secure-software-development">SSDF</span> leaves open: how well is each practice done, and what is the next step?

<a href="#fig-2-2">Figure 2.2</a> shows the business functions of OWASP SAMM.



<a id="fig-2-2"></a>

![The business functions of OWASP SAMM](../../assets/diagrams/rendered/ch02-samm-model.png)

*Figure 2.2: The business functions of OWASP SAMM*



<a id="sec_2_2_1"></a>

### 2.2.1 Business Functions and Security Practices

**Definition.** <span data-source="owasp-samm-2">SAMM</span> version 2 organizes software assurance into five business functions, each with three security practices, for 15 practices in total.

**Purpose.** It covers the whole software lifecycle, including governance and operations, so that maturity is not judged only on testing.

**What it includes.** Governance (strategy and metrics, policy and compliance, education and guidance); Design (threat assessment, security requirements, secure architecture); Implementation (secure build, secure deployment, defect management); Verification (architecture assessment, requirements-driven testing, security testing); and Operations (incident management, environment management, operational management).

The five SAMM business functions group fifteen security practices, as the table lists.

<a id="tbl-2-2"></a>



Table 2.2: SAMM business functions and their security practices

| Business function | Security practices |
|:---|:---|
| Governance | Strategy and metrics; policy and compliance; education and guidance |
| Design | Threat assessment; security requirements; secure architecture |
| Implementation | Secure build; secure deployment; defect management |
| Verification | Architecture assessment; requirements-driven testing; security testing |
| Operations | Incident management; environment management; operational management |



**Why it is needed.** Organizations tend to invest in what is visible, such as scanners. A model that covers 15 practices exposes neglected areas, such as defect management or environment hardening.

Each practice is split into two streams, which allows progress on one aspect of a practice, such as the creation of requirements, independently of another, such as supplier requirements.

Because the model is open, it can be adapted. Some organizations add a sixth business function for product security incident response or merge practices they consider too fine-grained. Adaptation is legitimate as long as the changes are recorded, so that later assessments remain comparable with earlier ones and with published guidance.

<a id="sec_2_2_2"></a>

### 2.2.2 Maturity Levels and Streams

**Definition.** Each <span data-source="owasp-samm-2">SAMM</span> stream has three maturity levels, from initial understanding and ad hoc provision (level 1), through increased efficiency and effectiveness (level 2), to comprehensive mastery at scale (level 3).

**Purpose.** Levels describe a progression, so that improvement can be planned in steps rather than as a jump to best practice.

**What it includes.** For each stream and level: the activity, its objective, assessment questions and quality criteria for answering them.

**Why it is needed.** Without levels, every improvement looks equally urgent and every practice looks either done or missing.

Level 3 is not the goal for every practice. A retailer may need level 3 in secure build and defect management for its payment software, and level 1 in some operational practices that its cloud provider largely covers.

Levels are cumulative within a stream: level 2 assumes level 1 is in place. Assessors sometimes find organizations with level 3 tooling and no level 1 basics, such as an advanced test suite that is not linked to any requirement. Scoring such cases strictly, at the level whose basics are met, gives a more useful picture than crediting the tooling.

<a id="sec_2_2_3"></a>

### 2.2.3 Running a SAMM Assessment

**Definition.** A <span data-source="owasp-samm-2">SAMM</span> assessment scores each stream by answering its assessment questions, based on interviews and evidence, to produce a maturity profile.

**Purpose.** It gives a repeatable baseline that can be compared over time and across business units.

**What it includes.** Scope (an organization, a business unit or a product line); interviews with product, platform and security staff; evidence checks; scoring with the quality criteria; and a report of scores per practice with comments. The OWASP SAMM toolbox, a spreadsheet and an online tool, supports scoring.

**Why it is needed.** Opinions about maturity differ widely between developers, managers and security staff. Structured questions and evidence narrow the gap.

Assessments become political when scores are tied to bonuses or published as rankings. Use them for planning, show trends rather than league tables and let teams challenge scores with evidence.

The quality criteria matter more than the questions. A question such as “do you perform security testing?” invites a yes; its criteria, such as coverage of high-risk applications and integration into the build, decide the score. Assessors should ask for one example of evidence per positive answer, such as a test report, a pipeline configuration or a threat model.

<a id="sec_2_2_4"></a>

### 2.2.4 Setting Target Maturity

**Definition.** A target maturity profile states, for each <span data-source="owasp-samm-2">SAMM</span> stream, the level the organization intends to reach and by when.

**Purpose.** It turns an assessment into a plan, aligned with risk and capacity.

**What it includes.** Targets per stream, a rationale for each (risk, regulation, customer demand), a date, and the dependencies between streams, such as threat assessment before requirements-driven testing.

**Why it is needed.** Raising every practice at once overwhelms teams. Targets focus effort on what reduces the most risk.

A useful rule is to raise no more than four or five streams at a time, choosing those that unlock others or address the highest risks. SAMM’s guidance on roadmaps suggests phased improvement in this way.

Targets should also be dated realistically. Moving a stream from level 0 to level 2 usually takes more than one six-month phase, because level 2 requires the practice to be applied consistently, not only to exist. Targets that are missed repeatedly erode the programme’s credibility faster than modest targets that are met.

<a id="sec_2_2_5"></a>

### 2.2.5 SAMM and the SSDF Together

**Definition.** Combined use maps <span data-source="owasp-samm-2">SAMM</span> streams to <span data-source="nist-2022-secure-software-development">SSDF</span> practices, so that maturity targets also close SSDF gaps.

**Purpose.** It lets one assessment serve both planning (SAMM) and attestation (SSDF).

**What it includes.** A mapping table, maintained as data, from SSDF tasks to SAMM streams and levels; the SSDF already references SAMM activities for many tasks.

**Why it is needed.** Running separate assessments for each framework doubles the burden on teams and produces conflicting views.

<a href="../appendices/appendix-c-control-crosswalk.md#sec_app_c">Appendix C</a> contains the crosswalk used in this book. A mapping is never exact; record where a SAMM level only partly satisfies an SSDF task.

<a id="tbl-2-3"></a>



Table 2.3: How SAMM business functions link to SSDF practice groups

| SAMM business function | Main SSDF practice group | Example link |
|:---|:---|:---|
| Governance | Prepare the Organization (PO) | Education and guidance supports PO.2 roles and training |
| Design | Produce Well-Secured Software (PW) | Threat assessment supports PW.1 secure design |
| Implementation | Protect the Software (PS) and PW | Secure build supports PS.1 and PS.2 |
| Verification | Produce Well-Secured Software (PW) | Security testing supports PW.8 |
| Operations | Respond to Vulnerabilities (RV) | Incident management supports RV.1 and RV.2 |



**Example.** The reference retailer’s first SAMM assessment covered the commerce product line. It scored level 2 in secure deployment and security testing, where the platform team had invested, and below level 1 in threat assessment, security requirements and defect management. The assessment showed that the retailer’s strongest practices depended on its weakest: security tests existed but were not derived from any requirements or threats.

> [!WARNING]
>
> ### Common Pitfall
>
> Maturity as the goal. Targets are set at level 3 for every stream because “best practice” sounds right. The plan is unaffordable and stalls. Set targets per stream from risk and obligations, and accept level 1 where it is enough.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of a SAMM assessment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Whole organization | Small organization; one delivery model | One profile; hides differences between units |
> | Per business unit or product line | Units differ in risk or stack | Comparable profiles; more effort |
> | Per critical product | Few products carry most risk | Deep and focused; little view of the rest |

<a id="sec-bsimm"></a>

## 2.3 BSIMM and Peer Benchmarks

Where <span data-source="owasp-samm-2">SAMM</span> is prescriptive, the Building Security In Maturity Model (<span data-source="bsimm16">BSIMM</span>) is descriptive: it reports what participating organizations actually do. This section explains how to use it without copying others blindly.

<a id="sec_2_3_1"></a>

### 2.3.1 The BSIMM Framework

**Definition.** <span data-source="bsimm16">BSIMM</span> is a model built from observations of software security initiatives in participating organizations, published yearly. It describes activities grouped into practices and domains, with the share of participants observed doing each.

**Purpose.** It lets an organization compare its activities with those of its peers.

**What it includes.** Four domains (Governance, Intelligence, Secure Software Development Lifecycle Touchpoints and Deployment), twelve practices and, in recent editions, about 125 activities. Each activity has a level based on how commonly it is observed. The sixteenth edition, BSIMM16, was published in February 2026 and draws on 111 organizations.

**Why it is needed.** Executives often ask “what do others do?”. BSIMM gives a data-based answer instead of anecdotes.

BSIMM describes; it does not judge. A common activity is not necessarily effective, and a rare one is not necessarily advanced. The model is a mirror, not a target.

The model’s value rests on its data. Its activities are added only when observed in several participants and removed when they fall out of use, so the list reflects practice rather than aspiration. That is also why it moves slowly: a practice must be adopted by several organizations before it appears.

<a id="sec_2_3_2"></a>

### 2.3.2 Activities and Observation Rates

**Definition.** An observation rate is the share of <span data-source="bsimm16">BSIMM</span> participants in which an activity was observed.

**Purpose.** It shows which activities are near-universal among participants and which are distinctive.

**What it includes.** Per activity: description, level and observation rate; per edition: new and removed activities, reflecting changes in practice such as software supply chain and AI-related activities.

**Why it is needed.** An organization missing an activity done by most participants should know why. It may be a deliberate choice or an unnoticed gap.

Observation rates change between editions. A rising rate for an activity, such as SBOM generation in recent years, often signals a market or regulatory shift worth anticipating.

Observation rates can also help to argue for removing activities. An activity that the organization performs but that is rare among peers and has no clear link to its risks may be a candidate for retirement, which frees time for activities that are both common and relevant.

<a id="sec_2_3_3"></a>

### 2.3.3 Benchmarking Against Peers

**Definition.** A <span data-source="bsimm16">BSIMM</span> benchmark compares an organization’s observed activities with all participants or with a vertical, such as financial services or retail, producing a scorecard.

**Purpose.** It shows where an organization is ahead of or behind its peers.

**What it includes.** A spider chart of practices against the participant average; a list of common activities not observed; and, for assessed organizations, a confidential report.

**Why it is needed.** Peer comparison helps to justify budgets in terms that boards understand.

Self-assessment against the published activity list is free and gives most of the value for planning. A formal BSIMM assessment, performed by the model’s maintainers, adds independence and a confidential comparison.

Comparisons by vertical are more useful than comparisons with all participants. Retail and hospitality organizations share threats, such as payment card fraud and seasonal peaks, and constraints, such as thin margins, that differ from those of banks or software vendors. Where a vertical has few participants, comparisons should be treated with caution.

<a id="sec_2_3_4"></a>

### 2.3.4 Limits of Descriptive Models

**Definition.** A descriptive model reports what is done, not what works or what an organization needs.

**Purpose.** Knowing the limit prevents benchmarking from replacing risk-based planning.

**What it includes.** Participants are mostly large organizations, which may differ from yours; an activity’s presence says nothing about its quality or coverage; and the model lags emerging threats by at least a year.

**Why it is needed.** Copying the average participant may produce a programme that fits nobody’s risks.

Use <span data-source="bsimm16">BSIMM</span> to ask questions (“why do we not do this common activity?”) and <span data-source="owasp-samm-2">SAMM</span> or the <span data-source="nist-2022-secure-software-development">SSDF</span> to decide answers.

Descriptive models also cannot show causality. Organizations with many activities may have fewer incidents because they are larger and better funded, not because of the activities themselves. Treat any claim that an activity “works” because it is common with scepticism, and look for evidence in your own outcome measures.

<a id="sec_2_3_5"></a>

### 2.3.5 Choosing Between SSDF, SAMM and BSIMM

**Definition.** A framework choice decides which model serves which purpose in the programme.

**Purpose.** It avoids running three assessments that overlap.

**What it includes.** The <span data-source="nist-2022-secure-software-development">SSDF</span> for required outcomes and attestation; <span data-source="owasp-samm-2">SAMM</span> for maturity assessment and planning; <span data-source="bsimm16">BSIMM</span> for peer comparison and identifying blind spots.

**Why it is needed.** Each model has a different question at its heart; using one for another’s question gives poor answers.

<a id="tbl-2-4"></a>



Table 2.4: Which model answers which question: SSDF, SAMM or BSIMM

| Question | Best model | Why |
|:---|:---|:---|
| What must we be able to attest? | SSDF | Referenced by regulators and customers |
| How mature is each practice, and what next? | SAMM | Levels and streams for planning |
| What do peers do that we do not? | BSIMM | Observed activities across participants |
| Which product risks need which practices? | Risk assessment | Frameworks cannot see your threats |



**Example.** The reference retailer compared its activities with the published BSIMM activity list. It found that most participants had a software security group with a formal charter and a security champions programme, neither of which the retailer had. It also found that it was ahead of many participants in automated deployment checks, which reassured the platform team that its investment matched practice elsewhere.

> [!WARNING]
>
> ### Common Pitfall
>
> Benchmark envy. A peer comparison shows the organization below average in several practices, and the programme sets out to match the average everywhere. Effort goes to activities that do not address its risks. Use benchmarks to find blind spots and decide on each from risk.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to compare the programme with peers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No comparison | Programme driven by own risks and obligations | Focused; leadership lacks external reference |
> | Self-assessment against BSIMM activities | Planning and budgeting | Cheap; self-assessment bias |
> | Formal external assessment | Board or regulator asks for independent view | Independent and confidential; cost and preparation |

<a id="sec-programme-roadmap"></a>

## 2.4 Building the Programme Roadmap

An assessment is useful only if it becomes a funded plan. This section turns gaps into a roadmap that leadership will fund and teams can follow. <a href="#fig-2-3">Figure 2.3</a> illustrates sequencing initiatives in three phases.



<a id="fig-2-3"></a>

![Sequencing initiatives in three phases](../../assets/diagrams/rendered/ch02-roadmap-phases.png)

*Figure 2.3: Sequencing initiatives in three phases*



<a id="sec_2_4_1"></a>

### 2.4.1 From Gaps to Initiatives

**Definition.** An initiative is a funded unit of improvement that closes one or more gaps, with an owner, scope, timeline and expected outcome.

**Purpose.** It translates maturity gaps into work that can be planned and tracked.

**What it includes.** Grouping of related gaps (for example threat assessment and security requirements into one “design security” initiative); the outcome in measurable terms; the teams affected; and dependencies.

**Why it is needed.** A list of 30 stream-level gaps cannot be funded or managed. A handful of initiatives can.

Initiatives should deliver something useful within a quarter. Long initiatives without intermediate results lose sponsorship when priorities change.

Each initiative should also name what it will stop. Programmes accumulate activities: a new process is added for every audit finding, and old processes are rarely retired. An initiative that replaces a manual review with an automated check, or a spreadsheet with a pipeline record, frees capacity that the next initiative needs.

<a id="sec_2_4_2"></a>

### 2.4.2 Prioritizing by Risk and Effort

**Definition.** Prioritization orders initiatives by the risk they reduce, the obligations they meet and the effort they need.

**Purpose.** It puts the highest-value work first and makes trade-offs explicit.

**What it includes.** For each initiative: the threats and incidents it addresses, the regulatory or customer obligations it meets, the cost in people and tools, the dependencies, and the time to first value.

**Why it is needed.** Programmes that prioritize by the loudest stakeholder or the newest tool spend early budget on low-value work.

Quantitative estimates of risk reduction, as described in the [*Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch04-security-risk-engineering.md#sec-quantifying-cyber-risk), are useful for the largest initiatives. For most, a simple scale of high, medium and low, justified in one sentence each, is enough.

Dependencies change priorities. An initiative of modest value on its own, such as an application inventory, can rank first because several high-value initiatives need it. Drawing the dependencies between initiatives before ranking them avoids a plan whose most valuable items cannot start.

<a id="sec_2_4_3"></a>

### 2.4.3 Funding and Business Case

**Definition.** A business case for a secure development programme states its cost, the risks it reduces and the other benefits it brings, such as faster audits or fewer release delays.

**Purpose.** It secures funding and sets the expectations against which the programme is judged.

**What it includes.** People (security specialists, champions’ time, platform engineering), tools, training and external testing; benefits in risk reduction, avoided incidents, reduced audit effort, customer requirements met; and the measures that will show progress.

**Why it is needed.** Security programmes funded from leftover budget lose their funding at the first cost review.

The strongest business cases combine risk with delivery benefits. A programme that also reduces the time to pass a customer security questionnaire or the number of release delays has supporters outside security.

A business case should be honest about uncertainty. Claims that a programme will avoid a specific number of breaches cannot be defended. It is more credible to show the scenarios the programme addresses, the controls it adds to each and the measures that will show whether those controls work, and to commit to reporting them.

<a id="sec_2_4_4"></a>

### 2.4.4 Sequencing Over 18 to 24 Months

**Definition.** Sequencing arranges initiatives in time, respecting dependencies and the organization’s capacity to change.

**Purpose.** It avoids overloading teams and builds later initiatives on earlier ones.

**What it includes.** Phases of roughly six months; within each, a small number of initiatives with clear outcomes; foundations such as inventory and ownership first, then practices that use them.

**Why it is needed.** Delivery teams can absorb only a limited amount of process and tool change alongside their product work.

A typical sequence starts with visibility (inventory of applications, owners and risk tiers), then platform controls that help everyone (secrets detection, dependency policy, pipeline identity), then practices that need judgement (threat modelling, risk-based review), and finally optimization and measurement.

Capacity is the binding constraint. A useful check is to estimate, for each phase, the hours each delivery team will spend on programme changes, such as adopting a template, attending training or fixing a backlog of findings, and to compare that with the time the team can spare from product work. Phases that exceed it slip.

<a id="sec_2_4_5"></a>

### 2.4.5 Governance of the Programme

**Definition.** Programme governance is the set of forums, owners and reports that steer the secure development programme.

**Purpose.** It keeps the programme aligned with risk and business priorities and holds owners to account.

**What it includes.** A sponsor at executive level; a steering group with engineering, platform, security and product representatives meeting quarterly; a programme owner; monthly reporting of measures; and an annual reassessment.

**Why it is needed.** Without governance, a programme drifts when its founders move on.

The *Enterprise Architecture Handbook* describes architecture governance forums in [Section 6.4](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads); secure development governance works best when it reuses those forums instead of creating a parallel one.

Annual reassessment closes the loop. It compares the new maturity profile with the targets, checks whether outcome measures moved as expected, and resets targets for the next period. A short written report to the sponsor, with what worked, what did not and what changes, keeps the programme accountable.

**Example.** The reference retailer grouped its 22 stream-level gaps into six initiatives and sequenced them over 18 months: application inventory and risk tiers; platform security defaults; security requirements and threat modelling; defect management and remediation targets; champions and training; and measurement. The steering group, chaired by the chief technology officer, met quarterly and reviewed four measures: assessed <span data-source="owasp-samm-2">SAMM</span> score per target stream, the share of services on the paved road, median remediation time for critical findings and the share of high-risk changes with a threat model.

> [!WARNING]
>
> ### Common Pitfall
>
> A roadmap of tools. Each initiative is a product purchase: a new scanner, a new platform, a new dashboard. Tools arrive, but practices and ownership do not change. Define each initiative by the outcome it must change and treat tools as one of its means.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fund the programme.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central security budget | Early programme; strong CISO sponsorship | Fast decisions; teams see security as external |
> | Engineering and platform budgets | Security embedded in engineering goals | Strong ownership; security competes with features |
> | Mixed: central for tools and specialists, teams for their time | Most organizations | Balanced; needs clear rules on who pays for what |

<a id="sec-champions-enablement"></a>

## 2.5 Security Champions and Enablement

Specialists cannot be present in every team. Security champions are developers, testers or engineers who take a security role within their own team. This section covers how to make the role work and how to train everyone else. <a href="#fig-2-4">Figure 2.4</a> shows the security champion between the team, the community and specialists.



<a id="fig-2-4"></a>

![The security champion between the team, the community and specialists](../../assets/diagrams/rendered/ch02-champions.png)

*Figure 2.4: The security champion between the team, the community and specialists*



<a id="sec_2_5_1"></a>

### 2.5.1 The Security Champion Role

**Definition.** A security champion is a member of a delivery team who spends part of their time on security: raising security questions in planning and review, helping colleagues with secure practices and connecting the team with the product security team.

**Purpose.** It extends the reach of specialists into every team and brings team knowledge back to the specialists.

**What it includes.** Typical duties: participating in threat modelling of the team’s changes, triaging security findings with the team, reviewing security-sensitive changes, attending the champions community and sharing what they learn.

**Why it is needed.** Specialists at a ratio of one to many tens of developers cannot know every team’s code. Champions do.

Champions are not the team’s security owner. The team remains accountable; the champion makes the team better at it. Programmes that make champions responsible for the team’s findings burn them out.

The role also needs boundaries towards the product security team. Champions should know which questions they can answer themselves, which they should escalate, and how quickly specialists will respond. A simple service level, such as an answer within two working days for design questions, makes the escalation path dependable.

<a id="sec_2_5_2"></a>

### 2.5.2 Selecting and Supporting Champions

**Definition.** Champion selection is the process of finding and appointing champions; support is what the organization gives them to do the role.

**Purpose.** Good selection and support decide whether a champions programme lasts beyond its first year.

**What it includes.** Volunteers with interest rather than appointees; agreement with their manager; protected time (often 10% to 20%); a clear role description; access to specialists; recognition in performance reviews; and a community with regular meetings.

**Why it is needed.** Champions without time or recognition stop doing the role quietly.

A champions programme should aim for one champion per team, not per hundred developers. Teams without a willing candidate are themselves a signal worth investigating.

<a id="sec_2_5_3"></a>

### 2.5.3 Training That Changes Behaviour

**Definition.** Security training for developers is learning designed to change how they design, write, review and test code.

**Purpose.** It reduces the flaws introduced in the first place and makes other practices, such as review and triage, more effective.

**What it includes.** Short, role-specific modules (for example on the vulnerability classes common in the team’s stack); hands-on exercises on realistic code; just-in-time guidance linked from findings; and deeper training for champions.

**Why it is needed.** Generic annual awareness training rarely changes coding behaviour. Developers learn best from examples in their own code and language.

Some contracts and audits require annual secure coding training. Meet the requirement with content that also changes behaviour rather than with a generic course.

Training is most effective when it is linked to the team’s own findings. A short module on cross-site scripting has more effect when it is offered to a team whose code produced such findings last month, with examples from that code, than when it is scheduled for everyone at once. Champions can help select and adapt such content.

<a id="sec_2_5_4"></a>

### 2.5.4 Communities of Practice

**Definition.** A security community of practice is a regular, voluntary forum where champions and interested engineers share knowledge, problems and patterns.

**Purpose.** It spreads solutions across teams and keeps champions engaged.

**What it includes.** Monthly meetings, a shared channel, a library of patterns and decisions, internal talks on incidents and findings, and occasional events such as capture-the-flag exercises.

**Why it is needed.** Champions isolated in their teams lose motivation and reinvent solutions that another team already has.

The community is also the main input channel for the product security team: it learns where standards are unclear, where tools produce noise and where teams need help.

Communities need a light structure to last: a named coordinator, a recurring slot, an agenda collected from members and a record of decisions. Without it, attendance falls after the first enthusiastic months. With it, the community becomes the place where secure delivery standards are tested before they are published.

<a id="sec_2_5_5"></a>

### 2.5.5 Measuring Champion Impact

**Definition.** Champion impact measures compare security outcomes in teams with active champions with those without.

**Purpose.** It justifies the time invested and shows where the programme needs adjustment.

**What it includes.** Measures such as time to triage findings, share of high-risk changes with a threat model, number of findings per release, and champion activity (participation, reviews, threat models).

**Why it is needed.** Champions programmes are often cut in cost reviews because their value is not visible.

Comparisons need care: teams that volunteer champions may already be more security-minded. Look at trends within teams before and after a champion joins, not only differences between teams.

Qualitative evidence also counts. Short interviews with team leads about what changed after a champion joined often reveal effects that numbers miss, such as earlier involvement of security in design discussions or fewer late surprises before release. Combine both kinds of evidence in the annual programme review.

**Example.** The reference retailer launched its champions programme with 11 volunteers, one per commerce team, each with 10% protected time agreed with their manager. Champions met every month and had a direct channel to the product security team. After a year, teams with an active champion triaged new findings in a median of 4 days instead of 15, and 9 of the 11 champions stayed in the role.

> [!WARNING]
>
> ### Common Pitfall
>
> Champions by appointment. Each team lead names a champion to meet a target, without time or interest. Champions do nothing, and the programme is declared a failure. Recruit volunteers, agree protected time with their managers and recognize the role in performance reviews.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much time champions receive.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Best effort, no protected time | Pilot with highly motivated volunteers | Cheap; fades under delivery pressure |
> | 10% to 20% protected time | Most teams | Sustainable; needs manager agreement |
> | Dedicated embedded security engineer | Teams owning payment or other critical code | Deep coverage; costly and scarce |

<a id="sec-programmes-worked-example"></a>

## 2.6 Worked Example — From SAMM Assessment to an 18-Month Plan

**Context and constraints.** The reference retailer’s commerce product line, about 140 engineers in 16 teams including checkout, had grown its security practices around the platform team’s tools. A business partner had asked for an <span data-source="nist-2022-secure-software-development">SSDF</span> attestation for the loyalty platform, and the board had asked the chief information security officer how secure development compared with peers after a competitor’s breach. The product security team had four specialists. The plan had to fit a budget of about 1.2 million euros over 18 months, including people time.

**Alternatives considered.** Three ways to build the plan were compared.

<a id="tbl-2-5"></a>



Table 2.5: Options considered for building the 18-month plan

| Option | Approach | Main drawback |
|:---|:---|:---|
| BSIMM-driven | Adopt the activities most common among participants | Not tied to the retailer’s own risks |
| Tool-led | Buy an application security platform and roll it out to all teams | Adds findings without changing practices |
| <span data-source="owasp-samm-2">SAMM</span> assessment with risk-based targets | Assess 15 practices, set targets per stream from risks and obligations | Requires interviews and evidence from busy teams |



**Outcome.** The retailer chose the SAMM assessment with risk-based targets. Two specialists and an external facilitator interviewed 38 people over four weeks. The baseline averaged 1.1 across streams, with level 2 in secure deployment and security testing and below level 1 in threat assessment, security requirements and defect management. Targets were set for nine streams, at level 2 for most and level 3 for secure build because of the payment service. The 22 gaps, which are the streams below level 2, nine with a target and 13 without, were grouped into six initiatives and sequenced in three phases of six months. A mapping to the SSDF showed which initiatives closed attestation gaps, which allowed the retailer to give the partner a dated plan of action. <a href="#fig-2-5">Figure 2.5</a> shows current and target SAMM maturity for the commerce product line.



<a id="fig-2-5"></a>

![Current and target SAMM maturity for the commerce product line](../../assets/diagrams/rendered/ch02-samm-targets.png)

*Figure 2.5: Current and target SAMM maturity for the commerce product line*



**Costs and measures.** The assessment cost about 80 person-days. The 18-month plan cost about 1.1 million euros for the product line, including the 0.6 million of the checkout baseline plan (<a href="ch01-secure-software-delivery-foundations.md#sec-foundations-worked-example">Section 1.6</a>): a fifth product security specialist, the champions’ protected time, platform engineering for security defaults and a training platform. After 18 months a reassessment averaged 1.8 across streams, because the shared initiatives also raised streams without a target. All nine targets were met except threat assessment, which reached level 1.5. The median time to remediate critical findings fell from 34 to 9 days, and the retailer signed the SSDF attestation for the loyalty platform without exceptions.

**Failure scenario.** In the first phase, the defect management initiative introduced remediation targets measured from the date a finding was reported. Teams met the targets by closing findings as “accepted risk” without review, and the share of accepted findings rose from 6% to 31% in two months. The programme changed the rule: acceptance of a high or critical finding required the product owner’s and a product security specialist’s approval with an expiry date, and the dashboard showed accepted findings separately from fixed ones.

> [!NOTE]
>
> ### Review Checklist — Secure Development Programmes and Maturity
>
> - □ The programme uses the SSDF for required outcomes and keeps evidence for attestation.
> - □ A SAMM (or equivalent) assessment exists, with scores per stream and a date.
> - □ Target maturity is set per stream from risks and obligations, not uniformly.
> - □ Gaps are grouped into a small number of funded initiatives with owners and outcomes.
> - □ Programme governance reuses existing forums and reports measures at least quarterly.
> - □ Every team has a volunteer champion with protected time and manager agreement.
> - □ Risk acceptances need approval and expire, and are reported separately from fixes.

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- The <span data-source="nist-2022-secure-software-development">SSDF</span> states secure development outcomes, but it leaves open how well each practice is done and what the next step is.
- <span data-source="owasp-samm-2">OWASP SAMM</span> is a prescriptive maturity model that answers those questions practice by practice.
- <span data-source="bsimm16">BSIMM</span> is descriptive: it reports what participating organizations do, and it should inform choices without being copied blindly.
- An assessment is useful only when it becomes a funded roadmap that leadership will pay for and teams can follow.
- Security champions bring security into teams that specialists cannot reach, and their effect depends on the time they are given.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  What does each depth of <span data-source="nist-2022-secure-software-development">SSDF</span> assessment show, from practice-level self-assessment to continuous evidence from pipelines (<a href="#sec-ssdf">Section 2.1</a>)?
2.  How should the scope of a <span data-source="owasp-samm-2">SAMM</span> assessment be chosen (<a href="#sec-owasp-samm">Section 2.2</a>)?
3.  How can <span data-source="bsimm16">BSIMM</span> be used for peer comparison without copying other organizations blindly (<a href="#sec-bsimm">Section 2.3</a>)?
4.  What are the trade-offs of central, engineering and mixed funding for a secure delivery programme (<a href="#sec-programme-roadmap">Section 2.4</a>)?
5.  In the 18-month plan, why did the share of accepted findings rise from 6% to 31%, and how was risk acceptance changed (<a href="#sec-programmes-worked-example">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- National Institute of Standards and Technology. *Secure Software Development Framework (SSDF) Version 1.1*, SP 800-218. 2022.
- OWASP Foundation. *Software Assurance Maturity Model (SAMM) version 2*. OWASP, 2020 and later updates.
- Black Duck. *Building Security In Maturity Model (BSIMM16)*. February 2026.
- Cybersecurity and Infrastructure Security Agency. *Secure Software Development Attestation Form*. CISA, 2024.
- McGraw, G. *Software Security: Building Security In*. Addison-Wesley, 2006.
- Skelton, M. and Pais, M. *Team Topologies*. IT Revolution, 2019.

<!-- /library -->

---

← [1. Secure Software Delivery Foundations](ch01-secure-software-delivery-foundations.md) · [Contents](../../README.md) · [3. Security Requirements and Abuse Cases](ch03-security-requirements-and-abuse-cases.md) →
